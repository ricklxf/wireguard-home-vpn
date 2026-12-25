# Windows 客户端

[← 踩坑索引](README.md)

## 路由与脚本

### `route add` 不指定接口时可能绑错网卡

网关写对了（`10.13.13.1`），但 Windows 自动判断"哪张网卡能到达这个网关"时，有时会错误地绑定到物理网卡而非 WireGuard 隧道网卡，导致路由形同虚设。必须用 `IF <接口编号>` 显式指定，编号通过 `route print -4`（查看 `Interface List` 里 "WireGuard Tunnel" 对应的编号）获取，每次重启可能变化，脚本里建议动态查询而非写死。

### `PostUp`/`PostDown` 在 Windows 客户端上可能完全不执行

部分版本的官方 GUI 客户端不会运行配置文件里的 `PostUp`/`PostDown` 脚本（日志里也不会有任何相关记录），不要假设它一定生效，务必用 `route print` 实测验证。不生效时改用手动批处理脚本，或注册 Windows 计划任务在开机/连接后触发。

### 批处理多命令分隔符

Windows `cmd.exe` 用 `&` 连接多条命令，不是 Unix 风格的 `;`（`;` 在部分场景会被当成注释符处理，导致整行被忽略）。

### 不带 `-p` 的路由会在没有重启的情况下消失

笔记本睡眠/唤醒、WiFi 短暂断开重连都可能触发系统清理非持久化路由，症状是"机器没重启，VPN 内网访问突然又不通了"。用 `route print -4` 能看到该路由确实不见了。解决办法是给公司网段的路由加 `-p`，默认路由则靠网络事件任务重新添加；如果同时用了 `IF <接口编号>` 硬编码接口，持久化记录在真正重启后可能因为接口编号变化而失效或错位，所以开机脚本里要在添加前先 `route delete` 清一次兜底。

### 接口"别名"和"描述"不是一回事，脚本按名字查询接口时容易查错

`route print -4` 的 `Interface List` 里显示的是驱动描述（通常固定为 "WireGuard Tunnel"），而 `netsh interface ipv4 show interfaces` 显示的是接口**别名**，别名等于导入配置时的隧道/客户端名称（如 `work-macbook`），不是 "WireGuard Tunnel"。用 `netsh` 查询时如果按描述文本去匹配，会永远匹配不到——脚本里的等待循环会卡死不退出（计划任务查询会显示 `Status: Running` 且 `Last Result: 267009` 长期不变）。脚本里 `findstr` 要匹配的是**客户端名称**，不是 "WireGuard Tunnel"。

### 手动断开重连 WireGuard 后路由会再次失效，`-p` 也救不了

`-p` 持久化解决的是"网卡还在、路由被系统清空"的场景（睡眠/唤醒、短暂断网）；但手动 Deactivate 再 Activate 时，WireGuard 的虚拟网卡是被整个销毁重建的，绑定在旧网卡对象上的路由随之失效，跟持久化与否无关。只在开机时触发一次的计划任务覆盖不到这种情况，必须换成网络状态变化事件触发（见 [windows.md](../windows.md)）。同时等待循环不能写成无限等待：事件触发可能因为纯 WiFi 抖动而不涉及 WireGuard，若循环无限等下去，配合任务的 `IgnoreNew`（防止并发）设置会导致任务一直卡在"运行中"，后续 WireGuard 真正重连时的触发事件被直接丢弃——所以脚本必须有超时退出。

## 开机与内网访问

### 开机后 WiFi 没网，隧道也起不来

**现象**：开机后 WiFi 没有网络，WireGuard 日志反复出现 `Host not found when resolving <域名> at boot time`，约 2 分钟后隧道退出。

**马上恢复**：管理员 PowerShell 运行 `Restart-Service WlanSvc -Force`（2026-12-25 实测有效）。隧道没自动起来的话，再手动激活。

**自动恢复**：保存为 `C:\Scripts\wlan-boot-fix.ps1`。它 ping 不通 WLAN 网关时才重启 WLAN 服务，最多 8 次，通了再运行路由脚本：

```powershell
$log = 'C:\Scripts\wlan-boot-fix.log'
function Log($m) { "$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss') $m" | Out-File $log -Append -Encoding utf8 }
function Test-Wlan {
    $gw = (Get-NetRoute -DestinationPrefix '0.0.0.0/0' -InterfaceAlias 'WLAN' -ErrorAction SilentlyContinue | Select-Object -First 1).NextHop
    if (-not $gw) { return $false }
    return (Test-Connection $gw -Count 2 -Quiet)
}
for ($i = 0; $i -le 8; $i++) {
    for ($j = 0; $j -lt 4; $j++) {
        if (Test-Wlan) {
            Log "OK, restarts=$i"
            cmd /c C:\Scripts\wg-routes.bat | Out-Null
            exit 0
        }
        Start-Sleep -Seconds 5
    }
    if ($i -lt 8) {
        Log "no network, restarting WlanSvc"
        Restart-Service WlanSvc -Force
    }
}
Log 'FAILED after 8 restarts'
exit 1
```

管理员 PowerShell 注册一次（不是管理员会报 `Access is denied`）：

```powershell
$action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -ExecutionPolicy Bypass -File C:\Scripts\wlan-boot-fix.ps1'
$triggers = (New-ScheduledTaskTrigger -AtStartup), (New-ScheduledTaskTrigger -AtLogOn)
$principal = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount -RunLevel Highest
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable -MultipleInstances IgnoreNew -ExecutionTimeLimit (New-TimeSpan -Minutes 10)
Register-ScheduledTask -TaskName 'WlanBootFix' -Action $action -Trigger $triggers -Principal $principal -Settings $settings -Force
```

**踩过的坑**：

- 以前用自己的账户建过一个“开机 30 秒后重启 WlanSvc”的任务，后来开机时不再运行，也没有任何提示。任务里存着账户密码，怀疑是密码失效，未证实。所以这里改用 `SYSTEM`，不需要密码。
- 一开始误以为是永久默认路由造成的，删掉后重启仍然没网。先分清是网卡没网还是路由不对，再动手。
- `.bat` 里不要写中文注释：UTF-8 文件在中文 Windows 下可能读乱，并吞掉下一行命令。

**状态**：在网络正常时运行过；开机断网时能否自动恢复还没验证。

**原因**：系统日志显示 `Dhcp` 服务开机启动失败（事件 7023，错误 0x6D9“终结点映射器中没有更多的终结点可用”），`WinHttpAutoProxySvc`、`Wcmsvc`、`WlanSvc` 依次因依赖失败没启动（事件 7001）。手动启动 WlanSvc 会把整条依赖重新拉起来。

**根治（2026-12-25 已改，效果还待观察）**：这台电脑 `Dhcp` 的启动依赖是空的，推断它有时比 `NSI` 先启动，所以时有时无地失败（30 天 10 次）。先运行 `sc.exe qc Dhcp`，确认 `DEPENDENCIES` 是空的，再用管理员 PowerShell 补上，下次开机生效：

```powershell
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\Dhcp -Name DependOnService -PropertyType MultiString -Value 'NSI','Afd' -Force
```

过一两周，系统日志里不再有 `Dhcp` 的 7023 事件才算修好。

### 公司内网专属网站访问不了（403 / 假 IP）

现象：公司某些系统只允许内网 IP 访问，连 VPN 后打开报 403 或直接打不开。

原因：DNS 查询也会经隧道到家里，如果服务端所在网络里的分流工具（Surge/Clash）开着 fake-ip，DNS 会被拦截返回假 IP（`198.18.0.0/15` 段之类），公司服务器不认这个假 IP。

排查：

```cmd
nslookup <域名>
```

对比连 VPN 前后解析结果是否一致，若连 VPN 后解析出 `198.18.x.x` 就是这个原因。

解决：不依赖 DNS，直接在 Windows hosts 文件里写死真实 IP（管理员 CMD）：

```cmd
echo <真实IP> <域名> >> C:\Windows\System32\drivers\etc\hosts
```

**这只解决了一半**：hosts 文件只处理 DNS 解析，让 Windows 拿到正确的真实 IP，但拿到 IP 之后，"默认全走隧道"这条规则依然会把发往这个 IP 的流量吸进隧道绕去家里——公司服务器一看这个连接不是从公司内网发起的，一样会拒绝（现象跟假 IP 那次很像，但根子已经不是 DNS 了）。完整修复还要**再给这个真实 IP 单独加一条路由，直连本地网关、不走隧道**（跟 [Windows 分流脚本](../windows.md)的默认路由是同一批命令，一起维护）：

```cmd
route add <真实IP> mask 255.255.255.255 <公司本地网关> metric 1 IF !PHYS_IF! -p
```

**踩过的坑**：公司本地网络的网关地址后续变了（换工位、公司网络重新装修），这条路由的下一跳网关没跟着改，导致路由指向一个不存在的下一跳，形同虚设，症状会跟当初没加这条路由时一模一样——排查时容易先怀疑 hosts 文件是不是又被清空了，其实 hosts 没问题，是这条路由的网关过期了。**目标 IP 不用动，只改网关这一个字段。**

同时把该 IP 所在网段加入 [手动路由脚本](../windows.md)，确保这个 IP 走本地网络而非隧道。
