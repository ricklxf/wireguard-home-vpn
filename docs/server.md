# 部署服务端（NAS / Linux）

[← 返回 README](../README.md)

## 为什么服务端选择 NAS，而不是直接跑在 Mac 上

最直接的做法是让 WireGuard 直接跑在家里那台运行 Surge 的 Mac 上。这在只需要"客户端能连回家"时没问题，但一旦同时要求"Surge 继续完整接管这台 Mac 的所有流量"，就会变成：**同一台机器上，Surge 要全权接管默认路由，WireGuard 服务端进程又要精确绕开它**——这在 macOS 上被反复验证走不通：

- Surge 的 `PROCESS-NAME`、`IN-PORT` 规则对 UDP 无效，命中数永远是 0
- macOS 的 `pf` 策略路由（`route-to`/`reply-to`）即使完全没有代理软件干扰，用在"本机自己生成的 UDP 回包"这种场景上依然大概率失败——这是 macOS 这个 pf fork 本身策略路由能力偏弱，不是被代理软件抢流量导致的
- 换一台"干净"的 Mac 也不行——只要那台机器自己开了任何 TUN 模式的代理客户端（Surge、Clash 内核等），都会拦截同机 WireGuard 的回包，这不是 Surge 独有的问题

而 Linux 的 `ip rule` 天生具备可靠的策略路由能力，第一次测试就成功。群晖等 NAS 底层就是 Linux，用 Docker 跑一个用户态 WireGuard 镜像即可，不用额外买硬件。

> 如果你的场景不需要"同一台机器上 Surge/Clash 全权接管 + WireGuard 共存"（比如家里就一台 Mac，且不跑常驻 TUN 代理），直接在 Mac 上用本仓库的 `setup-server.sh` 更省事，见文末「Mac 原生部署（无 Surge/Clash 共存需求时）」。

### 没有群晖时的平替设备

核心要求就两条：跑 Linux（有可靠的 `ip rule` 策略路由）、24 小时开机。满足这两条的设备都能替代群晖：

| 设备 | 可行性 | 说明 |
|---|---|---|
| 软路由 / OpenWrt 路由器 | 最佳 | WireGuard 常有内核模块支持，性能最好；策略路由原生支持；本身就是网关，天然不存在"回包绕路"的问题 |
| 树莓派 | 很好 | Pi Zero 2W（几十元到一百多）就够用；完整 Linux，`ip rule` 随便配；功耗极低，适合常年开机 |
| 闲置 x86 小主机 | 好 | 装 Debian/Ubuntu，能力等同树莓派，性能更强 |
| 群晖等 NAS | 很好 | 本文使用的方案，前提是已经有一台常年开机的 NAS |
| 云服务器 VPS | 场景不符 | 技术上最省事，但出口 IP 是机房的，不是家里的，失去了"回家出网"的意义 |
| Mac | 不适合与 Surge/Clash 共存 | 已反复验证 macOS pf 策略路由不可靠；只跑 WireGuard、不需要分流共存时可以用 |

## 前置条件

- 一台 24 小时开机、支持 Docker 的 NAS 或 Linux 主机（本文以群晖 DSM 7.2 为例）
- 家用路由器：支持端口映射
- 家里有固定公网 IP（或已配置好 DDNS）
- 如果 NAS 所在网络里有 Surge/Clash 这类分流工具、且希望内层流量也走它分流，需要该工具支持"网关模式"（作为局域网其他设备的网关），并记下它的虚拟网关 IP

## 部署服务端

### 第一步：生成服务端密钥对

在 NAS 上（或任意能跑 `wg` 命令的机器上）：

```bash
wg genkey | tee server_private.key | wg pubkey > server_public.key
```

### 第二步：写 `wg0.conf`

```bash
sudo mkdir -p /volume1/docker/wireguard
sudo tee /volume1/docker/wireguard/wg0.conf > /dev/null <<'EOF'
[Interface]
PrivateKey = <server_private.key 的内容>
Address    = 10.13.13.1/24
ListenPort = 51820
PostUp     = iptables -t nat -A POSTROUTING -s 10.13.13.0/24 -o eth0 -j MASQUERADE; ip rule add from 10.13.13.0/24 lookup 100; ip route add default via 192.168.1.254 table 100
PostDown   = iptables -t nat -D POSTROUTING -s 10.13.13.0/24 -o eth0 -j MASQUERADE; ip rule del from 10.13.13.0/24 lookup 100 2>/dev/null || true; ip route del default via 192.168.1.254 table 100 2>/dev/null || true
EOF
sudo chmod 600 /volume1/docker/wireguard/wg0.conf
```

- `eth0` 换成 NAS 实际的物理网卡名
- `192.168.1.254` 换成 Surge/Clash 网关模式实际的虚拟网关地址；如果不需要内层流量分流，把 `ip rule`/`ip route` 那两条去掉，只留 `iptables` 那条 NAT 规则即可，等同于普通的 WireGuard 服务端

此时 `wg0.conf` 里还没有任何 `[Peer]`（客户端），见下面「添加客户端」。

### 第三步：Docker 启动容器

```bash
docker pull masipcat/wireguard-go:latest

docker run -d \
  --name wireguard \
  --network host \
  --cap-add NET_ADMIN \
  --cap-add SYS_MODULE \
  --device /dev/net/tun \
  -v /volume1/docker/wireguard/wg0.conf:/etc/wireguard/wg0.conf \
  --restart unless-stopped \
  masipcat/wireguard-go:latest
```

`--network host` 让容器直接操作宿主机的网络栈——`wg0` 接口、路由表、`iptables` 规则都在宿主机层面生效，这也是 `ip rule` 策略路由能生效的前提。镜像不依赖内核版本（用户态实现），DSM 升级不受影响。

### 第四步：路由器端口映射

将 **UDP 51820** 端口转发到 NAS 的内网 IP。

| 字段 | 值 |
|------|----|
| 协议 | UDP |
| 外部端口 | 51820 |
| 内部 IP | NAS 的内网 IP |
| 内部端口 | 51820 |

## 添加 / 删除客户端

服务端没有自动化脚本（这块沿用手动流程），每台设备三步：

### 添加

**1. 生成客户端密钥对、分配 VPN 子网 IP**（`10.13.13.x`，从 `.2` 开始递增，`.1` 是服务端自己）：

```bash
wg genkey | tee client_private.key | wg pubkey > client_public.key
```

**2. 把 `[Peer]` 追加进服务端 `wg0.conf`**：

```bash
sudo tee -a /volume1/docker/wireguard/wg0.conf > /dev/null <<EOF

# Client: <设备名>
[Peer]
PublicKey  = <client_public.key 的内容>
AllowedIPs = 10.13.13.x/32
EOF
```

**3. 热加载到运行中的容器**（不用重启容器）：

```bash
docker exec wireguard wg set wg0 peer <client_public.key 的内容> allowed-ips 10.13.13.x/32
```

**4. 生成客户端配置文件**：

```ini
[Interface]
PrivateKey = <client_private.key 的内容>
Address    = 10.13.13.x/24
DNS        = 8.8.8.8, 8.8.4.4
MTU        = 1280

[Peer]
PublicKey           = <server_public.key 的内容>
Endpoint            = <家里公网IP或域名>:51820
AllowedIPs          = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```

导入方式：

| 系统 | 方式 |
|------|------|
| macOS / Windows | 安装 [WireGuard App](https://www.wireguard.com/install/)，导入 `.conf` 文件 |
| Linux | `sudo wg-quick up /path/to/xxx.conf` |
| iOS / Android | 安装 WireGuard App，用 `qrencode -t ansiutf8 < xxx.conf` 生成二维码扫码导入 |

> 不要一份配置文件给多台设备共用——WireGuard 按私钥识别 peer，多台设备用同一份配置会互相抢占连接，导致反复掉线。每台设备都单独生成一份。

### 删除

```bash
# 从运行中的容器摘除（立即生效）
docker exec wireguard wg set wg0 peer <该设备的公钥> remove

# 从 wg0.conf 里手动删掉对应的 [Peer] 块，防止容器重启后又加载回来
sudo nano /volume1/docker/wireguard/wg0.conf
```

删除后即使设备上还留着旧的 `.conf` 文件，也无法再连接。

## 验证

连上 VPN 后，在客户端上：

```bash
# 出口 IP 应该显示家里的公网 IP（如果内层流量走了分流工具的代理节点，会显示节点的 IP）
curl -4 https://ifconfig.me

# ping VPN 网关
ping 10.13.13.1

# ping 外网（验证转发和 NAT）
ping 8.8.8.8
```

在服务端容器里查看连接状态：

```bash
docker exec wireguard wg show
# 能看到 peer、握手时间、流量统计——只有 endpoint 没有 "latest handshake" 说明还没握手成功
```

宿主机抓包确认外层握手确实走了直连而不是被分流工具拦截：

```bash
tcpdump -ni eth0 udp port 51820
# 回包源地址应该是 NAS 自己的内网 IP；握手成功后应能看到密集的双向不定长数据包，
# 而不是每 5 秒一次孤零零的 148 字节握手重试包（后者是握手一直没成功的典型症状）
```

## 服务管理

```bash
# 停止
docker stop wireguard

# 启动
docker start wireguard

# 重启（配置改了之后用这个让 PostUp 重新执行）
docker restart wireguard

# 查看日志
docker logs wireguard

# 确认当前状态
docker exec wireguard wg show
```

## 常用命令

```bash
# 查看 VPN 连接状态及流量统计
docker exec wireguard wg show

# 重启 WireGuard
docker restart wireguard

# 查看容器日志
docker logs -f wireguard

# 查看 NAT / 策略路由是否生效
docker exec wireguard iptables -t nat -L POSTROUTING -n
docker exec wireguard ip rule list
docker exec wireguard ip route show table 100

# 抓包调试（宿主机上跑，看 51820 端口流量）
tcpdump -ni eth0 udp port 51820
```

## Mac 原生部署（无 Surge/Clash 共存需求时）

如果不需要跟同机的 Surge/Clash 分流工具共存（比如家里只有一台 Mac 常年开机，没有额外的分流需求），可以直接用本仓库自带的脚本在 Mac 上跑，更省事：

```bash
sudo bash setup-server.sh                              # 初始化服务端
sudo bash add-client.sh <设备名> <家里公网IP或域名>       # 生成客户端配置
sudo bash remove-client.sh <设备名>                      # 删除客户端
```

脚本自动处理密钥生成、`pf` NAT 规则、`LaunchDaemon` 开机自启、客户端配置生成。原理和踩坑跟上面的 NAS 方案是同一套 WireGuard 机制，差异主要在 macOS 特有的 `pfctl`/`LaunchDaemon`，脚本内部已经处理，不需要手动干预。
