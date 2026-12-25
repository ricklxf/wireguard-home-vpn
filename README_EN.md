<p align="center">
  <a href="README.md">🇨🇳 简体中文</a> | <a href="README_EN.md">🇺🇸 English</a>
</p>

# WireGuard Home VPN

The server runs on a Synology NAS (Docker), routing traffic from a work computer or phone home through your house; meanwhile a Mac on the same network keeps running Surge with full traffic-splitting control, and the two don't interfere with each other.

## Architecture

```
Work computer / phone (client)
    │
    │  WireGuard encrypted tunnel (UDP 51820)
    │
Home router (port forward 51820 → NAS)
    │
Synology NAS (server, Docker container --network host)
    ├─ wg0 interface decrypts, source address 10.13.13.x
    │
    ├─ Outer layer: WireGuard's own handshake/reply packets (sourced from the NAS's own IP)
    │   └─ Uses the main routing table's default gateway → home router → straight to the internet
    │
    └─ Inner layer: the client's decrypted real traffic (sourced from 10.13.13.x)
        └─ Policy-routed via ip rule to → the Mac's Surge Gateway Mode → split per Surge's rules
```

The outer layer (the tunnel itself) and the inner layer (the real traffic inside the tunnel) take two completely independent paths that never interfere with each other — this is the key that lets this setup satisfy both "the VPN reliably connects" and "traffic goes through Surge's splitting" at the same time.

## Quick start

You need a NAS or Linux host that is always on, a router that can forward ports, and a public IP address or DDNS.

1. Follow [docs/server.md](docs/server.md) to generate keys, write `wg0.conf` and start the container.
2. Forward UDP 51820 on the router to the NAS.
3. Generate a separate configuration for each device and import it. Never share one between devices.
4. If a work computer needs both the company network and home, set up split tunneling with [docs/windows.md](docs/windows.md).

If you only have one Mac at home and do not run Surge or Clash on it, the scripts here are enough:

```bash
sudo bash setup-server.sh                                      # set up the server
sudo bash add-client.sh <device name> <home public IP or domain>   # create a client configuration
sudo bash remove-client.sh <device name>                       # remove a client
```

## Documentation

All of these are in Chinese only.

| File | Contents |
|------|------|
| [docs/server.md](docs/server.md) | Why a NAS, alternatives, deployment, adding and removing clients, verification, common commands |
| [docs/windows.md](docs/windows.md) | Windows split tunneling: configuration, routing script, scheduled task |
| [docs/how-it-works.md](docs/how-it-works.md) | How encryption, NAT, policy routing and MTU work |
| [docs/pitfalls/](docs/pitfalls/README.md) | Pitfalls; look here first when something breaks |

## Security notes

- **Key files are not committed to Git**: `.gitignore` excludes `*.key` and the `clients/` directory — don't manually `git add` key files
- **Server private key permissions 600**: whether it's `wg0.conf` on the NAS or `$(brew --prefix)/etc/wireguard/` on a Mac, it should only be readable by root/an administrator
- **Client config file permissions 600**: keep it safe after generation — leaking it is equivalent to leaking the private key
- **Rotate keys periodically**: generating a fresh keypair for a device invalidates its old config
