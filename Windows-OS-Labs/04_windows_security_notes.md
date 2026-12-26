# Unit 1.4: Windows Security Notes (Ubuntu CLI Equivalents)

Quick wrap-up for Cisco Operating Systems Basics Unit 1.4. I'm running Ubuntu natively on my Acer Aspire 5742 instead of keeping a heavy local VM around, so I'm documenting the Windows security tools from the module alongside the Linux/Ubuntu CLI equivalents I actually use to verify the same concepts.

| Windows Tool / Command | What It's For | Ubuntu / Linux Equivalent |
| :--- | :--- | :--- |
| `netstat -ano` | Checking active connections, open ports, and PIDs | `ss -tulnp` |
| Event Viewer (`eventvwr.msc`) | Reviewing system, app, and security logs | `journalctl -n 10 --no-pager` |
| Windows Update | Patching known vulnerabilities | `sudo apt update && sudo apt upgrade` |
| Local Security Policy (`secpol.msc`) | Password rules, lockouts, and account policies | `/etc/pam.d/` & `chage` / `passwd` |
| Windows Defender | Malware scanning and real-time protection | ClamAV / system hardening checks |
| Windows Defender Firewall | Allowing or blocking traffic rules | `sudo ufw status` |

## Quick Terminal Checks
Ran these on Ubuntu to sanity-check sockets and logs before moving on to Module 2:

```text
lemohang@lemohang-Aspire-5742:~/IT-Support-Labs/Windows-OS-Labs$ ss -tulnp
Netid    State     Recv-Q    Send-Q       Local Address:Port         Peer Address:Port    Process                                
udp      UNCONN    0         0               127.0.0.54:53                0.0.0.0:*                                              
udp      UNCONN    0         0            127.0.0.53%lo:53                0.0.0.0:*                                              
udp      UNCONN    0         0                  0.0.0.0:53895             0.0.0.0:*                                              
udp      UNCONN    0         0                  0.0.0.0:50001             0.0.0.0:*                                              
udp      UNCONN    0         0              224.0.0.251:5353              0.0.0.0:*        users:(("chrome",pid=3404,fd=101))    
udp      UNCONN    0         0                  0.0.0.0:5353              0.0.0.0:*                                              
udp      UNCONN    0         0                     [::]:55264                [::]:*                                              
udp      UNCONN    0         0                     [::]:5353                 [::]:*                                              
tcp      LISTEN    0         4096             127.0.0.1:631               0.0.0.0:*                                              
tcp      LISTEN    0         10                 0.0.0.0:7070              0.0.0.0:*                                              
tcp      LISTEN    0         511              127.0.0.1:39355             0.0.0.0:*        users:(("code",pid=9316,fd=72))       
tcp      LISTEN    0         4096         127.0.0.53%lo:53                0.0.0.0:*                                              
tcp      LISTEN    0         100                0.0.0.0:25                0.0.0.0:*                                              
tcp      LISTEN    0         4096               0.0.0.0:22                0.0.0.0:*                                              
tcp      LISTEN    0         4096            127.0.0.54:53                0.0.0.0:*                                              
tcp      LISTEN    0         10                    [::]:7070                 [::]:*                                              
tcp      LISTEN    0         100                   [::]:25                   [::]:*                                              
tcp      LISTEN    0         4096                  [::]:22                   [::]:*                                              
tcp      LISTEN    0         4096                 [::1]:631                  [::]:* 