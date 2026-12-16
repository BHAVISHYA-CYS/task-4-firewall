# Task 4: Setup and Use a Firewall on Windows

**Objective:** Configure and test basic firewall rules to allow or block traffic.
**Tools:** Windows Defender Firewall with Advanced Security, PowerShell
**System:** Windows 11 PC
**Test device:** Android phone with a port scanner app, with the PC connected to the phone's hotspot

## Result

| Test | Rule in place | Port 23 from the phone |
|---|---|---|
| Before | Allow TCP 23 | **Open** (Open: 1, Closed: 0) |
| After | Block TCP 23 added | **Closed** (Open: 0, Closed: 1) |

## Steps performed

### 1. Opened the firewall and listed the current rules

Opened `wf.msc` and selected **Inbound Rules**. The firewall was on for all profiles. By default, inbound connections were blocked and outbound connections were allowed unless a rule said otherwise.

![Current rules](screenshots/1-current-rules.png)

### 2. Opened port 23 temporarily for a "before" test

A temporary allow rule and a listener were used so there was a working connection to block.

```powershell
New-NetFirewallRule -DisplayName "Test Allow 23" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Allow
$l = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Any, 23)
$l.Start()
Get-NetTCPConnection -LocalPort 23 -State Listen
```

**Problem solved:** the scanner first reported that the host was not reachable. Ping was then allowed temporarily, and the next scan worked.

```powershell
New-NetFirewallRule -DisplayName "Test Allow Ping" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow
```

**Result:** port 23 was open.

![Before the block](screenshots/2-before-block.png)

### 3. Blocked inbound port 23 (Telnet)

```powershell
New-NetFirewallRule -DisplayName "Block Telnet 23" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block
```

GUI equivalent: Inbound Rules > New Rule > Port > TCP, 23 > Block the connection > all profiles > name the rule.

![Block rule](screenshots/3-block-rule.png)

### 4. Tested the block

The same scan was repeated from the phone.

**Result:** port 23 was closed, even though the allow rule still existed.

![After the block](screenshots/4-after-block.png)

### 5. Saved the rule configuration

See [firewall-rule.txt](firewall-rule.txt).

```powershell
$r = Get-NetFirewallRule -DisplayName "Block Telnet 23"
$r | Format-List DisplayName, Enabled, Direction, Action, Profile | Out-File C:\task4\firewall-rule.txt
$r | Get-NetFirewallPortFilter | Format-List Protocol, LocalPort | Out-File C:\task4\firewall-rule.txt -Append
```

### 6. Removed the test rules to restore the original state

```powershell
$l.Stop()
Remove-NetFirewallRule -DisplayName "Block Telnet 23"
Remove-NetFirewallRule -DisplayName "Test Allow 23"
Remove-NetFirewallRule -DisplayName "Test Allow Ping"
```

![Rules removed](screenshots/5-rules-removed.png)

The SSH (port 22) step was skipped because the task only requires it on Linux.

## How the firewall filters traffic

Windows Firewall checks each connection's direction, protocol, port, IP address and program against its rules. If a rule matches, the connection is allowed or blocked. If nothing matches, the default policy applies, which is normally to block inbound and allow outbound traffic. An explicit block rule normally overrides an allow rule, as this test showed. The firewall is stateful, so replies to connections the PC starts are allowed automatically.

## Why port 23

Telnet sends data, including passwords, without encryption. SSH is the secure replacement.
