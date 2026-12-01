# Linux Cheat Sheet (revise in the morning)

Ubuntu 22.04/24.04 commands; **RHEL** differences in comments. Full explanations: [01 Learning Guide](./01_Linux_Learning_Guide.md) · scenarios: [03 Troubleshooting](./03_Linux_Troubleshooting_Scenarios.md) · Q&A: [04](./04_Linux_Interview_QA.md)

```bash
# Notation: "a|b|c" = choose one of the options;  ";" = separate commands
# ---------- System info ----------
cat /etc/os-release; uname -r; hostnamectl; uptime; nproc; lscpu; free -h; lsblk -f; df -hT; df -i
systemctl get-default; last -x reboot | head; timedatectl

# ---------- Processes ----------
ps aux --sort=-%cpu | head;  ps aux --sort=-rss | head
ps -eo pid,ppid,user,stat,ni,%cpu,%mem,etime,cmd --sort=-%cpu | head
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'     # zombies
ps -eo state,pid,wchan:30,cmd | awk '$1=="D"'  # stuck on I/O
pstree -p; pgrep -a nginx; pidof sshd; top (P/M/1/H/c); htop
kill PID (=TERM 15); kill -9 PID; kill -HUP PID; pkill -f pattern; kill -l
nice -n 10 cmd; renice -n 5 -p PID; ionice -c3 -p PID
jobs; bg; fg; nohup cmd &; disown; setsid cmd

# ---------- systemd / logs ----------
systemctl status|start|stop|restart|reload|enable --now|disable|mask svc
systemctl --failed; systemctl list-units --type=service; systemctl list-timers
systemctl cat svc; systemctl edit svc; systemctl daemon-reload; systemctl reset-failed svc
systemctl show svc -p MainPID,NRestarts,LimitNOFILE; systemd-analyze blame; systemd-analyze verify x.service
journalctl -u svc -f | -n 100 | --since "1 hour ago" | -p err -b | -k | -b -1 | --disk-usage | --vacuum-size=500M
dmesg -T | tail; tail -F /var/log/syslog   # RHEL: /var/log/messages, auth: /var/log/auth.log (RHEL /var/log/secure)

# ---------- Files & permissions ----------
ls -lahi; stat f; file f; namei -l /a/b/c/file; find / -xdev -name "*.conf" -mtime -1
chmod 750 f; chmod u+x,g-w,o= f; chmod -R g+rX dir; chown -R user:group dir
chmod 4755 (SUID) 2775 (SGID dir) 1777 (sticky); find / -xdev -perm -4000 -type f
umask; setfacl -m u:bob:rw f; getfacl f; chattr +i f; lsattr f
ln target hardlink; ln -s target symlink; readlink -f link

# ---------- Users ----------
useradd -m -s /bin/bash -G sudo alice; passwd alice; usermod -aG grp alice; userdel -r alice
id alice; getent passwd alice; chage -l alice; who; w; last; sudo -l; visudo -c   # RHEL group: wheel

# ---------- Disk / FS / LVM ----------
df -h; df -i; du -xh --max-depth=1 / | sort -h; find / -xdev -type f -size +500M -exec ls -lh {} +
lsof +L1; : > /proc/PID/fd/N; truncate -s 0 file
mount | column -t; findmnt; findmnt --verify; mount -a; mount -o remount,rw /mnt; umount -l /mnt; fuser -vm /mnt
blkid; mkfs.ext4 /dev/x; mkfs.xfs /dev/x; e2fsck -f /dev/x; xfs_repair /dev/x
pvs; vgs; lvs; pvcreate /dev/sdb; vgextend vg /dev/sdb; lvextend -r -L +10G /dev/vg/lv
resize2fs /dev/vg/lv (ext4); xfs_growfs /mount (xfs); growpart /dev/vda 1
swapon --show; mkswap /swapfile; swapon /swapfile

# ---------- Memory / CPU / perf ----------
free -h; cat /proc/meminfo; vmstat 1; mpstat -P ALL 1; pidstat 1; pidstat -d 1; pidstat -r 1
iostat -xz 1; sar -u|-r|-d|-n DEV|-n TCP,ETCP 1; cat /proc/pressure/{cpu,memory,io}
journalctl -k | grep -i oom; cat /proc/PID/status; cat /proc/PID/oom_score
strace -f -tt -T -p PID; strace -c cmd; perf top; perf record -g -p PID -- sleep 30; perf report
# apt-get install -y sysstat strace lsof psmisc stress-ng  (sysstat = iostat/mpstat/pidstat/sar)

# ---------- 60-second checklist ----------
uptime; dmesg -T | tail; vmstat 1 5; mpstat -P ALL 1 3; pidstat 1 3; iostat -xz 1 3; free -m; sar -n DEV 1 3; sar -n TCP,ETCP 1 3; top

# ---------- Limits / kernel ----------
ulimit -a; ulimit -n 65535; cat /proc/PID/limits; ls /proc/PID/fd | wc -l; cat /proc/sys/fs/file-nr
sysctl -a | grep x; sysctl -w k=v; echo "k = v" > /etc/sysctl.d/99-x.conf && sysctl --system
# service: LimitNOFILE=65536 in unit; login users: /etc/security/limits.d/*.conf
lsmod; modprobe mod; modinfo mod

# ---------- Network ----------
ip -br a; ip r; ip route get 8.8.8.8; ip -s link; ip neigh
ss -tulpn; ss -ltnp 'sport = :80'; ss -tanp state established; ss -s; lsof -i :80; fuser -v 80/tcp
ping -c3 h; tracepath h; mtr h; nc -zv h 443; curl -v URL; curl -o /dev/null -s -w '%{http_code} %{time_total}\n' URL
dig +short name; dig @1.1.1.1 name; getent hosts name; resolvectl status; cat /etc/resolv.conf /etc/hosts
tcpdump -i any -nn port 53 -c 20; ethtool eth0; ethtool -S eth0
iptables -L -n -v --line-numbers; nft list ruleset; ufw status   # RHEL: firewall-cmd --list-all
ip netns list; ip netns exec NS ip a; nsenter -t PID -n ss -tlnp; lsns

# ---------- SSH ----------
ssh-keygen -t ed25519; ssh-copy-id u@h; ssh -vvv u@h; ssh -J bastion u@h
ssh -fN -L 8080:internal:80 bastion; ssh -R 9000:localhost:3000 h; ssh -D 1080 bastion
sshd -t; sshd -T | grep -i passwordauth; systemctl reload ssh   # RHEL: sshd
chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_ed25519

# ---------- Packages ----------
apt update; apt install -y p; apt remove|purge p; apt-cache policy p; dpkg -l; dpkg -L p; dpkg -S /file; apt-mark hold p
# RHEL: dnf install -y p; dnf remove p; rpm -qa; rpm -ql p; rpm -qf /file; dnf provides '*/file'; dnf history

# ---------- cron / timers / logrotate ----------
crontab -e; crontab -l; ls /etc/cron.d; journalctl -u cron     # RHEL: crond, /var/log/cron
# m h dom mon dow   */5 * * * *  /full/path/script.sh >> /var/log/x.log 2>&1   (escape % as \%)
systemctl list-timers; systemd-analyze calendar "*-*-* 02:00"
logrotate -d /etc/logrotate.d/x; logrotate -f /etc/logrotate.d/x

# ---------- Text processing ----------
grep -rin "err" /var/log --include=*.log; grep -v '^#' f | grep -v '^$'; grep -E 'a|b'; grep -c; grep -o
sed -n '10,20p' f; sed -i.bak 's/old/new/g' f; sed -i '/pattern/d' f
awk '{print $1}' f; awk -F: '$3>=1000{print $1}' /etc/passwd; awk '{s+=$10} END{print s}' f
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head      # top IPs
cut -d: -f1 /etc/passwd; sort -k2 -n; sort -h; uniq -c; tr -d '\r'; wc -l; tail -F; head -n
find . -name "*.log" -mtime +7 -print0 | xargs -0 rm -f; find . -type f -exec grep -l x {} +; jq '.a.b' f.json

# ---------- cgroups / namespaces / SELinux ----------
stat -fc %T /sys/fs/cgroup; systemd-cgls; systemd-cgtop
cat /sys/fs/cgroup/system.slice/X.service/{memory.max,memory.current,cpu.max,cpu.stat,memory.events}
systemd-run --scope -p MemoryMax=200M -p CPUQuota=50% cmd; unshare --pid --fork --mount-proc bash
getenforce; sestatus; ls -Z; ausearch -m AVC -ts recent; restorecon -Rv /path; semanage port -a -t http_port_t -p tcp 8081; setsebool -P b on
aa-status   # Ubuntu AppArmor
```

### Bash script skeleton
```bash
#!/usr/bin/env bash
set -Eeuo pipefail
trap 'echo "ERROR line $LINENO: $BASH_COMMAND" >&2' ERR
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
log() { echo "$(date '+%F %T') $*"; }
[[ $# -ge 1 ]] || { echo "usage: $0 <arg>" >&2; exit 2; }
for h in "$@"; do log "checking $h"; done
```

### Numbers to know
| Thing | Value |
|---|---|
| Exit codes | 0 ok · 1 error · 2 usage · 126 not executable · 127 not found · 128+N signal · 130 Ctrl+C · 137 KILL · 143 TERM |
| Signals | 1 HUP · 2 INT · 3 QUIT · 9 KILL · 11 SEGV · 13 PIPE · 15 TERM · 17 CHLD · 18 CONT · 19 STOP · 20 TSTP |
| Special bits | SUID 4000 · SGID 2000 · sticky 1000 |
| umask 022 / 027 / 077 | files 644/640/600 · dirs 755/750/700 |
| Nice range | -20 (high prio) … 19 (low) |
| fds | 0 stdin · 1 stdout · 2 stderr |
| Process states | R run · S sleep · D uninterruptible (I/O) · Z zombie · T stopped |
| Load average | avg R + D tasks, 1/5/15 min, compare to `nproc` |
| UIDs | 0 root · 1–999 system · 1000+ users |
| SSH perms | `~/.ssh` 700 · `authorized_keys` 600 · private key 600 |
| Targets | rescue (1) · multi-user (3) · graphical (5) |
| ext4 reserved blocks | 5% for root |
| systemd stop timeout | `TimeoutStopSec` 90 s default: TERM → wait → KILL |
| StartLimit default | 5 starts in 10 s → start-limit-hit |
| Ports | 22 ssh · 53 dns · 80/443 http(s) · 123/udp ntp · 9100 node_exporter · 9090 Prometheus · 9093 Alertmanager · 3000 Grafana |

---

## Symptom → first command
| Symptom | First command(s) |
|---|---|
| Server slow | `uptime; vmstat 1 5; top` → 60-second checklist |
| High load, CPU idle | `vmstat 1` (b, wa) · `ps -eo state,pid,wchan:30,cmd \| awk '$1=="D"'` · `iostat -xz 1` · `dmesg -T` |
| CPU 100% | `top` (P) · `pidstat 1` · `mpstat -P ALL 1` |
| No space left | `df -h; df -i` → `du -xh --max-depth=1` · `find -size +` |
| df ≠ du | `lsof +L1` |
| Process killed / exit 137 | `journalctl -k \| grep -i oom` · `systemctl status svc` |
| Service won't start | `systemctl status svc` · `journalctl -u svc -n 50` · `systemd-analyze verify` |
| Address already in use | `ss -ltnp 'sport = :PORT'` |
| Permission denied | `ls -l` · `namei -l path` · `findmnt -no OPTIONS mnt` · `lsattr` · `getfacl` · `ausearch -m AVC` |
| Too many open files | `cat /proc/PID/limits` · `ls /proc/PID/fd \| wc -l` · `lsof -p PID` |
| Zombies | `ps -eo pid,ppid,stat,cmd \| awk '$3 ~ /^Z/'` → handle the parent |
| Cron job didn't run | `journalctl -u cron` · `crontab -l` · `ls /etc/cron.d` |
| SSH fails | `ssh -vvv` (client) · `journalctl -u ssh` (server) · `ls -ld ~/.ssh` |
| DNS fails | `ping IP` · `getent hosts name` · `dig name` · `cat /etc/resolv.conf` |
| TLS "not yet valid" / apt "not valid yet" | `timedatectl` · `chronyc tracking` |
| Read-only file system | `findmnt -no OPTIONS /mnt` · `dmesg -T \| grep -iE 'error\|remount'` |
| Emergency mode after reboot | `journalctl -xb` · `cat /etc/fstab` · `blkid` |
| Port unreachable | `ss -ltn` (listening?) · `curl localhost` · `iptables -L -n -v` / `nft list ruleset` · security group |
| Network unreachable | `ip a; ip r; ip route get <ip>` |
| Log file huge | `ls -lh` · `lsof file` · `cat /etc/logrotate.d/x` · `logrotate -d` |
| apt lock | `lsof /var/lib/dpkg/lock-frontend` → wait, don't delete |
| Packet drops | `ip -s link` · `ethtool -S eth0` · `nstat -az \| grep -i drop` |
| Kill -9 doesn't work | `ps -o stat,wchan -p PID` (D or Z?) · `cat /proc/PID/stack` |

**Interview flow:** scope & what changed → observe → isolate (USE) → fix safely (least risky first) → verify → root cause & prevent (alert, automation, runbook).
