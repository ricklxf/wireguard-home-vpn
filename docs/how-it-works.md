# 原理说明

[← 返回 README](../README.md)

## WireGuard 协议

- 基于 **UDP**，延迟低，NAT 穿透友好
- 加密套件固定：Curve25519（密钥交换）+ ChaCha20-Poly1305（加密）+ BLAKE2s（哈希）
- 无协商过程，没有"配置错误"的空间，攻击面极小
- 代码量约 4000 行，经过独立安全审计（2019 年 Trail of Bits）
- 2020 年合并进 Linux 内核 5.6；本方案用的用户态实现 `wireguard-go` 不依赖内核版本，适合跑在 Docker 容器里

## TUN 虚拟网卡

`wg-quick up wg0` 在系统里创建一张虚拟网卡（Linux 上通常直接叫 `wg0`，macOS 上是 `utun*`）。应用发出的包经路由表送往这张虚拟网卡，WireGuard 加密后从真实网卡发出；收到的 UDP 包解密后写回虚拟网卡，对上层应用透明。

## IP 转发 + NAT

```bash
sysctl -w net.ipv4.ip_forward=1   # Linux；macOS 是 net.inet.ip.forwarding
```

默认系统只转发目标是本机的包，开启后内核会转发"路过的包"。客户端的 VPN IP（`10.13.13.x`）是私有地址，互联网不认识，NAT 规则把出包的源地址替换成服务端自己的 IP：

```
原始包：src=10.13.13.2  dst=8.8.8.8
经 NAT：src=192.168.1.110  dst=8.8.8.8   ← 互联网看到的
回包：  src=8.8.8.8       dst=192.168.1.110
还原：  src=8.8.8.8       dst=10.13.13.2 ← 送回给客户端
```

Linux 上用 `iptables -t nat -A POSTROUTING ... -j MASQUERADE` 实现，连接状态表自动完成回包还原。

## 内外分层路由（策略路由）

`ip rule` 按**源地址**把流量分流到不同的路由表：WireGuard 自己生成的握手/回包源地址是服务端本机 IP，走主路由表（默认网关，直连出网）；客户端解密后的真实流量源地址是 `10.13.13.x`，被单独的 `ip rule from 10.13.13.0/24 lookup 100` 拦下，走 table 100 里配置的网关（比如 Surge 的网关模式虚拟 IP）。两条路径完全独立，互不影响。

## MTU

WireGuard 封装会增加约 60 字节的头部开销。客户端配置默认设置 `MTU = 1280`（保守值），避免大包超出物理网卡 MTU（1500）被丢弃。ICMP ping 包小，不受影响；TCP/HTTPS 的大包如不设置 MTU 容易出现"能 ping 通但无法浏览网页"的现象。

## 容器持久化

`--restart unless-stopped` 让 Docker 在 NAS 重启后自动拉起容器；容器内 `wg-quick` 每次启动都会重新执行 `PostUp` 里的策略路由和 NAT 规则，不依赖任何手动干预。
