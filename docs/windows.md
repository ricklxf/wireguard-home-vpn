# Windows 客户端分流（内网走公司，外网走家里）

[← 返回 README](../README.md)

需求：公司电脑连 VPN 后，访问公司内网（打印机、内网系统）走公司本地网络，其余流量（含被墙网站）经家里出网。这部分是**客户端侧**的配置，跟服务端具体跑在哪台机器上无关，服务端从 Mac 搬到 NAS 之后，Windows 这边的配置和路由脚本完全不用改。

## 为什么不能靠 AllowedIPs 排除网段

直觉做法是把公司内网段从 `AllowedIPs` 里排除（用互补 CIDR 列表覆盖除公司网段外的所有地址）。实测在 Windows 上会失败：

- **官方 WireGuard Windows 客户端内置防泄漏保护**：当 `AllowedIPs` 约等于覆盖全部 IPv4 地址空间时（无论写一条 `0.0.0.0/0` 还是拆成几十条碎片 CIDR），客户端会在标准路由表之外，用 Windows Filtering Platform 再加一层拦截，专门屏蔽"绕过隧道"的流量——这是它的安全特性，不是 bug，但会连带误伤自己所在网段的正常通信。
- 现象：`route print` 显示的路由表完全正确（公司网段走物理网卡的 on-link 路由），但 `ping`/`tracert` 到同网段设备依然 `General failure`。断开 VPN 立即恢复，`netsh int ip reset` + 重启也无效——说明问题不在路由表或系统状态，而在客户端自身的过滤逻辑。

## 正确方案：Table = off + 手动路由

让 WireGuard 客户端完全不接管路由表，绕开它内置的防泄漏逻辑，改用标准 Windows 路由手动控制：

```ini
[Interface]
PrivateKey = <客户端私钥>
Address    = 10.13.13.2/24
DNS        = 8.8.8.8, 8.8.4.4
Table      = off

[Peer]
PublicKey  = <服务端公钥>
Endpoint   = <家里公网IP或域名>:51820
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```

`AllowedIPs` 保持 `0.0.0.0/0`（这只影响加密路由判断，不再驱动系统路由表），`Table = off` 让路由表完全交给我们手动管理。

## 手动路由脚本（管理员权限运行）

```batch
@echo off
setlocal enabledelayedexpansion

set RETRY=0
:wait
set WG_IF=
for /f "tokens=1" %%i in ('netsh interface ipv4 show interfaces ^| findstr /C:"<客户端名称，如 work-macbook>"') do set WG_IF=%%i
if "!WG_IF!"=="" (
    set /a RETRY+=1
    if !RETRY! GEQ 30 exit /b
    timeout /t 2 >nul
    goto wait
)

route delete 0.0.0.0 mask 0.0.0.0 10.13.13.1 >nul 2>&1
route add 0.0.0.0 mask 0.0.0.0 10.13.13.1 metric 1 IF !WG_IF!
route add <公司内网段> mask <掩码> <公司本地网关> metric 1 -p
```

等待循环最多重试 30 次（约 60 秒），超时直接退出，不再无限等待——原因见[手动断开重连后路由失效](pitfalls/windows.md)那条。

第一条是"默认全走隧道"，第二条起是"精确排除走本地"——Windows 路由按最长前缀匹配优先，精确网段路由永远赢过 `0.0.0.0/0`，不需要考虑添加顺序。

公司网段的路由加 `-p`（持久化），防止睡眠/唤醒或短暂断网后被系统清掉。**指向隧道的默认路由不加 `-p`**：加了会在重启后、隧道还没起来时留下一条走不通的默认路由；它丢了会由下面的网络事件任务重新加上。加之前先 `route delete`（忽略报错），清掉以前留下的永久记录。

## 让路由脚本在开机和 WireGuard 重连时都自动运行

前提：WireGuard 隧道本身已设置开机自动连接。

将上面的路由脚本保存为 `C:\Scripts\wg-routes.bat`，管理员 PowerShell 执行一次（仅需一次）：

```powershell
$action = New-ScheduledTaskAction -Execute "C:\Scripts\wg-routes.bat"
$trigger1 = New-ScheduledTaskTrigger -AtStartup

$class = Get-CimClass MSFT_TaskEventTrigger root/Microsoft/Windows/TaskScheduler
$trigger2 = New-CimInstance -CimClass $class -ClientOnly
$trigger2.Subscription = @'
<QueryList><Query Id="0" Path="Microsoft-Windows-NetworkProfile/Operational"><Select Path="Microsoft-Windows-NetworkProfile/Operational">*[System[(EventID=10000 or EventID=10001)]]</Select></Query></QueryList>
'@
$trigger2.Enabled = $true

$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -MultipleInstances IgnoreNew

Register-ScheduledTask -TaskName "WireGuard-Routes" -Action $action -Trigger @($trigger1,$trigger2) -Principal $principal -Settings $settings -Force
```

以 `SYSTEM` 权限触发，不弹 UAC 确认。`EventID 10000/10001`（网络已连接/已断开）在任意网卡状态变化时都会触发一次，包括 WireGuard 断开重连；脚本本身是幂等的（默认路由先删再加，其余路由带 `-p` 已存在也不报错），触发得比实际需要更频繁也无害。`IgnoreNew` 防止事件密集触发时脚本并发跑，前提是脚本自身有超时退出（见[手动断开重连后路由失效](pitfalls/windows.md)那条），否则一次卡死的等待会挡住后续所有触发。

## 出问题时

开机后没网、内网网站打不开、路由突然失效，见 [Windows 踩坑](pitfalls/windows.md)。
