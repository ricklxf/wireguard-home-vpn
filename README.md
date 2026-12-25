<p align="center">
  <a href="README.md">🇨🇳 简体中文</a> | <a href="README_EN.md">🇺🇸 English</a>
</p>

# WireGuard Home VPN

服务端跑在群晖 NAS（Docker）上，让公司电脑/手机的流量经由家里出网；同时家里的 Mac 上继续跑 Surge 全权分流，两者互不干扰。

## 架构

```
公司电脑 / 手机（客户端）
    │
    │  WireGuard 加密隧道（UDP 51820）
    │
家用路由器（端口映射 51820 → NAS）
    │
群晖 NAS（服务端，Docker 容器 --network host）
    ├─ wg0 接口解密，源地址 10.13.13.x
    │
    ├─ 外层：WireGuard 自己的握手/回包（源地址是 NAS 自己的 IP）
    │   └─ 走主路由表默认网关 → 家用路由器 → 直连互联网
    │
    └─ 内层：客户端解密后的真实流量（源地址 10.13.13.x）
        └─ ip rule 策略路由单独指向 → Mac 的 Surge 网关模式 → 按 Surge 规则分流出网
```

外层（隧道本身）和内层（隧道里的真实流量）走两条完全独立的路径，互不干扰——这是这套方案能同时满足"VPN 稳定连得上"和"流量走 Surge 分流"的关键。

## 快速开始

需要一台 24 小时开机的 NAS 或 Linux 主机、能做端口映射的路由器，以及公网 IP 或 DDNS。

1. 按 [docs/server.md](docs/server.md) 生成密钥、写 `wg0.conf`、启动容器。
2. 在路由器上把 UDP 51820 转发到 NAS。
3. 为每台设备单独生成配置并导入，不要多台共用一份。
4. 公司电脑要同时访问内网和家里，再按 [docs/windows.md](docs/windows.md) 设置分流。

家里只有一台 Mac、又不跑 Surge 或 Clash 时，可以直接用本仓库的脚本：

```bash
sudo bash setup-server.sh                              # 初始化服务端
sudo bash add-client.sh <设备名> <家里公网IP或域名>       # 生成客户端配置
sudo bash remove-client.sh <设备名>                      # 删除客户端
```

## 文档

| 文件 | 内容 |
|------|------|
| [docs/server.md](docs/server.md) | 为什么用 NAS、替代设备、部署、增删客户端、验证、常用命令 |
| [docs/windows.md](docs/windows.md) | Windows 分流：配置、路由脚本、计划任务 |
| [docs/how-it-works.md](docs/how-it-works.md) | 加密、NAT、策略路由和 MTU 的原理 |
| [docs/pitfalls/](docs/pitfalls/README.md) | 踩坑记录，出问题先看这里 |

## 安全说明

- **密钥文件不入 Git**：`.gitignore` 已排除 `*.key` 和 `clients/` 目录，不要手动 `git add` 密钥文件
- **服务端私钥权限 600**：无论是 NAS 上的 `wg0.conf` 还是 Mac 上 `$(brew --prefix)/etc/wireguard/`，都只应该 root/管理员可读
- **客户端配置文件权限 600**：生成后妥善保管，泄露等同于泄露私钥
- **定期轮换密钥**：为设备重新生成一份新密钥即可让旧配置作废
