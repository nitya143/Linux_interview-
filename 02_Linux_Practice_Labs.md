# Linux Practice Labs (50 tasks)

Open: <https://killercoda.com/playgrounds/scenario/ubuntu> (free, login with GitHub/Google). You are **root** on a throw-away Ubuntu VM with systemd. A session lasts about 1 hour – when it expires, start a new one and run the setup block again.

**Rules for yourself:** try each task first *without* opening the solution. Use `man <cmd>`, `<cmd> --help` and `tldr` instead of Google – in a live interview you will only have the terminal. Say out loud what you are doing (practise for the interview).

Related: [01 Learning Guide](./01_Linux_Learning_Guide.md) · [03 Troubleshooting](./03_Linux_Troubleshooting_Scenarios.md) · [04 Q&A](./04_Linux_Interview_QA.md) · [05 Cheat Sheet](./05_Linux_Cheat_Sheet.md)

### Setup (run first in every new session)
```bash
cat /etc/os-release | head -3; uname -r; nproc; free -h; df -hT /
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq \
  sysstat stress-ng lsof strace psmisc dnsutils acl tree jq htop lvm2 iptables openssh-server cron logrotate bsdextrautils >/dev/null
export PS1='\u@\h:\w\$ '
alias ll='ls -lah'
mkdir -p /root/labs && cd /root/labs
```
Tips
- `Ctrl+R` = search history, `Ctrl+L` = clear, `Ctrl+C` = stop, `Ctrl+Z` then `bg` = put in background.
- Paste multi-line blocks as they are. `cat > file <<'EOF' ... EOF` blocks create files.
- If you break something badly, just restart the playground – that is the point of a lab.
- Package `sysstat` gives `iostat`, `mpstat`, `pidstat`, `sar`. `psmisc` gives `pstree`, `fuser`, `killall`.

---

## Level 1 – System, files, users, permissions

**Lab 1.** Collect basic system facts: OS release, kernel version, hostname, uptime + load, number of CPUs, total/available memory, disks and mount points, default target, IP addresses and default route.
<details><summary>Solution</summary>

```bash
cat /etc/os-release; hostnamectl
uname -r; uname -a
uptime; cat /proc/loadavg
nproc; lscpu | head -15
free -h; grep -E 'MemTotal|MemAvailable' /proc/meminfo
lsblk -f; df -hT
systemctl get-default
ip -br a; ip r
```
</details>

**Lab 2.** Create group `devops`. Create users `alice` (bash shell, home dir, member of `devops`) and `bob` (no group). Set alice's password. Check her entries in `/etc/passwd`, `/etc/shadow`, `/etc/group`.
<details><summary>Solution</summary>

```bash
groupadd devops
useradd -m -s /bin/bash -G devops alice
useradd -m -s /bin/bash bob
echo 'alice:Passw0rd!' | chpasswd
id alice; groups alice
getent passwd alice           # e.g. alice:x:1001:1001::/home/alice:/bin/bash
getent shadow alice           # hash starts with $y$ (yescrypt) on Ubuntu 22.04+
getent group devops
chage -l alice
```
`usermod -aG devops bob` would add bob later – never forget `-a` (append), otherwise you replace his supplementary groups.
</details>

**Lab 3.** Create a shared team directory `/srv/project` where all members of `devops` can create files, every new file automatically belongs to group `devops`, and others have no access. Prove it with alice.
<details><summary>Solution</summary>

```bash
mkdir -p /srv/project
chgrp devops /srv/project
chmod 2770 /srv/project        # 2 = SGID, 7 owner, 7 group, 0 others
ls -ld /srv/project            # drwxrws--- root devops
su - alice -c 'touch /srv/project/a.txt && ls -l /srv/project'   # group = devops (inherited)
su - bob -c 'ls /srv/project'  # Permission denied
```
</details>

**Lab 4.** Check your umask. Create a file and a directory and explain the permissions. Change umask to `027` and repeat.
<details><summary>Solution</summary>

```bash
umask                         # 0022 for root
touch f1; mkdir d1; ls -ld f1 d1      # 644 (666-022), 755 (777-022)
umask 027
touch f2; mkdir d2; ls -ld f2 d2      # 640, 750
umask 022
```
umask removes bits; files never get `x` by default because they start from 666.
</details>

**Lab 5.** Create `/shared` where everyone can create files but users cannot delete each other's files. Prove it with alice and bob.
<details><summary>Solution</summary>

```bash
mkdir /shared && chmod 1777 /shared && ls -ld /shared     # drwxrwxrwt
su - alice -c 'echo hi > /shared/alice.txt'
su - bob -c 'rm -f /shared/alice.txt'    # rm: cannot remove ... Operation not permitted
ls -ld /tmp                              # /tmp uses the same sticky bit
```
</details>

**Lab 6.** File `/root/labs/report.txt` is owned by root with mode 600. Give **only bob** read access without changing owner, group or mode bits. Then remove it.
<details><summary>Solution</summary>

```bash
echo "secret report" > /root/labs/report.txt; chmod 600 /root/labs/report.txt
chmod o+x /root /root/labs          # bob needs x on every directory in the path
setfacl -m u:bob:r /root/labs/report.txt
getfacl /root/labs/report.txt; ls -l /root/labs/report.txt   # note the "+"
su - bob -c 'cat /root/labs/report.txt'      # works
su - alice -c 'cat /root/labs/report.txt'    # Permission denied
setfacl -x u:bob /root/labs/report.txt; chmod o-x /root /root/labs
```
Notice: setting an ACL changes the group bits shown by `ls -l` – they now show the ACL **mask**.
</details>

**Lab 7.** Prove the difference between hard and soft links using inode numbers. Delete the original and check both links.
<details><summary>Solution</summary>

```bash
cd /root/labs; echo "hello" > orig.txt
ln orig.txt hard.txt; ln -s orig.txt soft.txt
ls -li orig.txt hard.txt soft.txt     # orig & hard: same inode, link count 2; soft: own inode, l type
rm orig.txt
cat hard.txt                          # hello  (data still there, link count now 1)
cat soft.txt                          # No such file or directory (dangling)
ls -l soft.txt                        # still points to "orig.txt"
ln /root/labs/hard.txt /run/hard.txt  # fails: Invalid cross-device link (/run is a different filesystem, tmpfs)
```
</details>

**Lab 8.** Make a file that even root cannot delete. Then make it deletable again. Also create an append-only file.
<details><summary>Solution</summary>

```bash
echo data > /root/labs/locked.txt
chattr +i /root/labs/locked.txt; lsattr /root/labs/locked.txt     # ----i---------
rm -f /root/labs/locked.txt          # Operation not permitted (even root)
chattr -i /root/labs/locked.txt && rm /root/labs/locked.txt
touch /root/labs/audit.log; chattr +a /root/labs/audit.log
echo line >> /root/labs/audit.log    # OK
echo line >  /root/labs/audit.log    # Operation not permitted (overwrite)
chattr -a /root/labs/audit.log
```
</details>

**Lab 9.** Use `find` to list: (a) files bigger than 20 MB on the root filesystem only, (b) files in `/etc` modified in the last 24 h, (c) all SUID binaries, (d) files owned by alice, (e) empty directories under /tmp.
<details><summary>Solution</summary>

```bash
find / -xdev -type f -size +20M -exec ls -lh {} + 2>/dev/null
find /etc -type f -mtime -1
find / -xdev -perm -4000 -type f 2>/dev/null       # /usr/bin/passwd, sudo, su, mount...
find / -xdev -user alice 2>/dev/null
find /tmp -type d -empty
```
`-mtime -1` = less than 1 day ago; `+7` = more than 7 days. `-perm -4000` = at least the SUID bit set.
</details>

**Lab 10.** Allow alice to run **only** `systemctl restart cron` as root without a password. Validate the sudoers file before using it.
<details><summary>Solution</summary>

```bash
echo 'alice ALL=(root) NOPASSWD: /usr/bin/systemctl restart cron' > /etc/sudoers.d/alice
chmod 440 /etc/sudoers.d/alice
visudo -cf /etc/sudoers.d/alice        # parsed OK
su - alice -c 'sudo -l'
su - alice -c 'sudo systemctl restart cron && echo restarted'
su - alice -c 'sudo systemctl stop cron'    # "Sorry, user alice is not allowed..."
```
Always use `visudo` (or `visudo -cf`) – a syntax error in sudoers breaks sudo for everybody.
</details>

---

## Level 2 – Processes, signals, systemd

**Lab 11.** Start `sleep 1000` in the background. Show its state (S). Stop it with a signal (T), continue it, then terminate it. Show the exit code of a process killed by SIGTERM.
<details><summary>Solution</summary>

```bash
sleep 1000 &  P=$!
ps -o pid,ppid,stat,cmd -p $P       # S
kill -STOP $P; ps -o pid,stat -p $P # T
kill -CONT $P; ps -o pid,stat -p $P # S
kill $P; wait $P; echo $?           # 143 = 128 + 15 (SIGTERM)
sleep 100 & kill -9 $!; wait $!; echo $?   # 137 = 128 + 9
```
</details>

**Lab 12.** Write a script that prints "cleaning up" when it receives SIGTERM or SIGINT and then exits. Prove that SIGKILL skips the cleanup.
<details><summary>Solution</summary>

```bash
cat > /root/labs/trap.sh <<'EOF'
#!/usr/bin/env bash
cleanup() { echo "cleaning up (pid $$)"; exit 0; }
trap cleanup TERM INT
echo "running as $$"
while true; do sleep 1; done
EOF
chmod +x /root/labs/trap.sh
/root/labs/trap.sh & sleep 1; kill -TERM $!     # prints "cleaning up"
/root/labs/trap.sh & sleep 1; kill -KILL $!     # nothing printed, "Killed"
```
Note: bash runs the trap only after the current foreground command (`sleep 1`) finishes – that is why we use short sleeps.
</details>

**Lab 13.** Run two CPU burners, one with nice 19. Compare their CPU share. Then renice the other one.
<details><summary>Solution</summary>

```bash
taskset -c 0 yes > /dev/null &  A=$!            # both pinned on CPU 0 so they compete
taskset -c 0 nice -n 19 yes > /dev/null &  B=$!
sleep 3; top -b -n2 -d1 -p $A,$B | tail -3      # A ~95%, B ~5%  (NI column shows 19; 2nd sample is the accurate one)
renice -n 10 -p $A
ps -o pid,ni,pri,%cpu,cmd -p $A,$B
kill $A $B
```
</details>

**Lab 14.** Show the process tree. Find the parent of your shell and the PID 1 process. Show the threads of a multi-threaded process.
<details><summary>Solution</summary>

```bash
pstree -p | head -30
echo $$; ps -o ppid= -p $$
ps -p 1 -o pid,cmd                         # /sbin/init → systemd
readlink /proc/1/exe
PID=$(pidof systemd-journald)
ps -o pid,nlwp,cmd -p $PID; ls /proc/$PID/task
ps -eLf | awk 'NR==1 || $6 > 1' | head      # processes with NLWP > 1
```
</details>

**Lab 15.** Create a systemd service `webdemo` that runs `python3 -m http.server 8000` in `/srv/www` as user `bob`, restarts on failure, and starts at boot. Verify with curl.
<details><summary>Solution</summary>

```bash
mkdir -p /srv/www && echo "hello from webdemo" > /srv/www/index.html
cat > /etc/systemd/system/webdemo.service <<'EOF'
[Unit]
Description=Demo web server
After=network-online.target
Wants=network-online.target

[Service]
User=bob
WorkingDirectory=/srv/www
ExecStart=/usr/bin/python3 -m http.server 8000
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
systemd-analyze verify /etc/systemd/system/webdemo.service
systemctl daemon-reload
systemctl enable --now webdemo
systemctl status webdemo --no-pager
curl -s localhost:8000
```
</details>

**Lab 16.** Kill the `webdemo` main process with SIGKILL and watch systemd restart it. Then `systemctl stop` it and explain why it does not restart.
<details><summary>Solution</summary>

```bash
systemctl show -p MainPID webdemo
kill -9 $(systemctl show -p MainPID --value webdemo)
sleep 4; systemctl status webdemo --no-pager | head -5   # new PID, active (running)
journalctl -u webdemo -n 10 --no-pager                    # "Main process exited, code=killed, status=9/KILL" ... "Scheduled restart job"
systemctl stop webdemo; systemctl is-active webdemo       # inactive – a clean stop is not a "failure"
systemctl start webdemo
```
</details>

**Lab 17.** Without editing the original unit, add `Environment=MODE=lab` and `LimitNOFILE=4096` to `webdemo`. Prove the running process has the new limit.
<details><summary>Solution</summary>

```bash
mkdir -p /etc/systemd/system/webdemo.service.d
cat > /etc/systemd/system/webdemo.service.d/override.conf <<'EOF'
[Service]
Environment=MODE=lab
LimitNOFILE=4096
EOF
# (interactive alternative: systemctl edit webdemo)
systemctl daemon-reload && systemctl restart webdemo
systemctl cat webdemo
PID=$(systemctl show -p MainPID --value webdemo)
grep "open files" /proc/$PID/limits          # 4096 4096
tr '\0' '\n' < /proc/$PID/environ | grep MODE
```
</details>

**Lab 18.** Create a systemd timer that writes the date to `/var/log/tick.log` every minute. List timers and check its logs.
<details><summary>Solution</summary>

```bash
cat > /etc/systemd/system/tick.service <<'EOF'
[Unit]
Description=Write a tick
[Service]
Type=oneshot
ExecStart=/bin/bash -c 'date >> /var/log/tick.log'
EOF
cat > /etc/systemd/system/tick.timer <<'EOF'
[Unit]
Description=Tick every minute
[Timer]
OnCalendar=*-*-* *:*:00
AccuracySec=1s
[Install]
WantedBy=timers.target
EOF
systemctl daemon-reload && systemctl enable --now tick.timer
systemctl list-timers tick.timer
systemd-analyze calendar '*-*-* *:*:00'
sleep 65; cat /var/log/tick.log; journalctl -u tick.service -n 5 --no-pager
```
</details>

**Lab 19.** Using `journalctl`: show only errors from this boot, the last 20 lines of `webdemo`, kernel messages, logs from the last 10 minutes, and journal disk usage.
<details><summary>Solution</summary>

```bash
journalctl -b -p err --no-pager | tail
journalctl -u webdemo -n 20 --no-pager
journalctl -k --no-pager | tail
journalctl --since "10 min ago" --no-pager | tail
journalctl --disk-usage
journalctl -u webdemo -o json-pretty -n 1 --no-pager
```
</details>

**Lab 20.** Find which process listens on port 8000 using three different tools. Also show all established TCP connections.
<details><summary>Solution</summary>

```bash
ss -ltnp 'sport = :8000'       # or: ss -tulpn | grep :8000
lsof -i :8000 -sTCP:LISTEN
fuser -v 8000/tcp
ss -tanp state established
```
`ss` options: `-t` TCP, `-u` UDP, `-l` listening, `-n` numeric, `-p` process, `-a` all.
</details>

---

## Level 3 – Storage, filesystems, LVM, memory

> We use **loop devices** (a file pretending to be a disk) so nothing real is damaged.

**Lab 21.** Create a 200 MB "disk" file, format it ext4, mount it on `/mnt/data`, and make the mount persistent in `/etc/fstab` **safely**. Test fstab without rebooting.
<details><summary>Solution</summary>

```bash
truncate -s 200M /root/disk1.img
mkfs.ext4 -q /root/disk1.img
mkdir -p /mnt/data
cp /etc/fstab /etc/fstab.bak
echo '/root/disk1.img /mnt/data ext4 loop,nofail 0 2' >> /etc/fstab
findmnt --verify              # syntax check (it may warn about the loop file not being a block device – OK)
systemctl daemon-reload
mount -a                      # mount everything in fstab – errors appear NOW, not at next boot
df -hT /mnt/data; findmnt /mnt/data; losetup -a
```
On a real server you use `UUID=` from `blkid`.
</details>

**Lab 22.** Build LVM: two 500 MB loop disks → PVs → VG `vg_lab` → LV `lv_app` of 400 MB with XFS mounted on `/mnt/app`. Then grow the LV and filesystem by 200 MB online.
<details><summary>Solution</summary>

```bash
apt-get install -y -qq xfsprogs lvm2 >/dev/null
truncate -s 500M /root/pv1.img /root/pv2.img
L1=$(losetup -f --show /root/pv1.img); L2=$(losetup -f --show /root/pv2.img); echo $L1 $L2
pvcreate $L1 $L2
vgcreate vg_lab $L1 $L2
lvcreate -n lv_app -L 400M vg_lab       # (new mkfs.xfs refuses filesystems smaller than 300 MB)
mkfs.xfs -q /dev/vg_lab/lv_app
mkdir -p /mnt/app && mount /dev/vg_lab/lv_app /mnt/app
pvs; vgs; lvs; df -h /mnt/app
lvextend -r -L +200M /dev/vg_lab/lv_app     # -r runs xfs_growfs for you (LV now spans both PVs)
df -h /mnt/app
```
Cleanup: `umount /mnt/app; lvremove -y vg_lab; vgremove vg_lab; pvremove $L1 $L2; losetup -d $L1 $L2`.
</details>

**Lab 23.** Create a tiny ext4 filesystem with only 128 inodes. Fill the inodes (not the space) and show the difference between `df -h` and `df -i`.
<details><summary>Solution</summary>

```bash
truncate -s 50M /root/tiny.img
mkfs.ext4 -q -N 128 /root/tiny.img
mkdir -p /mnt/tiny && mount -o loop /root/tiny.img /mnt/tiny
for i in $(seq 1 200); do touch /mnt/tiny/f$i 2>/dev/null || { echo "failed at file $i"; break; }; done
touch /mnt/tiny/one-more        # No space left on device
df -h /mnt/tiny                 # plenty of space free
df -i /mnt/tiny                 # IUse% 100%
umount /mnt/tiny
```
</details>

**Lab 24.** Find the 5 biggest directories under `/usr` and `/var`, and the 5 biggest files on the root filesystem.
<details><summary>Solution</summary>

```bash
du -xh --max-depth=1 /usr /var 2>/dev/null | sort -h | tail -7
find / -xdev -type f -printf '%s %p\n' 2>/dev/null | sort -rn | head -5 | awk '{printf "%.1f MB %s\n", $1/1024/1024, $2}'
```
`-x` / `-xdev` keep you on one filesystem (skip /proc, other mounts).
</details>

**Lab 25.** Add a 256 MB swap file, verify it, set `vm.swappiness=10` at runtime, then remove the swap.
<details><summary>Solution</summary>

```bash
swapon --show; free -h
fallocate -l 256M /swapfile2 && chmod 600 /swapfile2
mkswap /swapfile2 && swapon /swapfile2
swapon --show; free -h
sysctl vm.swappiness; sysctl -w vm.swappiness=10
swapoff /swapfile2 && rm /swapfile2
```
Persistent: `/swapfile2 none swap sw 0 0` in fstab and the sysctl in `/etc/sysctl.d/`.
</details>

**Lab 26.** Read memory facts: total, available, cached, dirty, swap used. Watch the page cache grow when you read a big file.
<details><summary>Solution</summary>

```bash
free -m
grep -E 'MemTotal|MemFree|MemAvailable|^Cached|Dirty|SwapTotal|SwapFree' /proc/meminfo
dd if=/dev/zero of=/root/big.bin bs=1M count=300 status=none
sync; echo 3 > /proc/sys/vm/drop_caches; free -m      # lab only: drop clean cache
cat /root/big.bin > /dev/null; free -m                # buff/cache grew ~300 MB, "available" barely changed
rm /root/big.bin
```
</details>

---

## Level 4 – Text processing, logs, cron

### Generate a sample web access log (used by labs 27–29 and 46)
```bash
cat > /root/labs/gen_log.sh <<'EOF'
#!/usr/bin/env bash
ips=(10.0.0.1 10.0.0.1 10.0.0.1 10.0.0.2 10.0.0.3 192.168.1.10 192.168.1.10 172.16.0.5 203.0.113.7 198.51.100.9)
urls=(/ /index.html /api/v1/users /api/v1/orders /login /static/app.js /health /admin)
codes=(200 200 200 200 200 200 301 304 404 404 500 502 503)
for i in $(seq 1 5000); do
  ip=${ips[RANDOM % ${#ips[@]}]}
  url=${urls[RANDOM % ${#urls[@]}]}
  code=${codes[RANDOM % ${#codes[@]}]}
  printf '%s - - [15/Nov/2026:10:%02d:%02d +0000] "GET %s HTTP/1.1" %s %d "-" "curl/8.5.0"\n' \
    "$ip" $((RANDOM % 60)) $((RANDOM % 60)) "$url" "$code" $((RANDOM % 5000 + 100))
done
EOF
chmod +x /root/labs/gen_log.sh && /root/labs/gen_log.sh > /root/labs/access.log
head -3 /root/labs/access.log; wc -l /root/labs/access.log
```
Fields (split by spaces): `$1` IP, `$4` `[date`, `$6` `"GET`, `$7` URL, `$9` status, `$10` bytes.

**Lab 27.** From `access.log`: top 5 client IPs, number of requests per status code, and total bytes in MB.
<details><summary>Solution</summary>

```bash
cd /root/labs
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
awk '{print $9}' access.log | sort | uniq -c | sort -rn
awk '{c[$9]++} END {for (s in c) print s, c[s]}' access.log | sort      # same, pure awk
awk '{b += $10} END {printf "%.2f MB\n", b/1024/1024}' access.log
```
</details>

**Lab 28.** Calculate the percentage of 5xx responses, and list the top 3 URLs that return 404. Show requests per minute (top 5 busiest minutes).
<details><summary>Solution</summary>

```bash
awk '$9 ~ /^5/ {e++} END {printf "5xx: %d of %d = %.2f%%\n", e, NR, e*100/NR}' access.log
awk '$9 == 404 {print $7}' access.log | sort | uniq -c | sort -rn | head -3
awk '{print substr($4, 2, 17)}' access.log | sort | uniq -c | sort -rn | head -5   # 15/Nov/2026:10:MM
```
</details>

**Lab 29.** Using `sed`: print lines 10–15 of the log, replace `curl/8.5.0` with `agent-x` into a new file, delete all `/health` lines in place (with backup), and show the IPs that hit `/admin` with `grep -oE`.
<details><summary>Solution</summary>

```bash
sed -n '10,15p' access.log
sed 's#curl/8.5.0#agent-x#g' access.log > access_x.log && head -2 access_x.log
sed -i.bak '/GET \/health /d' access.log; wc -l access.log access.log.bak
grep '/admin ' access.log | grep -oE '^([0-9]{1,3}\.){3}[0-9]{1,3}' | sort -u
```
</details>

**Lab 30.** From `/etc/passwd`, print username and shell of all users with UID ≥ 1000 (excluding `nobody`), as a table. Count how many accounts use `/usr/sbin/nologin`.
<details><summary>Solution</summary>

```bash
awk -F: '$3 >= 1000 && $1 != "nobody" {print $1, $3, $7}' /etc/passwd | column -t
grep -c '/usr/sbin/nologin$' /etc/passwd
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn
```
</details>

**Lab 31.** A service writes to `/var/log/myapp/app.log`. Write a logrotate config: daily, keep 5, compress, rotate early if > 1 MB, create new file 0640. Dry-run it, then force a rotation.
<details><summary>Solution</summary>

```bash
mkdir -p /var/log/myapp; head -c 2M /dev/urandom | base64 > /var/log/myapp/app.log
cat > /etc/logrotate.d/myapp <<'EOF'
/var/log/myapp/*.log {
    daily
    rotate 5
    maxsize 1M
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
EOF
logrotate -d /etc/logrotate.d/myapp        # debug = dry run, shows decisions
logrotate -f /etc/logrotate.d/myapp        # force
ls -l /var/log/myapp/                      # app.log (new, empty) + app.log.1
echo "new line" >> /var/log/myapp/app.log   # notifempty: an empty log would not be rotated
logrotate -f /etc/logrotate.d/myapp; ls -l /var/log/myapp/   # now app.log.2.gz appears (delaycompress)
systemctl list-timers logrotate.timer
```
</details>

**Lab 32.** Create a cron job (for root) that every minute appends `date +%F_%T` to `/var/log/cronlab.log`. Verify it ran and find its log entry.
<details><summary>Solution</summary>

```bash
systemctl enable --now cron
( crontab -l 2>/dev/null; echo '* * * * * /usr/bin/date +\%F_\%T >> /var/log/cronlab.log 2>&1' ) | crontab -
crontab -l
sleep 70; cat /var/log/cronlab.log
journalctl -u cron -n 5 --no-pager      # (root) CMD (/usr/bin/date ...)
```
`%` must be escaped as `\%` inside crontab, otherwise everything after it becomes stdin of the command.
Remove: `crontab -l | grep -v cronlab | crontab -`.
</details>

---

## Level 5 – SSH, DNS, network, firewall

**Lab 33.** Set up key-based SSH for alice to `localhost`. Then create an SSH client config alias `me` so `ssh me hostname` works.
<details><summary>Solution</summary>

```bash
systemctl enable --now ssh
su - alice -c 'ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519 -q'
su - alice -c 'cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys'
su - alice -c 'ssh -o StrictHostKeyChecking=accept-new alice@localhost hostname'
su - alice -c 'cat > ~/.ssh/config <<EOF
Host me
    HostName localhost
    User alice
    IdentityFile ~/.ssh/id_ed25519
EOF
chmod 600 ~/.ssh/config; ssh me hostname'
ls -la /home/alice/.ssh
```
</details>

**Lab 34.** Use an SSH **local port forward** so that `localhost:9000` reaches the web server on `localhost:8000` (from Lab 15) through SSH. Then close the tunnel.
<details><summary>Solution</summary>

```bash
systemctl start webdemo
su - alice -c 'ssh -fN -L 9000:localhost:8000 me'
ss -ltnp 'sport = :9000'           # ssh is listening on 9000
curl -s localhost:9000
pkill -u alice -f 'ssh -fN -L 9000'
```
Real-life: `ssh -L 3000:grafana.internal:3000 bastion` to open an internal Grafana from your laptop.
</details>

**Lab 35.** Check DNS: what resolver is used, resolve `akamai.com` with `dig`, `getent` and `resolvectl`, query a specific server (`1.1.1.1`), show the TTL and trace delegation.
<details><summary>Solution</summary>

```bash
ls -l /etc/resolv.conf; cat /etc/resolv.conf     # often symlink → systemd-resolved stub 127.0.0.53
resolvectl status | head -20
dig akamai.com +short
dig akamai.com                 # ANSWER section shows TTL
dig @1.1.1.1 www.akamai.com +noall +answer      # CNAME chain into Akamai's edge network
getent hosts akamai.com        # uses /etc/nsswitch.conf (files, then dns) like apps do
dig +trace akamai.com | tail -15
grep hosts /etc/nsswitch.conf
```
`dig` asks DNS directly; `getent` follows NSS like a real application (includes `/etc/hosts`).
</details>

**Lab 36.** Start a web server on port 8081. Block it with iptables, show that it hangs, look at the rule counters, then remove the rule.
<details><summary>Solution</summary>

```bash
python3 -m http.server 8081 --directory /tmp >/dev/null 2>&1 &  WEB=$!
sleep 1
curl -s -o /dev/null -w '%{http_code}\n' localhost:8081      # 200
iptables -I INPUT -p tcp --dport 8081 -j DROP
curl -s -m 3 localhost:8081; echo "exit=$?"                   # exit=28 (timeout)
iptables -L INPUT -n -v --line-numbers                        # packet counter increases
iptables -D INPUT -p tcp --dport 8081 -j DROP
curl -s -o /dev/null -w '%{http_code}\n' localhost:8081      # 200
kill $WEB
```
`DROP` → client hangs until timeout. `REJECT` → immediate "Connection refused". On Ubuntu 24.04 `iptables` is the nftables backend: `nft list ruleset` shows the same rules.
</details>

**Lab 37.** Create a network namespace `red` connected to the host with a veth pair (10.200.0.1 ↔ 10.200.0.2). Ping across. This is how containers and OpenStack Neutron (qrouter/qdhcp) get their own network stack.
<details><summary>Solution</summary>

```bash
ip netns add red
ip link add veth-host type veth peer name veth-red
ip link set veth-red netns red
ip addr add 10.200.0.1/24 dev veth-host && ip link set veth-host up
ip netns exec red ip addr add 10.200.0.2/24 dev veth-red
ip netns exec red ip link set veth-red up
ip netns exec red ip link set lo up
ping -c2 10.200.0.2
ip netns exec red ip -br a; ip netns exec red ip r
ip netns del red            # deleting the netns also deletes the veth pair
```
</details>

---

## Level 6 – Performance, kernel, cgroups

**Lab 38.** Generate load with `stress-ng` (CPU + I/O + memory) and run Brendan Gregg's 60-second checklist. Write one sentence per tool about what you see.
<details><summary>Solution</summary>

```bash
stress-ng --cpu 2 --hdd 1 --vm 1 --vm-bytes 256M --timeout 120s >/dev/null 2>&1 &
uptime                       # load rising (1-min > 15-min)
dmesg -T | tail              # any OOM / errors?
vmstat 1 5                   # r high (CPU queue), us/sy, wa + bo from --hdd
mpstat -P ALL 1 3            # all CPUs busy?
pidstat 1 3                  # stress-ng workers on top
iostat -xz 1 3               # disk w/s, w_await, %util
free -m                      # used grows by ~256M
sar -n DEV 1 3               # network quiet
sar -n TCP,ETCP 1 3          # no retransmits
top -b -n1 | head -15
```
</details>

**Lab 39.** Use `strace` to find which config files `curl` opens and which syscalls take most time for `ls -R /etc`.
<details><summary>Solution</summary>

```bash
strace -f -e trace=openat curl -s -o /dev/null https://example.com 2>&1 | grep -v ENOENT | head -20
strace -c ls -R /etc > /dev/null        # summary table at the end (on stderr)
strace -f -tt -T -p $(systemctl show -p MainPID --value webdemo) &   # attach to a running process
sleep 1; curl -s localhost:8000 >/dev/null; sleep 1; kill %%
```
`-f` follow children/threads, `-tt` timestamps, `-T` time spent in each syscall, `-e trace=` filter, `-c` summary.
</details>

**Lab 40.** Run a command in a cgroup limited to 100 MB RAM and 20% of one CPU with `systemd-run`. Look at the cgroup v2 files.
<details><summary>Solution</summary>

```bash
stat -fc %T /sys/fs/cgroup                         # cgroup2fs
systemd-run --unit=limited -p MemoryMax=100M -p CPUQuota=20% stress-ng --cpu 1 --timeout 60s
sleep 3; systemctl status limited --no-pager | head -8
CG=/sys/fs/cgroup/system.slice/limited.service
cat $CG/memory.max $CG/cpu.max                     # 104857600 / "20000 100000"
cat $CG/cpu.stat | grep throttled                  # nr_throttled increasing
top -b -n2 -d1 | grep stress-ng                   # ~20% CPU (2nd sample)
systemd-cgtop -n 1 | head
```
</details>

**Lab 41.** Create a new PID + UTS + mount namespace with `unshare`. Inside, change the hostname and run `ps` – what do you see? Find the namespace from outside.
<details><summary>Solution</summary>

```bash
unshare --pid --fork --mount-proc --uts bash -c 'hostname container1; hostname; ps aux; sleep 60' &
sleep 1
lsns -t pid; lsns -t uts
hostname                                   # host name unchanged
PID=$(pgrep -n -x sleep); nsenter -t $PID -u hostname    # container1 (newest 'sleep' = the one inside)
```
Inside, `ps aux` shows only `bash` (PID 1) and `ps` itself – the same mechanism Docker uses.
</details>

**Lab 42.** Show the current open-files limits (soft/hard), raise the soft limit in your shell, check the system-wide file handle usage, and make a persistent sysctl change in `/etc/sysctl.d/`.
<details><summary>Solution</summary>

```bash
ulimit -Sn; ulimit -Hn
ulimit -n 4096; ulimit -n
cat /proc/sys/fs/file-nr          # allocated, unused(0), max
cat /proc/$$/limits | grep -i "open files"
echo 'net.core.somaxconn = 4096' > /etc/sysctl.d/90-lab.conf
sysctl --system | grep somaxconn
sysctl net.core.somaxconn
```
Login users: `/etc/security/limits.d/*.conf`; systemd services: `LimitNOFILE=` (Lab 17).
</details>

---

## Level 7 – Bash scripting (very common in SRE interviews)

**Lab 43.** **Disk usage alert script.** `disk_alert.sh [threshold]` (default 80): check every real filesystem for block **and** inode usage, print `ALERT` lines, and exit 1 if any alert (so cron/Sensu/Nagios can use the exit code).
<details><summary>Solution</summary>

```bash
cat > /usr/local/bin/disk_alert.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
THRESHOLD="${1:-80}"
[[ "$THRESHOLD" =~ ^[0-9]+$ ]] || { echo "usage: $0 [threshold-percent]" >&2; exit 2; }
rc=0
while read -r src pcent ipcent target; do
  use=${pcent%\%}; iuse=${ipcent%\%}
  [[ "$iuse" == "-" ]] && iuse=0          # some filesystems have no inode info
  if (( use >= THRESHOLD )); then
    echo "ALERT: $target ($src) space ${use}% >= ${THRESHOLD}%"; rc=1
  fi
  if (( iuse >= THRESHOLD )); then
    echo "ALERT: $target ($src) inodes ${iuse}% >= ${THRESHOLD}%"; rc=1
  fi
done < <(df -x tmpfs -x devtmpfs -x squashfs -x overlay --output=source,pcent,ipcent,target | tail -n +2)
(( rc == 0 )) && echo "OK: all filesystems below ${THRESHOLD}%"
exit "$rc"
EOF
chmod +x /usr/local/bin/disk_alert.sh
disk_alert.sh; echo "exit=$?"
disk_alert.sh 1; echo "exit=$?"         # force alerts
disk_alert.sh abc; echo "exit=$?"       # 2 = usage error
```
Sensu/Nagios convention: 0 OK, 1 WARNING, 2 CRITICAL, 3 UNKNOWN – you could extend with a warning and critical threshold.
</details>

**Lab 44.** **Service health-check script.** Check a list of services (args, default `cron ssh webdemo`). If one is down, restart it once, check again, log everything with timestamps to `/var/log/healthcheck.log`, exit non-zero if any is still down. Test by stopping a service.
<details><summary>Solution</summary>

```bash
cat > /usr/local/bin/healthcheck.sh <<'EOF'
#!/usr/bin/env bash
set -uo pipefail
LOG=/var/log/healthcheck.log
log() { echo "$(date '+%F %T') $*" | tee -a "$LOG"; }

services=("$@")
(( ${#services[@]} )) || services=(cron ssh webdemo)
failed=0
for svc in "${services[@]}"; do
  if systemctl is-active --quiet "$svc"; then
    log "OK    $svc"
    continue
  fi
  log "DOWN  $svc -> restarting"
  systemctl restart "$svc" 2>>"$LOG"
  sleep 2
  if systemctl is-active --quiet "$svc"; then
    log "FIXED $svc"
  else
    log "FAIL  $svc still down: $(systemctl show -p Result --value "$svc")"
    failed=$((failed + 1))
  fi
done
# extra: HTTP check for the web service
if curl -sf -m 3 -o /dev/null http://localhost:8000/; then log "OK    http://localhost:8000"; else log "FAIL  http://localhost:8000"; failed=$((failed + 1)); fi
exit $(( failed > 0 ? 1 : 0 ))
EOF
chmod +x /usr/local/bin/healthcheck.sh
systemctl stop webdemo
healthcheck.sh; echo "exit=$?"
healthcheck.sh nosuchservice; echo "exit=$?"
```
Note: we avoid `((failed++))` with `set -e` because `((0))` returns exit code 1. In production you would run this from a systemd timer and alert on the exit code – or better, let systemd `Restart=` and Prometheus/Sensu do it.
</details>

**Lab 45.** **Retry with exponential backoff.** Write a function `retry <max_attempts> <command...>` that waits 1, 2, 4, 8… seconds (+ small random jitter) between attempts. Test it against a web server that starts only after 6 seconds.
<details><summary>Solution</summary>

```bash
cat > /root/labs/retry.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
retry() {
  local max=$1; shift
  local attempt=1 delay=1
  until "$@"; do
    if (( attempt >= max )); then
      echo "ERROR: '$*' failed after $attempt attempts" >&2
      return 1
    fi
    local jitter=$(( RANDOM % 1000 ))
    echo "attempt $attempt failed, retry in ${delay}.$(printf '%03d' $jitter)s" >&2
    sleep "${delay}.$(printf '%03d' $jitter)"
    attempt=$(( attempt + 1 ))
    delay=$(( delay * 2 ))
  done
  echo "success after $attempt attempt(s)"
}
( sleep 6; exec python3 -m http.server 8090 --directory /tmp >/dev/null 2>&1 ) &
SERVER=$!
retry 6 curl -sf -o /dev/null http://localhost:8090/
retry 2 false || echo "gave up as expected"
kill "$SERVER" 2>/dev/null || true
EOF
bash /root/labs/retry.sh
```
`until "$@"` runs the command with its arguments safely; the failure inside `until` does not trigger `set -e`. Jitter prevents 1,000 servers from retrying at exactly the same moment (thundering herd).
</details>

**Lab 46.** **Log parsing report script.** `logreport.sh <file> [N]`: print total requests, top N IPs, status code counts, 5xx percent, and top N URLs by bytes. Validate arguments.
<details><summary>Solution</summary>

```bash
cat > /usr/local/bin/logreport.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
usage() { echo "usage: $0 <access.log> [topN]" >&2; exit 2; }
[[ $# -ge 1 ]] || usage
file=$1; n=${2:-5}
[[ -r "$file" ]] || { echo "cannot read $file" >&2; exit 1; }

echo "== Report for $file =="
echo "Total requests: $(wc -l < "$file")"
echo; echo "-- Top $n IPs --"
awk '{print $1}' "$file" | sort | uniq -c | sort -rn | head -n "$n"
echo; echo "-- Status codes --"
awk '{print $9}' "$file" | sort | uniq -c | sort -rn
echo; awk '$9 ~ /^5/ {e++} END {printf "5xx rate: %.2f%%\n", (NR ? e*100/NR : 0)}' "$file"
echo; echo "-- Top $n URLs by bytes --"
awk '{b[$7] += $10} END {for (u in b) printf "%10d %s\n", b[u], u}' "$file" | sort -rn | head -n "$n"
EOF
chmod +x /usr/local/bin/logreport.sh
logreport.sh /root/labs/access.log 3
logreport.sh; echo "exit=$?"
```
</details>

**Lab 47.** **Parallel port checker.** Given `hosts.txt` with lines `host port`, check all of them in parallel (max 4 at a time) with a 2-second timeout and print `OPEN`/`CLOSED`.
<details><summary>Solution</summary>

```bash
cat > /root/labs/hosts.txt <<'EOF'
localhost 22
localhost 8000
localhost 9999
akamai.com 443
10.255.255.1 80
EOF
check() { if timeout 2 bash -c "</dev/tcp/$1/$2" 2>/dev/null; then echo "OPEN   $1:$2"; else echo "CLOSED $1:$2"; fi; }
export -f check
xargs -P4 -L1 bash -c 'check "$0" "$1"' < /root/labs/hosts.txt
```
`/dev/tcp/host/port` is a bash feature (no `nc` needed). `xargs -P4` = 4 parallel jobs, `-L1` = one line per command. Alternative: `nc -zvw2 host port`.
</details>

**Lab 48.** **Safe script template.** Write a script that: uses a lock so only one copy runs (`flock`), creates a temp dir that is always cleaned up (`trap ... EXIT`), and prints the line number on error.
<details><summary>Solution</summary>

```bash
cat > /root/labs/safe.sh <<'EOF'
#!/usr/bin/env bash
set -Eeuo pipefail
exec 9>/run/lock/safe.lock
flock -n 9 || { echo "another instance is running" >&2; exit 1; }

WORK=$(mktemp -d)
trap 'rm -rf "$WORK"; echo "cleaned $WORK"' EXIT
trap 'echo "ERROR at line $LINENO: $BASH_COMMAND" >&2' ERR

echo "working in $WORK"
cp /etc/hostname "$WORK/"
sleep "${1:-5}"
ls /does/not/exist          # will fail -> ERR trap, then EXIT trap
echo "never printed"
EOF
chmod +x /root/labs/safe.sh
/root/labs/safe.sh 5 & sleep 1; /root/labs/safe.sh 1; wait
```
`-E` makes the ERR trap work inside functions too. The lock is released automatically when the process exits (fd 9 is closed).
</details>

**Lab 49.** **Bulk user creation from CSV** (`username,group,shell`). Skip users that already exist, create missing groups, and print a summary.
<details><summary>Solution</summary>

```bash
cat > /root/labs/users.csv <<'EOF'
username,group,shell
carol,ops,/bin/bash
dave,ops,/bin/bash
alice,devops,/bin/bash
svc_backup,backup,/usr/sbin/nologin
EOF
cat > /root/labs/mkusers.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
created=0; skipped=0
while IFS=, read -r user group shell; do
  [[ "$user" == "username" || -z "$user" ]] && continue      # header / empty line
  getent group "$group" >/dev/null || groupadd "$group"
  if id "$user" &>/dev/null; then
    echo "skip   $user (exists)"; skipped=$((skipped + 1)); continue
  fi
  useradd -m -s "$shell" -g "$group" "$user"
  echo "create $user ($group, $shell)"; created=$((created + 1))
done < "${1:?usage: $0 file.csv}"
echo "created=$created skipped=$skipped"
EOF
bash /root/labs/mkusers.sh /root/labs/users.csv
```
In real life you would do this with Ansible (`ansible.builtin.user` with a loop) – mention that.
</details>

**Lab 50.** **Prometheus textfile metric.** Write a script that computes memory-used % from `/proc/meminfo` and the number of zombie processes, and writes them in Prometheus exposition format atomically to `/var/lib/node_exporter/textfile/custom.prom` (node_exporter textfile collector).
<details><summary>Solution</summary>

```bash
cat > /usr/local/bin/custom_metrics.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
DIR=/var/lib/node_exporter/textfile
mkdir -p "$DIR"
read -r total avail < <(awk '/^MemTotal:/ {t=$2} /^MemAvailable:/ {a=$2} END {print t, a}' /proc/meminfo)
used_pct=$(awk -v t="$total" -v a="$avail" 'BEGIN {printf "%.2f", (t-a)*100/t}')
zombies=$(ps -eo stat= | grep -c '^Z' || true)
tmp=$(mktemp "$DIR/.custom.prom.XXXX")
cat > "$tmp" <<METRICS
# HELP custom_memory_used_percent Memory used percent (MemTotal - MemAvailable).
# TYPE custom_memory_used_percent gauge
custom_memory_used_percent $used_pct
# HELP custom_zombie_processes Number of zombie processes.
# TYPE custom_zombie_processes gauge
custom_zombie_processes $zombies
METRICS
chmod 644 "$tmp"
mv "$tmp" "$DIR/custom.prom"      # mv on the same filesystem is atomic → no half-written file is scraped
EOF
chmod +x /usr/local/bin/custom_metrics.sh
custom_metrics.sh && cat /var/lib/node_exporter/textfile/custom.prom
```
`grep -c` returns exit 1 when the count is 0 – `|| true` keeps `set -e` happy. Run it from a systemd timer (Lab 18) every minute.
</details>

---

## Cleanup (optional)
```bash
systemctl disable --now webdemo tick.timer 2>/dev/null
rm -f /etc/systemd/system/{webdemo.service,tick.service,tick.timer} && rm -rf /etc/systemd/system/webdemo.service.d
systemctl daemon-reload
cp /etc/fstab.bak /etc/fstab 2>/dev/null; umount /mnt/data 2>/dev/null
```

Next: break things on purpose in the [troubleshooting scenarios](./03_Linux_Troubleshooting_Scenarios.md).
