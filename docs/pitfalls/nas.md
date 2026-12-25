# NAS 与容器底层

[← 踩坑索引](README.md)

## 旧版 iptables（legacy 1.8.3）`-I`/`-A` 插入 POSTROUTING 链时落错子链

**现象**：在 NAS（群晖等 Linux 系统，iptables 走 legacy 模式）上用 `iptables -t nat -I POSTROUTING <位置> ...` 往顶层 POSTROUTING 链插规则，插入命令本身不报错，但事后用 `iptables -S POSTROUTING` 或 `-L POSTROUTING` 查看，规则却出现在了 Docker 管理的 `DEFAULT_POSTROUTING` 子链里，顶层链完全没变化，规则形同虚设。用同样方式尝试 `-D` 删除某条早先由容器 PostUp 脚本创建的顶层规则时，会报 `No chain/target/match by that name`，即使 `-S` 显示这条规则明明存在、文本逐字一致。

**原因**：这条原始规则是容器内部（跟宿主机不同的 iptables 构建/版本）创建的，宿主机上直接用的 iptables 在做精确匹配删除时，即使文本渲染出来一样，底层编码对不上，导致删除失败；用 `-I` 插入新规则到顶层链时，也会被某种机制错误归位到 Docker 管理的子链。

**修复**：改到**创建这条规则的同一个容器内部**去操作（`docker exec <容器名> iptables -t nat ...`），用的是同一份 iptables 二进制，增删都能正确命中顶层链。

**顺带的教训**：改动 NAT 规则前，先用完整的 `iptables -t nat -S`（不带链名参数）确认规则真实落点，`-L <链名>` / `-S <链名>` 带上具体链名查询在这类环境下可能不可靠。

## 特定设备查询 NAS 上自建服务超时，服务端自己的日志却显示"已处理"：策略路由误伤了 NAS 自己回复同网段设备的流量

**现象**：客户端设备（比如公司电脑）查询部署在 NAS 上的本地服务（如 AdGuard Home DNS）时超时，耗时稳定在十几秒；换查询的域名、换客户端设备，表现不一样（有的设备正常，有的设备必现超时）；服务端自己的日志显示这次查询"已处理"，耗时不到 1 毫秒，看起来完全正常；在 NAS 上抓包能看到客户端的查询包确实到达了，但抓不到任何应答包发出去。

**原因**：如果 NAS 上为了"把 WireGuard 客户端网段（比如 `10.13.13.0/24`）的转发流量分流给另一台设备处理"设置了类似 `ip rule add from 10.13.13.0/24 lookup 100` 这样的策略路由规则——这条规则匹配的是"源地址落在这个网段"，而 NAS 自己的 WireGuard 接口地址（比如 `10.13.13.1`）本身数字上也落在这个网段范围内。当 NAS 自己（不是转发别人的流量，而是自己主动发起，比如本地服务回复客户端的查询）要给同网段的另一台设备回包时，这个包的源地址同样会命中这条规则，被当成"待转发的客户端流量"错误处理、送去了完全不相关的地方，而不是直接从 WireGuard 接口原路送回。这个 bug 只影响"NAS 自己发起、目标是同网段其他设备"这一种流量模式，不影响"客户端访问外网"这种最常见的场景，所以配置好之后长期使用都很难察觉，只有专门测试这条路径时才会暴露。

**验证**：
```bash
# 模拟 NAS 自己（本地服务地址）要回复给某个客户端设备时，内核实际会选哪条路由
ip route get <客户端地址> from <NAS自己的WireGuard接口地址>
```
如果输出显示走了策略路由表（比如 `table 100`）、网关指向了别的设备，而不是直接 `dev wg0`，就是撞上了这个问题。

**修复**：加一条优先级更高（数字更小，ip rule 数字越小优先级越高）的规则，把"NAS 自己发起的流量"从这条策略路由里摘出来，让它老老实实走主路由表：
```bash
ip rule add from <NAS自己的WireGuard接口地址> lookup main priority 100
```
这条必须排在原来那条策略路由规则前面才会生效，记得同步写进开机持久化脚本，否则重启后失效。

## 链路整体排查：UDP 内核缓冲区偏小导致偶发丢包，qdisc 换成公平队列

跑了一遍全链路排查（NAS 硬件、内核参数、网卡 offload、容器资源限制等），确认大部分配置已经是合理状态（CPU 调速为 `performance`、网卡 TSO/GSO/GRO 开启、conntrack 远未跑满、`wireguard` 容器无 CPU/内存限制），但发现两个真实存在的问题：

**问题一：UDP 层有实打实的接收缓冲区溢出**

```bash
cat /proc/net/snmp | grep -i udp
# Udp: InDatagrams NoPorts InErrors OutDatagrams RcvbufErrors SndbufErrors ...
# 关键看 RcvbufErrors 这一列，非零就说明真实丢过包
```

`net.core.rmem_max`/`wmem_max` 默认只有 208KB（Linux 通用默认值，从没针对这台机器调过）。当 WireGuard（51820）或 AdGuard（53）的 UDP socket 遇到突发流量（视频流、多连接并发建立）、应用层读取速度跟不上时，内核缓冲区被打满，包会在被 `wireguard-go`/AdGuard 进程读取之前就被丢弃——这类丢包完全不会体现在网卡收发统计（`ip -s link`）或 WireGuard 自己的握手日志里，只有专门查 `RcvbufErrors` 才能看到，非常隐蔽。

**修复**：
```bash
sysctl -w net.core.rmem_max=2500000 net.core.rmem_default=2500000
sysctl -w net.core.wmem_max=2500000 net.core.wmem_default=2500000
```

**问题二：eth0 的 qdisc 是 `pfifo_fast`，没有公平调度**

默认的 `pfifo_fast` 只按数据包本身的 TOS 字段分三个优先级桶，同一优先级内完全先进先出，一个持续占满带宽的大流量连接（比如大文件下载）会让同一批次里的其他小包（DNS 查询、TCP 握手）排在后面等，造成"网页突然卡一下"的体感。

**踩的坑**：想按业界推荐换成 `fq_codel`（自带主动队列管理，能同时兼顾公平和低延迟），但这台群晖的内核（`4.4.302`，DSM 老分支）压根没编译 `sch_fq_codel` 模块：
```bash
modprobe sch_fq_codel
# modprobe: FATAL: Module sch_fq_codel not found.
```
`/lib/modules/$(uname -r)/kernel/net/sched/` 目录本身都不存在，说明是内核裁剪掉了整个可插拔 qdisc 模块机制，不是没装包能解决的。

**替代方案**：改用内核内置、不需要额外模块的 `sfq`（随机公平队列）——虽然没有 fq_codel 那种基于延迟主动丢包的能力，但至少能让并发连接公平分享带宽，不会被单个大流量连接饿死：
```bash
tc qdisc replace dev eth0 root sfq
```

两条都已经加进 `/usr/local/etc/rc.d/custom-routes.sh` 持久化，开机自动生效。

**没有动的一条：客户端 MTU**

当前客户端配置用的是保守值 `MTU = 1280`，而 wg0 接口实际协商支持 `1420`。理论上调大能略微减少封装开销占比，但这个改动在客户端（iPhone/Windows 的 WireGuard App 配置里），服务端这边动不了，需要自己在客户端上改了之后实测一下稳定性（尤其是手机切到蜂窝网络时，部分运营商的封装开销更大，1420 可能会导致丢包，需要留意）。
