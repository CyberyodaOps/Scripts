# 🛠️ System Administration Cross-Platform Command Reference

This repository serves as a quick-reference guide for system administrators and network engineers operating in mixed-OS environments. It maps common daily administrative actions across standard Windows Command Prompt (CLI), PowerShell, and Enterprise Linux (Bash).

## 📑 Table of Contents
1. [Network Diagnostics & Connection Audits](#-network-diagnostics--connection-audits)
2. [Domain Name System (DNS) Troubleshooting](#-domain-name-system-dns-troubleshooting)
3. [System Inventory, Diagnostics & File Operations](#-system-inventory-diagnostics--file-operations)
4. [Process, Task & Service Controls](#️-process-task--service-controls)
5. [Disk Volumes & Storage Maintenance](#-disk-volumes--storage-maintenance)
6. [Remote Sessions & Network File Shares](#-remote-sessions--network-file-shares)

---

## 🌐 Network Diagnostics & Connection Audits

| CLI | PowerShell | Linux | Action |
|---|---|---|---|
| `ipconfig /all` | `Get-NetIPConfiguration` | `ip address show` | Displays full network interface configuration. |
| `ipconfig /release` | `Update-NetIPAddress -Release` | `sudo dhclient -r` | Drops the current DHCP IPv4 address lease. |
| `ipconfig /renew` | `Update-NetIPAddress -Renew` | `sudo dhclient` | Requests a new DHCP IPv4 address lease. |
| `ping -t 8.8.8.8` | `Ping-Subnet -Continuous` | `ping 8.8.8.8` | Sends continuous ICMP Echo Requests to verify connectivity. |
| `tracert -d <host>` | `Test-NetConnection <host> -TraceRoute` | `traceroute -n <host>` | Traces the route path to a destination (bypassing DNS). |
| `pathping <host>` | N/A | `mtr -rwc 10 <host>` | Combined ping/traceroute network hop packet loss audit. |
| `netstat -ano` | `Get-NetTCPConnection` | `sudo ss -tulpn` | Displays active network connections, open ports, and PIDs. |
| `route print` | `Get-NetRoute` | `ip route show` | Displays the current kernel routing table. |

---

## 📛 Domain Name System (DNS) Troubleshooting

| CLI | PowerShell | Linux | Action |
|---|---|---|---|
| `ipconfig /flushdns` | `Clear-DnsClientCache` | `sudo systemd-resolve --flush-caches` | Purges the local DNS resolver cache. |
| `ipconfig /displaydns` | `Get-DnsClientCache` | `resolvectl statistics` | Prints current DNS resolver cache contents. |
| `nslookup <domain>` | `Resolve-DnsName <domain>` | `dig <domain>` | Queries default DNS for host records. |
| `nslookup <domain> <server>` | `Resolve-DnsName <domain> -Server <server>` | `dig @<server> <domain>` | Queries a targeted DNS server explicitly. |

---

## 💻 System Inventory, Diagnostics & File Operations

| CLI | PowerShell | Linux | Action |
|---|---|---|---|
| `systeminfo` | `Get-ComputerInfo` | `uname -a` | Pulls kernel, OS specifications, and host parameters. |
| `whoami /all` | `\[Security.Principal.WindowsIdentity\]::GetCurrent()` | `id` | Prints current user identity, groups, and privilege tokens. |
| `hostname` | `$env:COMPUTERNAME` | `hostname` | Returns the local machine name. |
| `sfc /scannow` | N/A | `rpm -Va` | Verifies core system file integrity and restores corrupted files. |
| `DISM /Online /RestoreHealth` | `Repair-WindowsImage -Online -RestoreHealth` | N/A | Repairs the system image store using online sources. |
| `robocopy <src> <dst> /MIR` | `Copy-Item -Recurse -Force` | `rsync -avz --delete <src> <dst>` | Mirrors directories recursively. |

---

## ⚙️ Process, Task & Service Controls

| CLI | PowerShell | Linux | Action |
|---|---|---|---|
| `tasklist` | `Get-Process` | `ps aux` | Displays currently running processes. |
| `taskkill /PID <id> /F` | `Stop-Process -Id <id> -Force` | `sudo kill -9 <pid>` | Force-terminates a target process by its PID. |
| `sc query <service>` | `Get-Service <service>` | `systemctl status <service>` | Queries the running status of a background service. |
| `sc stop <service>` | `Stop-Service <service>` | `sudo systemctl stop <service>` | Issues a command to stop a designated service. |
| `sc start <service>` | `Start-Service <service>` | `sudo systemctl start <service>` | Issues a command to start a designated service. |
| `sc config <service> start=disabled` | `Set-Service <service> -StartupType Disabled` | `sudo systemctl disable <service>` | Disables a service from automatically starting at boot. |

---

## 💾 Disk Volumes & Storage Maintenance

| CLI | PowerShell | Linux | Action |
|---|---|---|---|
| `chkdsk C: /scan` | `Repair-Volume -DriveLetter C -Scan` | `sudo fsck -n /dev/sda1` | Performs an online volume sanity check for corruption. |
| `wmic logicaldisk` | `Get-Volume` | `df -h` | Retrieves disk volume size variables and free space. |
| `diskpart` | `Get-Disk` | `sudo fdisk -l` | Launches native CLI utility to partition, format, or clear drives. |

---

## 🔌 Remote Sessions & Network File Shares

| CLI | PowerShell | Linux | Action |
|---|---|---|---|
| `mstsc /v:<host>` | N/A | `ssh -X <user>@<host>` | Launches Graphical Remote Desktop / GUI tunneling. |
| `ssh <user>@<host>` | `Enter-PSSession -ComputerName <host>` | `ssh <user>@<host>` | Establishes a secure shell terminal session. |
| `net use \\<pc>\c$` | `New-PSDrive -Name "X" -PSProvider FileSystem` | `sudo mount -t cifs` | Maps or mounts a remote network file share locally. |
| `net use \* /delete` | `Remove-PSDrive` | `sudo umount -a -t cifs` | Terminates and disconnects all network file shares. |

---
*Generated for enterprise IT and infrastructure defense operations.*
