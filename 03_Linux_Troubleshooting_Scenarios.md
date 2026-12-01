# Linux Troubleshooting Scenarios (Break → Diagnose → Fix)

Each scenario has: **Break it** (commands that really create the problem on the Killercoda Ubuntu VM – <https://killercoda.com/playgrounds/scenario/ubuntu>, as root), **Symptoms**, a collapsible **Diagnose & fix**, and **Say:** – a sentence you can use in the interview.

Try to diagnose *before* you open the answer. Run the setup block from [02 Labs](./02_Linux_Practice_Labs.md#setup-run-first-in-every-new-session) first (it installs `sysstat`, `stress-ng`, `lsof`, `strace`, `psmisc`, `dnsutils`…).

> Safety: all "Break it" commands are designed for a throw-away VM. Disk scenarios use **loop files**, never the real root disk. Don't run them on a real server.

Related: [01 Learning Guide](./01_Linux_Learning_Guide.md) · [04 Q&A](./04_Linux_Interview_QA.md) · [05 Cheat Sheet](./05_Linux_Cheat_Sheet.md)

---

## The universal troubleshooting framework (memorise this)

```
1. SCOPE      What exactly is broken? Since when? One server or many? What changed?
              (deploy, config push via Ansible, kernel update, traffic spike, cert expiry)
2. OBSERVE    Quick health snapshot: uptime, dmesg -T | tail, df -h / df -i, free -m,
              systemctl --failed, journalctl -p err -b, ss -tulpn
3. ISOLATE    Use the USE method (Utilization / Saturation / Errors) per resource:
              CPU → memory → disk → network → the service itself → its dependencies
4. HYPOTHESIS Form one idea, test it with ONE command, keep notes (timestamps!)
5. FIX        Least risky action first (reload > restart > reboot), one change at a time,
              have a rollback. Drain traffic first if possible (remove from LB / DNS).
6. VERIFY     Symptom gone? Metrics/alerts back to normal? Check from the user side too.
7. PREVENT    Root cause, postmortem (blameless), monitoring/alert, automation, runbook.
```

### Symptom → first command
| Symptom | First command(s) | What you look for |
|---|---|---|
| "Server is slow" | `uptime; vmstat 1 5; top` | load vs `nproc`, `r`, `b`, `wa`, `si/so`, `st` |
| High load average | `vmstat 1`, `ps -eo stat,pid,cmd \| grep -E '^(R\|D)'` | Many R = CPU; many D = I/O / NFS |
| CPU 100% | `top` (P), `pidstat 1`, `mpstat -P ALL 1` | Which process; one core or all; us vs sy vs st |
| "No space left on device" | `df -h; df -i` | Blocks full? Inodes full? |
| `df` full but `du` small | `lsof +L1` | Deleted files still open |
| Out of memory / app killed | `free -h; journalctl -k \| grep -i oom` | OOM killer messages, `available`, swap |
| Service won't start | `systemctl status svc; journalctl -u svc -n 50` | exit status (203/EXEC, 217/USER), error lines |
| "Address already in use" | `ss -ltnp 'sport = :PORT'` | Which PID owns the port |
| "Permission denied" | `ls -l`, `namei -l /full/path`, `findmnt -no OPTIONS <mnt>`, `id user` | Missing x on a dir, owner, noexec, SELinux/AppArmor |
| "Too many open files" | `cat /proc/PID/limits; ls /proc/PID/fd \| wc -l` | nofile limit vs fd count (leak?) |
| Cron job didn't run | `journalctl -u cron`, `crontab -l`, `ls /etc/cron.d` | Did cron start it? PATH/env/% errors |
| SSH login fails | `ssh -vvv user@host` (client), `journalctl -u ssh` (server) | Key offered? "bad ownership or modes" |
| Name resolution fails | `getent hosts name; dig name; cat /etc/resolv.conf` | Resolver IP, ping by IP works? |
| TLS errors / apt "not valid yet" | `timedatectl` | Clock wrong, NTP not synced |
| "Read-only file system" | `findmnt -no OPTIONS /mnt; dmesg -T \| grep -iE 'ext4\|xfs\|I/O error'` | FS errors → remounted ro, failing disk |
| Server unreachable | `ping`, `nc -zv host port`, then on console: `ip a; ip r; ss -ltn; nft list ruleset` | Interface/route/listener/firewall |
| Log file huge | `ls -lh; lsof file`, `cat /etc/logrotate.d/x` | Rotation missing, app not reopening file |

---

## Scenario 1 – Disk full
**Break it** (a 100 MB loop filesystem pretending to be `/var`)
```bash
truncate -s 100M /root/s1.img && mkfs.ext4 -q /root/s1.img
mkdir -p /mnt/s1 && mount -o loop /root/s1.img /mnt/s1
mkdir -p /mnt/s1/app/logs /mnt/s1/app/backups
dd if=/dev/zero of=/mnt/s1/app/backups/db-dump-old.sql bs=1M count=70 status=none
dd if=/dev/zero of=/mnt/s1/app/logs/debug.log bs=1M count=100 status=none   # stops at "No space left on device"
echo "test" > /mnt/s1/app/new.txt
```
**Symptoms:** `No space left on device`; applications fail to write logs, DBs crash, `apt` fails.
<details><summary>Diagnose & fix</summary>

```bash
df -hT /mnt/s1                                    # Use% 100%
df -i /mnt/s1                                     # inodes OK → it is blocks
du -xh --max-depth=2 /mnt/s1 | sort -h | tail     # biggest directories
find /mnt/s1 -xdev -type f -size +10M -exec ls -lh {} +
```
Fix (least risky first): delete/compress/move the old dump, **truncate** (not delete) the active log, rotate logs, clean package/journal caches, then extend the LV if it is a real capacity problem.
```bash
rm /mnt/s1/app/backups/db-dump-old.sql
truncate -s 0 /mnt/s1/app/logs/debug.log
df -h /mnt/s1
# real servers: journalctl --vacuum-size=500M; apt-get clean; lvextend -r -L +10G /dev/vg/lv_var
```
Note: ext4 keeps 5% reserved for root (`tune2fs -l <dev> | grep -i "reserved block"`), so users may see "full" earlier than root.
Cleanup: `umount /mnt/s1`.

**Say:** "I check `df -h` and `df -i` first to know if it is blocks or inodes, then `du -x` to find the directory and `find -size` for big files. I free space safely – truncate active logs instead of deleting them – then fix the root cause: logrotate, retention, or capacity, and I make sure we alert at 80–85% using `predict_linear` in Prometheus so we act before it is full."
</details>

---

## Scenario 2 – Inode exhaustion ("disk full" but space is free)
**Break it**
```bash
truncate -s 100M /root/s2.img && mkfs.ext4 -q -N 2000 /root/s2.img
mkdir -p /mnt/s2 && mount -o loop /root/s2.img /mnt/s2
mkdir -p /mnt/s2/php/sessions && cd /mnt/s2/php/sessions
seq -f "sess_%05g" 1 3000 | xargs touch 2>/dev/null; cd ~
echo hello > /mnt/s2/test.txt
```
**Symptoms:** `No space left on device`, but `df -h` shows lots of free space.
<details><summary>Diagnose & fix</summary>

```bash
df -h /mnt/s2        # ~10% used
df -i /mnt/s2        # IUse% 100%  ← the real problem
# which directory has the most files?
find /mnt/s2 -xdev -type f | cut -d/ -f1-5 | sort | uniq -c | sort -rn | head
ls -f /mnt/s2/php/sessions | wc -l      # ls -f = no sorting, fast on huge dirs
```
Fix: delete the small junk files (old sessions, cache, mail queue, orphaned temp files) – with huge directories prefer `find ... -delete` over `rm *` (argument list too long):
```bash
find /mnt/s2/php/sessions -type f -name 'sess_*' -delete
df -i /mnt/s2
```
Prevent: a cleanup job (`find -mmin +1440 -delete` or `systemd-tmpfiles`), fix the app that creates them, alert on `node_filesystem_files_free`. On ext4 the inode count is fixed at `mkfs` time (`-N` / `-i bytes-per-inode`); XFS allocates inodes dynamically.
Cleanup: `umount /mnt/s2`.

**Say:** "When df shows space but writes fail with ENOSPC, I check `df -i`. Millions of tiny files ate all inodes. I find the directory with `find | uniq -c`, clean it with `find -delete`, and add inode usage to monitoring – most people only alert on bytes."
</details>

---

## Scenario 3 – Deleted file still held open (df says full, du says empty)
**Break it**
```bash
truncate -s 200M /root/s3.img && mkfs.ext4 -q /root/s3.img
mkdir -p /mnt/s3 && mount -o loop /root/s3.img /mnt/s3
dd if=/dev/zero of=/mnt/s3/app.log bs=1M count=150 status=none
# an "application" keeps the log open and appends to it
nohup bash -c 'exec 3>>/mnt/s3/app.log; while true; do echo "$(date) request ok" >&3; sleep 1; done' >/dev/null 2>&1 &
sleep 1
rm /mnt/s3/app.log          # someone "cleaned up" the big log
```
**Symptoms:** `df -h /mnt/s3` still shows ~150 MB used, `du -sh /mnt/s3` shows almost nothing. Space does not come back.
<details><summary>Diagnose & fix</summary>

```bash
df -h /mnt/s3; du -sh /mnt/s3          # mismatch!
lsof +L1                               # open files with link count 0
lsof +L1 /mnt/s3                       # limit to this filesystem
# COMMAND PID ... FD  ... NLINK ... NAME
# bash    1234     3w        0       /mnt/s3/app.log (deleted)
# sleep   1240     3w        0       /mnt/s3/app.log (deleted)   ← children inherited fd 3 too
ls -l /proc/<PID>/fd | grep deleted
```
Why: `rm` only removes the **name**. The inode and its blocks are freed only when the link count is 0 **and** no process has the file open.

Fix options:
```bash
# 1) Best: restart/reload the service so it closes and reopens its log
#    (here: kill the writer)
pkill -f 'request ok'
# 2) If you cannot restart now: truncate the file through /proc
: > /proc/<PID>/fd/3
df -h /mnt/s3                          # space is back
```
Prevent: never `rm` an active log – use `truncate -s 0` or logrotate with `postrotate` reload / `copytruncate`.
Cleanup: `umount /mnt/s3`.

**Say:** "If `df` and `du` disagree, a process still holds a deleted file. `lsof +L1` shows it. I restart or reload that process, or truncate it via `/proc/PID/fd/N` if I can't restart right now, and then fix the rotation so people don't need to `rm` logs."
</details>

---

## Scenario 4 – High CPU process
**Break it**
```bash
cp /usr/bin/yes /usr/local/bin/report-gen
nohup /usr/local/bin/report-gen > /dev/null 2>&1 &
nohup /usr/local/bin/report-gen > /dev/null 2>&1 &
```
**Symptoms:** CPU usage alert, load average ≈ number of busy processes, everything else is slower.
<details><summary>Diagnose & fix</summary>

```bash
uptime; nproc
top                                         # press P (sort by CPU), 1 (per CPU)
ps -eo pid,ppid,user,ni,%cpu,%mem,etime,cmd --sort=-%cpu | head -5
pidstat -u 1 3                              # %usr vs %system per process
P=$(pgrep -o report-gen)
ls -l /proc/$P/exe /proc/$P/cwd            # which binary, which directory
ps -o user,lstart,ppid,cmd -p $P            # who started it and when
pstree -ps $P                               # its parents (cron? a shell? a service?)
strace -c -p $P  # (Ctrl+C after 2-3 s) → mostly write() → it is busy writing
cat /proc/$P/status | grep -E 'State|Threads|voluntary'
```
For a real application: `top -H -p PID` (which thread), `perf top -p PID` (which function), Java: `jstack`, Python: `py-spy dump`.

Fix depends on business impact: stop it (`kill PID`, then `kill -9` if needed), lower priority (`renice -n 19 -p PID`), or limit it (`systemctl set-property svc.service CPUQuota=50%`), then find **why** (bug, infinite loop, traffic spike, bad deploy, crypto-miner?).
```bash
pkill report-gen; rm /usr/local/bin/report-gen
```
**Say:** "I identify the process with `top`/`pidstat`, check if it is user or system time, who owns it and its parent, then look inside with `strace` or `perf`. I contain it with renice or a cgroup CPU quota before I kill anything important, and I check whether a recent deploy caused it."
</details>

---

## Scenario 5 – High load average but CPU is idle (I/O wait / D state)
**Break it – Option A: heavy disk I/O (always works)**
```bash
stress-ng --hdd 4 --hdd-bytes 256M --timeout 300s >/dev/null 2>&1 &
```
**Break it – Option B: a "dead NFS server" (the classic real-world case)**
```bash
apt-get install -y -qq nfs-kernel-server >/dev/null
mkdir -p /srv/nfs /mnt/nfs
echo '/srv/nfs 127.0.0.1(rw,sync,no_subtree_check,no_root_squash)' > /etc/exports
exportfs -ra && systemctl restart nfs-server
mount -t nfs -o hard 127.0.0.1:/srv/nfs /mnt/nfs && touch /mnt/nfs/ok && ls /mnt/nfs
systemctl stop nfs-server                       # the NFS server "dies"
for i in $(seq 1 8); do (touch /mnt/nfs/file$i &) ; done   # these processes will hang
```
**Symptoms:** `uptime` load is high (Option B: grows towards 8+), but `top` shows CPU mostly idle. Commands touching the disk/mount hang. `kill -9` does not remove the stuck processes. Careful: plain `df` and `ls /mnt/nfs` will also hang while the NFS server is dead – use `df -l` (local filesystems only) or `timeout 5 df`.
<details><summary>Diagnose & fix</summary>

```bash
uptime                                         # load 8+ on a 2-CPU VM
vmstat 1 5                                     # 'b' column > 0 (blocked), 'wa' high in option A
top                                            # %Cpu: high id (B) or high wa (A)
ps -eo state,pid,wchan:32,cmd | awk '$1=="D"'  # D = uninterruptible sleep, wchan = kernel function it waits in
iostat -xz 1 3                                 # option A: w_await, aqu-sz, %util high
pidstat -d 1 3                                 # option A: which process does the I/O
cat /proc/pressure/io                          # PSI: % of time tasks stalled on I/O
dmesg -T | tail                                # option B: "nfs: server 127.0.0.1 not responding, still trying"
cat /proc/<PID>/stack                          # kernel stack of a D process (root)
```
**Why:** Linux load average counts **R (runnable) + D (uninterruptible)** tasks. Processes waiting on a slow disk or a dead NFS server sit in **D** state, add to load, use no CPU, and cannot be killed until the I/O returns (or fails).

Fix:
- Option A: find the heavy writer (`pidstat -d`, `iotop`), reschedule/limit it (`ionice -c3 -p PID`, `IOWeight=`/`IOWriteBandwidthMax=` in systemd), check disk health (`dmesg`, `smartctl -a`), move to faster storage.
- Option B: bring the NFS server back → the stuck processes finish:
```bash
systemctl start nfs-server       # NFSv4 has a grace period (~90 s) after restart – then the stuck processes finish
sleep 100; ps -eo state,cmd | grep -c '^D'
umount /mnt/nfs                    # cleanup (if stuck: umount -f -l /mnt/nfs)
pkill stress-ng                    # option A cleanup
```
If the server can't come back: `umount -f -l`, and use `soft`/`timeo`/`retrans` or automount options for non-critical mounts.

**Say:** "On Linux, load includes D-state tasks, so high load with idle CPU means something is blocked on I/O. I confirm with `vmstat` (b column, wa), `ps` for D state and the `wchan`, `iostat -x` for disk latency, and `dmesg` for storage or NFS errors. I can't kill D processes – I fix the storage/NFS side."
</details>

---

## Scenario 6 – Memory leak and the OOM killer
**Break it** (inside a 150 MB cgroup so the VM itself stays safe)
```bash
cat > /usr/local/bin/leaky.py <<'EOF'
import time
cache = []
while True:
    cache.append("x" * 10_000_000)   # ~10 MB more every 0.2 s, never freed
    time.sleep(0.2)
EOF
systemd-run --unit=leaky -p MemoryMax=150M -p MemorySwapMax=0 /usr/bin/python3 /usr/local/bin/leaky.py
watch -n1 'systemctl show leaky -p MemoryCurrent; ps -o pid,rss,cmd -C python3'    # Ctrl+C after it dies
```
**Symptoms:** process RSS grows steadily, then the process disappears; service shows failed; exit code 137 / signal KILL.
<details><summary>Diagnose & fix</summary>

```bash
systemctl status leaky --no-pager          # Active: failed (Result: oom-kill)
journalctl -u leaky --no-pager | tail -5   # "A process of this unit has been killed by the OOM killer"
journalctl -k | grep -iE "out of memory|oom" | tail -5
# Memory cgroup out of memory: Killed process 1234 (python3) total-vm:..., anon-rss:...
dmesg -T | grep -i "killed process"
free -h                                    # host still has free memory → it was the cgroup limit
```
Host-wide OOM looks like `Out of memory: Killed process ...` without "Memory cgroup". Useful checks: `ps aux --sort=-rss | head`, `cat /proc/<pid>/status | grep VmRSS`, `cat /proc/<pid>/oom_score`, `/proc/meminfo` (Slab, Shmem), `smem`, `pmap -x <pid>`.

Fix: short term restart + raise limit if the workload really needs more; long term find the leak (heap profiler, compare memory over time in Grafana – a steady ramp then a drop = leak + OOM kill + restart). Protect critical daemons with `OOMScoreAdjust=-900` (systemd) and make sure non-critical ones die first.
```bash
systemctl reset-failed leaky; rm /usr/local/bin/leaky.py
```
**Say:** "I confirm OOM in the kernel log – 'Memory cgroup out of memory' tells me it was a container/cgroup limit, not the whole host. Exit code 137 is SIGKILL. Then I look at the memory trend: a ramp that never goes down is a leak, so I give the team the evidence and set alerts on memory growth before it hits the limit."
</details>

---

## Scenario 7 – Zombie processes
**Break it** (a buggy parent that never calls `wait()`)
```bash
cat > /usr/local/bin/bad-parent.py <<'EOF'
import os, time
for i in range(5):
    if os.fork() == 0:
        os._exit(0)          # child exits immediately
time.sleep(3600)             # parent never calls os.wait()
EOF
nohup python3 /usr/local/bin/bad-parent.py >/dev/null 2>&1 &
```
**Symptoms:** `top` header shows `5 zombie`; `ps` shows `<defunct>` processes with state `Z`; `kill -9` on them does nothing.
<details><summary>Diagnose & fix</summary>

```bash
top -b -n1 | head -3                                 # Tasks: ... 5 zombie
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'            # list zombies and their PPID
kill -9 <zombie_pid>; ps -p <zombie_pid> -o stat=     # still Z – it's already dead
ps -o pid,cmd -p <PPID>                              # the parent: python3 bad-parent.py
pstree -p <PPID>
```
A zombie is a finished process whose exit status was not collected by its parent. It uses no CPU or memory – only a PID slot. Fix the **parent**:
```bash
kill -s SIGCHLD <PPID>     # asks parent to reap (works only if it has a handler – not here)
kill <PPID>                # parent dies → zombies are adopted by PID 1 (systemd) → reaped immediately
ps -eo stat | grep -c '^Z' # 0
```
Real fix: the application must `wait()` for children (or ignore SIGCHLD). In containers, use an init like `tini` (`docker run --init`) because your app is PID 1.

**Say:** "You can't kill a zombie because it's already dead. I find its parent with `ps -o ppid`, and either get the parent to reap it or restart the parent so PID 1 adopts and reaps the zombies. A few are harmless; thousands can exhaust `pid_max`, so I report the bug to the app owners."
</details>

---

## Scenario 8 – Service fails to start (bad unit file)
**Break it**
```bash
mkdir -p /opt/payments
cat > /opt/payments/run.sh <<'EOF'
#!/bin/bash
echo "payments starting on 8088"
exec python3 -m http.server 8088
EOF
cat > /etc/systemd/system/payments.service <<'EOF'
[Unit]
Description=Payments API
[Service]
User=payments
ExecStart=/opt/payments/run.sh
Restart=on-falure
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl start payments
```
**Symptoms:** `systemctl start` returns without an error (with `Type=simple` the start "succeeds" as soon as systemd forks), but a second later `systemctl status payments` shows `failed` and the port is not open. (With `Type=exec` you would see `Job for payments.service failed...` directly.)
<details><summary>Diagnose & fix</summary>

```bash
systemctl status payments --no-pager       # Main process exited, code=exited, status=217/USER
journalctl -u payments -n 20 --no-pager    # "Failed to determine user credentials: No such process"
systemd-analyze verify /etc/systemd/system/payments.service
#   ...payments.service:6: Failed to parse service restart specifier, ignoring: on-falure
```
Fix one problem at a time:
```bash
useradd -r -s /usr/sbin/nologin payments                   # 1) user did not exist  (217/USER)
systemctl start payments; systemctl status payments --no-pager
#   status=203/EXEC  journal: "Failed to execute /opt/payments/run.sh: Permission denied"
chmod 755 /opt/payments/run.sh                             # 2) script not executable (203/EXEC)
sed -i 's/on-falure/on-failure/' /etc/systemd/system/payments.service   # 3) typo
systemctl daemon-reload                                    # ALWAYS after editing units
systemctl restart payments && systemctl status payments --no-pager
curl -sI localhost:8088 | head -1
```
Other common causes: relative path or shell syntax (`|`, `>`, `&&`) in `ExecStart`, missing `WorkingDirectory` (200/CHDIR), missing `EnvironmentFile`, wrong `Type=` (forking vs simple → timeout), port already used, SELinux label (RHEL), forgetting `daemon-reload` ("unit file changed on disk" warning).
Cleanup: `systemctl disable --now payments`.

**Say:** "`systemctl status` gives me the exit code – 203 is exec problem, 217 is user, 200 is working directory – and `journalctl -u` gives the real error. I validate with `systemd-analyze verify`, fix one thing at a time, and never forget `daemon-reload`."
</details>

---

## Scenario 9 – Port already in use
**Break it**
```bash
apt-get install -y -qq nginx >/dev/null
systemctl stop nginx
nohup python3 -m http.server 80 --directory /tmp >/dev/null 2>&1 &     # someone's test server grabs port 80
sleep 1; systemctl start nginx
```
**Symptoms:** nginx fails to start; `bind() to 0.0.0.0:80 failed (98: Address already in use)`.
<details><summary>Diagnose & fix</summary>

```bash
systemctl status nginx --no-pager
journalctl -u nginx -n 20 --no-pager | grep -i "in use"
nginx -t                                     # config itself is OK
ss -ltnp 'sport = :80'                       # LISTEN ... users:(("python3",pid=1234,fd=3))
lsof -i :80 -sTCP:LISTEN
fuser -v 80/tcp
ps -o pid,user,lstart,cmd -p <PID>
```
Fix: stop the process that should not be there (or move one of them to another port), then start the real service:
```bash
kill <PID>
systemctl start nginx && curl -sI localhost | head -1
```
Note: a port in `TIME_WAIT` does not block a server that uses `SO_REUSEADDR` (nginx does). Also check for two copies of the same service (one started by hand, one by systemd) and duplicate `listen` lines in nginx configs.
Cleanup: `systemctl disable --now nginx`.

**Say:** "Error 98 means another socket holds the port. `ss -ltnp` shows the PID, I check what it is and who started it, stop the wrong one, and start the service. If it is a stale copy of the same app, I make sure only systemd manages it."
</details>

---

## Scenario 10 – Permission denied (3 classic causes)
**Break it**
```bash
# (a) noexec mount
mkdir -p /mnt/scripts && mount -t tmpfs -o noexec tmpfs /mnt/scripts
printf '#!/bin/bash\necho "deploy ok"\n' > /mnt/scripts/deploy.sh && chmod 755 /mnt/scripts/deploy.sh
/mnt/scripts/deploy.sh

# (b) missing x on a parent directory
id appuser &>/dev/null || useradd -m appuser
mkdir -p /data/app/conf && echo "port=8080" > /data/app/conf/app.conf
chmod 644 /data/app/conf/app.conf; chmod 755 /data /data/app/conf
chmod 750 /data/app                       # others lost x on /data/app
su - appuser -c 'cat /data/app/conf/app.conf'

# (c) SUID bit removed from sudo
id ops1 &>/dev/null || useradd -m -s /bin/bash -G sudo ops1
chmod u-s /usr/bin/sudo
su - ops1 -c 'sudo -l'
```
**Symptoms:** (a) `Permission denied` although the file is `rwxr-xr-x` (exit code 126). (b) `cat: /data/app/conf/app.conf: Permission denied` although the file is 644. (c) `sudo: /usr/bin/sudo must be owned by uid 0 and have the setuid bit set`.
<details><summary>Diagnose & fix</summary>

```bash
# (a)
ls -l /mnt/scripts/deploy.sh                  # rwxr-xr-x – looks fine
findmnt -no OPTIONS /mnt/scripts              # rw,...,noexec
bash /mnt/scripts/deploy.sh                   # works: bash only READS the file
mount -o remount,exec /mnt/scripts && /mnt/scripts/deploy.sh    # or move the script elsewhere

# (b)
namei -l /data/app/conf/app.conf              # shows perms of EVERY path component
#  drwxr-x--- root root app   ← others have no x → cannot traverse
chmod o+x /data/app                           # or better: chgrp appgroup + g+x (least privilege)
su - appuser -c 'cat /data/app/conf/app.conf'

# (c)
ls -l /usr/bin/sudo                           # -rwxr-xr-x (should be -rwsr-xr-x)
chmod 4755 /usr/bin/sudo
su - ops1 -c 'sudo -l'                        # asks for password now = sudo works again
# RHEL: rpm -V sudo → ".M......." = mode changed vs the package.
# Ubuntu: dpkg --verify only checks checksums (not modes) → compare with a healthy server: stat -c '%a %U %n' /usr/bin/sudo
```
Checklist for "Permission denied": file mode and owner (`ls -l`, `id user`), **x on every parent dir** (`namei -l`), ACLs (`getfacl`), mount options (`noexec`, `nosuid`, `ro`), immutable attribute (`lsattr`), SELinux (`ausearch -m AVC`, `ls -Z`) on RHEL, AppArmor (`journalctl -k | grep DENIED`) on Ubuntu, and capabilities for ports < 1024.
Cleanup: `umount /mnt/scripts`.

**Say:** "Permission denied is not always the file mode. I check the whole path with `namei -l`, the mount options with `findmnt`, ACLs and attributes, and on RHEL SELinux. For setuid binaries like sudo I compare the mode with a healthy server, or use `rpm -V` on RHEL."
</details>

---

## Scenario 11 – Too many open files (ulimit / fd leak)
**Break it**
```bash
cat > /usr/local/bin/fdleak.py <<'EOF'
import time
handles = []
while True:
    try:
        handles.append(open("/etc/hostname"))     # opened, never closed = fd leak
        if len(handles) % 50 == 0:
            print(f"open handles: {len(handles)}", flush=True)
    except OSError as e:
        print(f"ERROR: {e}", flush=True)
        time.sleep(2)
    time.sleep(0.02)
EOF
systemd-run --unit=fdleak -p LimitNOFILE=256 /usr/bin/python3 /usr/local/bin/fdleak.py
sleep 10; journalctl -u fdleak -n 5 --no-pager
```
**Symptoms:** `OSError: [Errno 24] Too many open files` in logs. In real servers: nginx `accept4() failed (24: Too many open files)`, Java `java.net.SocketException: Too many open files`, failing connections.
<details><summary>Diagnose & fix</summary>

```bash
PID=$(systemctl show -p MainPID --value fdleak)
grep "open files" /proc/$PID/limits          # Max open files  256  256
ls /proc/$PID/fd | wc -l                     # ~256 = limit reached
lsof -p $PID | awk '{print $NF}' | sort | uniq -c | sort -rn | head   # WHAT is open → /etc/hostname x 253 = leak
cat /proc/sys/fs/file-nr                     # system-wide usage (ENFILE if this is the limit)
```
Two kinds of fix:
1. **Raise the limit** if the load is real (many connections):
```bash
mkdir -p /etc/systemd/system/myapp.service.d
printf '[Service]\nLimitNOFILE=65536\n' > /etc/systemd/system/myapp.service.d/limits.conf
systemctl daemon-reload && systemctl restart myapp       # for a normal (non-transient) service
```
For login shells: `/etc/security/limits.d/*.conf` (pam_limits) – **not** used by systemd services. System-wide: `fs.file-max` sysctl.

2. **Fix the leak** if the count only grows (graph `process_open_fds / process_max_fds` in Prometheus). Raising the limit only delays the crash.
```bash
systemctl stop fdleak; rm /usr/local/bin/fdleak.py
```
**Say:** "Errno 24 means the process hit its nofile limit. I compare `/proc/PID/limits` with the count in `/proc/PID/fd`, and use `lsof -p` to see what is open. If it's real traffic I raise `LimitNOFILE` in the systemd unit – limits.conf doesn't apply to services. If the number only goes up, it's a leak and the app needs fixing."
</details>

---

## Scenario 12 – Cron job not running
**Break it**
```bash
systemctl enable --now cron
printf '#!/bin/bash\necho "report generated"\n' > /usr/local/bin/report-tool && chmod +x /usr/local/bin/report-tool
mkdir -p /opt/scripts
cat > /opt/scripts/backup.sh <<'EOF'
#!/bin/bash
echo "$(date) backup start"
report-tool
EOF
chmod +x /opt/scripts/backup.sh
/opt/scripts/backup.sh                    # works by hand!
echo '* * * * * root /opt/scripts/backup.sh >> /var/log/backup.log 2>&1' > /etc/cron.d/backup.job
```
**Symptoms:** after 2+ minutes `/var/log/backup.log` does not exist. Then (after the first fix) the log shows `report-tool: command not found` – but the script works when you run it by hand.
<details><summary>Diagnose & fix</summary>

```bash
systemctl status cron --no-pager                 # cron is running
journalctl -u cron --since "5 min ago" --no-pager   # NO "CMD (/opt/scripts/backup.sh)" lines → cron ignores the file
ls /etc/cron.d/                                  # backup.job  ← name contains a dot
```
**Problem 1:** On Debian/Ubuntu, cron ignores files in `/etc/cron.d/` (and run-parts ignores scripts in `/etc/cron.daily/` etc.) whose names contain a **dot**.
```bash
mv /etc/cron.d/backup.job /etc/cron.d/backup
sleep 65; journalctl -u cron -n 3 --no-pager      # (root) CMD (/opt/scripts/backup.sh >> ...)
cat /var/log/backup.log                          # "report-tool: command not found"
```
**Problem 2:** cron's `PATH` is only `/usr/bin:/bin`; your shell has `/usr/local/bin`.
```bash
sed -i 's|^report-tool|/usr/local/bin/report-tool|' /opt/scripts/backup.sh
# or add at top of the cron file:   PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
sleep 65; tail -2 /var/log/backup.log            # "report generated"
```
Debug trick: add `* * * * * root env > /tmp/cron-env.txt` to see cron's real environment, then test with `env -i PATH=/usr/bin:/bin /bin/sh -c /opt/scripts/backup.sh`.
Other causes: `%` not escaped, missing user field in `/etc/cron.d` / `/etc/crontab`, no newline at end of file, CRLF line endings, script not executable, `/etc/cron.deny`, timezone, the server was off (use systemd timer with `Persistent=true` or anacron).
Cleanup: `rm /etc/cron.d/backup`.

**Say:** "First I check if cron even started the job – `journalctl -u cron` shows a CMD line per run. If there's no line, the crontab isn't loaded: syntax, user field, file name, permissions. If it ran but failed, it's almost always the environment: PATH, no profile, `sh` instead of bash, or an unescaped `%`. I always redirect output to a log."
</details>

---

## Scenario 13 – SSH login fails (key auth + permissions)
**Break it**
```bash
apt-get install -y -qq openssh-server >/dev/null; systemctl enable --now ssh
id deploy &>/dev/null || useradd -m -s /bin/bash deploy
mkdir -p -m 700 /root/.ssh && rm -f /root/.ssh/deploy_key /root/.ssh/deploy_key.pub
ssh-keygen -t ed25519 -N "" -f /root/.ssh/deploy_key -q
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
install -m 600 -o deploy -g deploy /root/.ssh/deploy_key.pub /home/deploy/.ssh/authorized_keys
ssh -i /root/.ssh/deploy_key -o BatchMode=yes -o StrictHostKeyChecking=accept-new deploy@localhost 'echo LOGIN OK'   # works
# now "someone" fixes a problem the wrong way:
chmod 777 /home/deploy/.ssh
chown root:root /home/deploy/.ssh/authorized_keys
ssh -i /root/.ssh/deploy_key -o BatchMode=yes deploy@localhost 'echo LOGIN OK'
```
**Symptoms:** `deploy@localhost: Permission denied (publickey).` although the key is correct.
<details><summary>Diagnose & fix</summary>

Client side:
```bash
ssh -v -i /root/.ssh/deploy_key -o BatchMode=yes deploy@localhost 2>&1 | grep -iE "offering|authentications|denied"
# "Offering public key ..." then "Authentications that can continue: publickey" → server rejected it
```
Server side (the real reason is only here):
```bash
journalctl -u ssh -n 20 --no-pager        # or: grep sshd /var/log/auth.log   (RHEL: /var/log/secure)
# Could not open user 'deploy' authorized keys '/home/deploy/.ssh/authorized_keys': Permission denied
#   (sshd reads the file AS the user → a root-owned 600 file is unreadable)
# after fixing only the owner you would see the second problem:
# Authentication refused: bad ownership or modes for directory /home/deploy/.ssh
ls -ld /home/deploy /home/deploy/.ssh; ls -l /home/deploy/.ssh
```
Fix (StrictModes requires: home and `~/.ssh` not writable by group/others, files owned by the user):
```bash
chmod 700 /home/deploy/.ssh
chown -R deploy:deploy /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys
ssh -i /root/.ssh/deploy_key -o BatchMode=yes deploy@localhost 'echo LOGIN OK'
```
Other SSH failure causes: wrong user / key not in `authorized_keys` (typo, line break in key), `AllowUsers`/`AllowGroups`/`DenyUsers`, `PubkeyAuthentication no`, account locked or shell `/usr/sbin/nologin`, home dir missing, SELinux context on `.ssh` (RHEL: `restorecon -Rv ~/.ssh`), firewall/port, `Too many authentication failures` (agent offers too many keys → use `-o IdentitiesOnly=yes`), host key changed (`ssh-keygen -R host`), private key permissions on client (`UNPROTECTED PRIVATE KEY FILE` → `chmod 600`). Use `sshd -t` after editing `sshd_config`, and `sshd -T | grep -i <option>` to see the effective value.

**Say:** "The client only says 'Permission denied (publickey)'; the real reason is in the server's auth log. Most often it's StrictModes: `.ssh` must be 700, `authorized_keys` 600, owned by the user, and the home dir not group-writable. I always keep one session open when I change SSH config and test with `sshd -t` first."
</details>

---

## Scenario 14 – DNS resolution failing
**Break it**
```bash
apt-get install -y -qq dnsutils >/dev/null           # install tools BEFORE breaking DNS
cp -P /etc/resolv.conf /root/resolv.conf.bak          # -P keeps it a symlink if it is one
ls -l /etc/resolv.conf
rm -f /etc/resolv.conf
echo "nameserver 192.0.2.53" > /etc/resolv.conf       # unreachable (TEST-NET) resolver
curl -sS -m 10 https://www.akamai.com -o /dev/null
```
**Symptoms:** `curl: (6) Could not resolve host`, `apt-get update` → `Temporary failure resolving`, `ping google.com` fails – but `ping 1.1.1.1` works.
<details><summary>Diagnose & fix</summary>

```bash
ping -c1 1.1.1.1                     # network/route OK → it's DNS
getent hosts www.akamai.com          # what applications see (NSS: /etc/hosts then DNS) → nothing
dig www.akamai.com                   # ";; connection timed out; no servers could be reached"  SERVER: 192.0.2.53
dig @1.1.1.1 www.akamai.com +short   # works directly → upstream DNS fine, local resolver config is wrong
cat /etc/resolv.conf; ls -l /etc/resolv.conf     # not the systemd-resolved symlink anymore
resolvectl status                     # systemd-resolved itself is OK
grep hosts /etc/nsswitch.conf         # hosts: files dns ...
```
Fix:
```bash
rm -f /etc/resolv.conf && cp -P /root/resolv.conf.bak /etc/resolv.conf
# default on Ubuntu:  ln -sf ../run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
getent hosts www.akamai.com && curl -sI https://www.akamai.com | head -1
```
Other DNS causes: wrong entry in `/etc/hosts`, `nsswitch.conf` order, firewall blocking UDP/TCP 53, resolver overloaded, search domain/`ndots` causing slow lookups, DNSSEC failures, netplan/DHCP pushing a bad DNS, negative caching (NXDOMAIN cached – check SOA min TTL), `systemd-resolved` down (`systemctl status systemd-resolved`). Something overwriting resolv.conf (DHCP, cloud-init, NetworkManager) – fix it at the source (netplan `nameservers:`), not with `chattr +i`.

**Say:** "I separate network from DNS: ping an IP first. Then `getent hosts` to see what apps see, `dig` against the configured server and against a known public server. If public works and local doesn't, it's the resolver config – on Ubuntu usually the systemd-resolved stub and netplan. For Akamai, DNS is core, so I'd also check TTLs and caching."
</details>

---

## Scenario 15 – Time drift / NTP not syncing
**Break it**
```bash
timedatectl set-ntp false || true          # stop automatic sync (timesyncd/chrony)
date -s "2020-01-01 10:00:00"
curl -sS https://www.akamai.com -o /dev/null
apt-get update 2>&1 | tail -3
```
**Symptoms:** TLS fails (`SSL certificate problem: certificate is not yet valid`), `apt-get update` → `Release file ... is not valid yet`, logs have wrong timestamps, Kerberos/OTP/JWT tokens rejected, Prometheus "out of bounds" samples, cluster members (etcd, Galera, Ceph) complain about clock skew.
<details><summary>Diagnose & fix</summary>

```bash
date; timedatectl                         # System clock synchronized: no / NTP service: inactive
curl -sI http://www.google.com | grep -i '^date:'      # real time from an HTTP header (plain http – TLS is broken)
systemctl status systemd-timesyncd --no-pager           # or: chronyc tracking / chronyc sources -v
timedatectl timesync-status 2>/dev/null                 # timesyncd details (server, offset)
```
Fix:
```bash
timedatectl set-ntp true                  # re-enable; timesyncd steps a big offset
sleep 10; timedatectl | grep -E "Local time|synchronized"
# chrony:   systemctl restart chronyd; chronyc makestep
# if NTP (UDP 123) is blocked in this lab VM, set the time from HTTP once:
date -s "$(curl -sI http://www.google.com | tr -d '\r' | awk -F': ' 'tolower($1)=="date"{print $2}')"
```
Then: why did it drift? NTP service disabled, UDP 123 blocked by firewall, unreachable NTP servers, VM paused/restored, bad hardware clock (`hwclock --systohc` after sync).

**Say:** "When I see certificate 'not yet valid' or apt 'not valid yet', I check the clock first. `timedatectl` shows if NTP is synced; `chronyc tracking` shows the offset. Every server must sync to the same NTP sources, and we alert on `node_timex_offset_seconds` – wrong time breaks TLS, logs correlation and distributed systems."
</details>

---

## Scenario 16 – Read-only file system
**Break it** – Part A (simple) and Part B (a real filesystem error)
```bash
truncate -s 100M /root/s16.img && mkfs.ext4 -q /root/s16.img
DEV=$(losetup -f --show /root/s16.img); echo $DEV
mkdir -p /mnt/s16 && mount -o errors=remount-ro $DEV /mnt/s16 && echo ok > /mnt/s16/a.txt

# Part A: someone remounted it read-only
mount -o remount,ro /mnt/s16
touch /mnt/s16/b.txt                         # Read-only file system

# Part B: a filesystem error (ext4 test hook) → kernel aborts the journal and remounts read-only
mount -o remount,rw /mnt/s16
echo "simulated disk error" > /sys/fs/ext4/$(basename $DEV)/trigger_fs_error
touch /mnt/s16/c.txt
```
**Symptoms:** `touch: cannot touch ...: Read-only file system` (Part A). Part B: `Read-only file system` or, on newer kernels, `Input/output error`; apps fail to write; DB goes down.
<details><summary>Diagnose & fix</summary>

```bash
findmnt -no OPTIONS /mnt/s16                  # Part A: ro,...   (Part B: newer kernels may still show rw here – trust dmesg)
dmesg -T | tail -5                            # Part B:
#  EXT4-fs error (device loop3): trigger_test_error:...: comm bash: simulated disk error
#  Aborting journal on device loop3-8.
#  EXT4-fs (loop3): Remounting filesystem read-only
journalctl -k | grep -iE "I/O error|EXT4-fs error|XFS.*(error|shutdown)|remount"
```
Part A fix: `mount -o remount,rw /mnt/s16`.

Part B fix: the kernel protected the data because of an error (`errors=remount-ro`). **Do not just remount rw.** Find the cause (disk errors in dmesg, `smartctl -a /dev/sdX`, SAN/Cinder/Ceph issue), then unmount and check the filesystem:
```bash
umount /mnt/s16
e2fsck -fy $DEV            # exit code 1 = errors were corrected     (XFS: xfs_repair /dev/...)
mount $DEV /mnt/s16 && touch /mnt/s16/c.txt && echo writable
umount /mnt/s16; losetup -d $DEV
```
For the root filesystem: you cannot unmount it – reboot into rescue mode / use `fsck` at boot / OpenStack `server rescue`, and replace the disk if it is failing.

**Say:** "Read-only is usually the kernel protecting the filesystem after an error. I read `dmesg` for I/O or ext4/XFS errors, check the disk or storage backend, then unmount and run `fsck` or `xfs_repair`. Forcing it back to rw without checking can corrupt data."
</details>

---

## Scenario 17 – Broken /etc/fstab (without breaking your VM!)
> **Do NOT put a bad line into the real `/etc/fstab` and reboot** – the VM would hang in emergency mode and Killercoda has no console for you to fix it. We test a **copy** with `findmnt --verify --tab-file` and `mount -a -T` (= `--fstab`).

**Break it**
```bash
cp /etc/fstab /root/fstab.test
cat >> /root/fstab.test <<'EOF'
UUID=11111111-2222-3333-4444-555555555555  /data        ext4  defaults  0 2
/dev/vdz1                                  /backup      xfs   defaults  0 2
tmpfs                                      /mnt/cache   tmpfs defualts,size=64M 0 0
EOF
findmnt --verify --tab-file /root/fstab.test
mount -a -T /root/fstab.test
```
**Symptoms:** `findmnt --verify` reports errors (`unreachable on boot required source: UUID=...`, `unreachable on boot required target`), `mount -a` prints `can't find UUID=...`, `mount point does not exist`, and – once `/mnt/cache` exists – `wrong fs type, bad option...` for the typo in the options.
<details><summary>Diagnose & fix</summary>

Errors in the copy:
1. UUID does not exist → check with `blkid` / `lsblk -f` (disk replaced or reformatted → new UUID).
2. `/dev/vdz1` does not exist (and device names can change – always use `UUID=`).
3. `defualts` typo in options; mount point `/mnt/cache` does not exist.

What happens at **boot** with such a line: systemd waits ~90 s for the device (`A start job is running for dev-disk-by\x2duuid...`), then the mount unit fails, `local-fs.target` fails and you land in **emergency mode** ("Give root password for maintenance").

How to recover a real server:
```bash
# in emergency shell:
mount -o remount,rw /
vi /etc/fstab                 # comment out / fix the line (use UUID from blkid)
systemctl daemon-reload
mount -a                      # no errors?
reboot                        # or: systemctl default
```
If you have no root password: GRUB → `e` → add `systemd.unit=emergency.target` or `init=/bin/bash` → fix. Cloud VM (OpenStack): `openstack server rescue`, mount the root disk on the rescue VM, fix fstab, `unrescue`.

Prevention:
- Always run `findmnt --verify` and `mount -a` after editing fstab, **before** reboot.
- Use `nofail` for non-critical disks and `_netdev` for network filesystems; `x-systemd.device-timeout=10s` to fail fast.
- Manage fstab with Ansible `ansible.posix.mount` and test in staging.

**Say:** "A bad fstab entry is the most common reason a server drops into emergency mode after reboot. I always validate with `findmnt --verify` and `mount -a` before rebooting and use `nofail` for data disks. To recover: remount root rw in the emergency shell, fix the line, daemon-reload, reboot – or rescue mode in OpenStack."
</details>

---

## Scenario 18 – "The server is slow" (60-second checklist)
**Break it** (a mystery mix of load)
```bash
nohup stress-ng --cpu "$(nproc)" --cpu-load 70 --timeout 900s >/dev/null 2>&1 &
nohup stress-ng --hdd 2 --hdd-bytes 256M --timeout 900s >/dev/null 2>&1 &
nohup stress-ng --vm 1 --vm-bytes 40% --vm-keep --timeout 900s >/dev/null 2>&1 &
```
**Symptoms:** users say "everything is slow", no clear error.
<details><summary>Diagnose & fix</summary>

Run Brendan Gregg's checklist and say what each tells you:
```bash
uptime                   # load > nproc and rising (1m > 15m)
dmesg -T | tail          # no OOM / disk errors → good
vmstat 1 5               # r > nproc (CPU saturation), b > 0 & wa > 0 (I/O), si/so = 0 (no swapping)
mpstat -P ALL 1 3        # all CPUs busy in %usr → not a single-thread problem
pidstat 1 3              # stress-ng-cpu workers on top of CPU
iostat -xz 1 3           # one device with high w/s, w_await, aqu-sz, %util
free -m                  # used grew (~40% of RAM), available still OK
sar -n DEV 1 3           # network quiet
sar -n TCP,ETCP 1 3      # no retransmits
top                      # confirm the top consumers
cat /proc/pressure/{cpu,memory,io}    # PSI: which resource makes tasks wait
```
Conclusion: CPU saturation (from the `--cpu` workers) plus disk write load; memory OK. Fix: stop/limit the offending jobs (`pkill stress-ng`), move batch jobs off-peak, cgroup limits, scale out.

Next layer if the host looks healthy: the application (latency per endpoint, thread pools, GC), its dependencies (DB, DNS, upstream APIs), network (packet loss, `mtr`), and recent changes.

**Say:** "I don't guess. I run the 60-second checklist – uptime, dmesg, vmstat, mpstat, pidstat, iostat, free, sar – which covers CPU, memory, disk and network in one minute using the USE method. Then I go deeper only on the saturated resource, and compare with Grafana history to see when it started and what changed."
</details>

---

## Scenario 19 – Log file growing endlessly (logrotate)
**Break it**
```bash
mkdir -p /var/log/chatty
cat > /usr/local/bin/chatty.sh <<'EOF'
#!/bin/bash
exec >> /var/log/chatty/chatty.log 2>&1        # keep the log file open (like most daemons)
while true; do
  echo "$(date '+%F %T') INFO request id=$RANDOM processed in $((RANDOM % 500))ms"
  sleep 0.001
done
EOF
chmod +x /usr/local/bin/chatty.sh
printf '[Service]\nExecStart=/usr/local/bin/chatty.sh\n' > /etc/systemd/system/chatty.service
systemctl daemon-reload && systemctl start chatty
sleep 20; ls -lh /var/log/chatty/
```
**Symptoms:** `/var/log/chatty/chatty.log` grows non-stop (about 1 MB per minute here – real apps can write GBs per day); no rotated files; the disk will fill.
<details><summary>Diagnose & fix</summary>

```bash
ls -lh /var/log/chatty/; sleep 5; ls -lh /var/log/chatty/       # growing
lsof /var/log/chatty/chatty.log                                 # who writes it
ls /etc/logrotate.d/ | grep -i chatty                           # nothing → never rotated
```
**Attempt 1 (common mistake):** logrotate with the default `create` method and no reload:
```bash
cat > /etc/logrotate.d/chatty <<'EOF'
/var/log/chatty/*.log {
    hourly
    rotate 4
    maxsize 5M
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
EOF
logrotate -f /etc/logrotate.d/chatty; sleep 5; ls -lh /var/log/chatty/
# chatty.log is 0 bytes, chatty.log.1 KEEPS GROWING – the app still writes to the renamed inode!
```
**Fix:** the app must reopen the file (`postrotate` → HUP/reload/restart) or, if it can't, use `copytruncate`:
```bash
systemctl restart chatty        # first make the app write to chatty.log again
sed -i 's/notifempty/notifempty\n    copytruncate/' /etc/logrotate.d/chatty
logrotate -d /etc/logrotate.d/chatty 2>&1 | tail -5     # dry run
logrotate -f /etc/logrotate.d/chatty; sleep 5; ls -lh /var/log/chatty/
# chatty.log restarted small and grows; rotated copies stay fixed and get compressed
```
`copytruncate` works cleanly here because the app opened the file with `>>` (O_APPEND). An app that does **not** use append mode keeps writing at its old offset → a sparse file that looks huge. Also note `hourly` only works if logrotate runs hourly (the default `logrotate.timer` is daily – `systemctl edit logrotate.timer` → `OnCalendar=hourly`); `maxsize` is only checked when logrotate runs.
Also reduce the log volume at the source (log level INFO→WARN, sampling) and ship logs off the box (Fluent Bit).
```bash
systemctl stop chatty; rm -rf /var/log/chatty /etc/logrotate.d/chatty /usr/local/bin/chatty.sh /etc/systemd/system/chatty.service; systemctl daemon-reload
```
**Say:** "I check who writes it with `lsof` and whether logrotate covers it. The classic mistake is rotating with `create` but not telling the app to reopen – it keeps writing into the rotated file. I use a postrotate reload, or `copytruncate` if the app can't reopen, test with `logrotate -d`, and fix the log level and retention at the source."
</details>

---

## Scenario 20 – Service unreachable after a firewall change
> Never test `ufw enable` or a default-DROP policy on a remote server without console access – you can lock yourself out. Here we only touch one port.

**Break it**
```bash
nohup python3 -m http.server 8080 --directory /tmp >/dev/null 2>&1 &
sleep 1; curl -s -o /dev/null -w '%{http_code}\n' localhost:8080     # 200
# "hardening" change pushed by someone:
iptables -I INPUT -p tcp --dport 8080 -j DROP
curl -s -m 5 -o /dev/null -w '%{http_code}\n' localhost:8080; echo "exit=$?"
```
**Symptoms:** connection hangs then times out (`exit=28`, HTTP code `000`); the service itself is running and healthy.
<details><summary>Diagnose & fix</summary>

Walk the path bottom-up:
```bash
ss -ltnp 'sport = :8080'               # 1. app listening? (yes, 0.0.0.0:8080)
curl -s -m 3 localhost:8080            # 2. local test hangs → not the network outside
iptables -L INPUT -n -v --line-numbers # 3. DROP rule for dpt:8080 with increasing pkts counter
nft list ruleset | grep -n 8080        #    same rules in nftables view (Ubuntu 24.04 = iptables-nft)
ufw status verbose 2>/dev/null; firewall-cmd --list-all 2>/dev/null   # front-ends
```
Hang/timeout = packets **dropped** (firewall DROP, routing, security group). Immediate "Connection refused" = RST: nothing listening (or REJECT with tcp-reset). "No route to host" = ICMP unreachable (REJECT default / ARP failure).
```bash
iptables -D INPUT -p tcp --dport 8080 -j DROP        # or: iptables -D INPUT <line-number>
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080     # 200
pkill -f 'http.server 8080'
```
Also check: cloud security groups (OpenStack `openstack security group rule list`), host firewall on the **client** side, `ip r` (route), service bound to `127.0.0.1` only, persistent rules (`netfilter-persistent save`, `/etc/nftables.conf`, `firewall-cmd --permanent` + `--reload`).
Safe change practice: apply rules with an automatic rollback (`iptables-apply`, `netplan try`, or `at now + 5 min` job that restores the old rules), keep an existing SSH session open, have console/out-of-band access.

**Say:** "I check from inside out: is the app listening, does a local curl work, then the firewall counters to see which rule matches. A timeout means DROP, refused means nothing is listening. For changes on many edge servers I'd roll out with Ansible in small batches with an automatic rollback, so a bad rule can't take out the whole fleet."
</details>

---

## Scenario 21 – Service restart loop ("start request repeated too quickly")
**Break it**
```bash
cat > /etc/systemd/system/flappy.service <<'EOF'
[Unit]
Description=Flappy service
[Service]
ExecStart=/bin/bash -c 'echo "connecting to db..."; echo "FATAL: config /etc/flappy.conf missing"; exit 3'
Restart=always
RestartSec=200ms
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload; systemctl start flappy; sleep 5
systemctl status flappy --no-pager
```
**Symptoms:** `Active: failed (Result: start-limit-hit)`; journal: `Start request repeated too quickly.`
<details><summary>Diagnose & fix</summary>

```bash
journalctl -u flappy -n 30 --no-pager      # the REAL error is before the restarts: "FATAL: config ... missing", status=3
systemctl show flappy -p NRestarts,StartLimitBurst,StartLimitIntervalUSec
```
systemd allows by default 5 starts in 10 s (`StartLimitBurst`/`StartLimitIntervalSec` in `[Unit]`). After that it stops trying. Fix the cause, then clear the counter:
```bash
touch /etc/flappy.conf   # (in real life: create the config / fix the dependency)
systemctl reset-failed flappy
systemctl disable --now flappy; rm /etc/systemd/system/flappy.service; systemctl daemon-reload
```
**Say:** "start-limit-hit is only the symptom; I scroll up in `journalctl -u` to the first failure to see the real error and exit code, fix it, then `reset-failed`. `Restart=always` hides crashes, so I also alert on `NRestarts` or unit state."
</details>

---

## Scenario 22 – Network unreachable (missing route) in a network namespace
**Break it** (a mini "server" in its own network namespace, like a container or an OpenStack qrouter)
```bash
ip netns add app1
ip link add veth-h type veth peer name veth-a
ip link set veth-a netns app1
ip addr add 10.50.0.1/24 dev veth-h && ip link set veth-h up
ip netns exec app1 ip addr add 10.50.0.2/24 dev veth-a
ip netns exec app1 ip link set veth-a up
ip netns exec app1 ping -c1 -W1 8.8.8.8
```
**Symptoms:** `ping: connect: Network is unreachable`.
<details><summary>Diagnose & fix</summary>

```bash
ip netns exec app1 ip -br a          # veth-a UP with 10.50.0.2/24, but lo is DOWN
ip netns exec app1 ip r              # only 10.50.0.0/24 – NO default route
ip netns exec app1 ip route get 8.8.8.8   # RTNETLINK answers: Network is unreachable
```
"Network is unreachable" = no route in the routing table. ("No route to host" = route exists but next hop / host doesn't answer ARP or ICMP unreachable came back. Timeout = packets lost/dropped.)
```bash
ip netns exec app1 ip link set lo up
ip netns exec app1 ip route add default via 10.50.0.1
ip netns exec app1 ping -c1 -W1 10.50.0.1          # gateway reachable
# to reach the internet the host must also forward + NAT:
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A POSTROUTING -s 10.50.0.0/24 -j MASQUERADE
ip netns exec app1 ping -c1 -W2 8.8.8.8      # (if Docker is installed, its FORWARD policy DROP may also block this)
# cleanup
iptables -t nat -D POSTROUTING -s 10.50.0.0/24 -j MASQUERADE; ip netns del app1
```
**Say:** "I read the error text: 'Network is unreachable' means no route, so I check `ip r` and `ip route get`. Then gateway reachability, forwarding and NAT on the router. It's exactly how Docker and Neutron namespaces work."
</details>

---

## Scenario 23 – apt/dpkg lock held
**Break it** (simulate a long-running `unattended-upgrades`)
```bash
nohup python3 -c 'import fcntl, time
f = open("/var/lib/dpkg/lock-frontend", "w")
fcntl.lockf(f, fcntl.LOCK_EX)
time.sleep(600)' >/dev/null 2>&1 &
sleep 1; apt-get install -y tree
```
**Symptoms:** `E: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 1234 (python3)` and `Unable to acquire the dpkg frontend lock`.
<details><summary>Diagnose & fix</summary>

```bash
lsof /var/lib/dpkg/lock-frontend      # which PID holds it
ps -o pid,etime,cmd -p <PID>          # what is it, how long running
ps aux | grep -E "apt|dpkg|unattended" | grep -v grep
systemctl status unattended-upgrades apt-daily.service apt-daily-upgrade.service --no-pager 2>/dev/null | grep -E "●|Active"
```
Correct fix: **wait** for the real apt/dpkg/unattended-upgrades to finish (or stop it cleanly). Never just `rm` the lock files while a dpkg is running – you can corrupt the package database. If a dpkg was killed in the middle: `dpkg --configure -a` then `apt-get -f install`.
```bash
kill <PID>          # here it is our fake locker
apt-get install -y tree
```
In automation: `apt-get -o DPkg::Lock::Timeout=300 install ...` or Ansible `apt` module with `lock_timeout`.

**Say:** "That lock means another package manager is running – on fresh cloud VMs usually unattended-upgrades from cloud-init. I find the PID with lsof, let it finish, and in Ansible I set a lock timeout instead of deleting lock files."
</details>

---

## Verbal-only scenarios (common in interviews)

**Q: A server doesn't boot after a kernel update.**
Console/IPMI/OpenStack console log. If GRUB shows: pick the previous kernel under "Advanced options" → boots? Then the new kernel/initramfs is bad: `update-initramfs -u -k <ver>` (RHEL `dracut -f --kver <ver>`), check DKMS modules (NIC/storage drivers), set default kernel (`grub-set-default` / `grubby --set-default`). Kernel panic "VFS: Unable to mount root fs" = initramfs missing driver or wrong `root=`. Prevent: canary rollout, keep old kernels, reboot test in staging.

**Q: Kernel panic / server rebooted by itself. How do you find out why?**
`last -x reboot shutdown` (clean or not), `journalctl -b -1 -e` (end of previous boot – needs persistent journal), `/var/crash` (kdump), IPMI SEL / iLO logs for hardware (`ipmitool sel list`), MCE errors, `dmesg` from previous boot via netconsole/pstore (`/sys/fs/pstore`). Watchdog? OOM with `panic_on_oom`? Configure kdump for next time.

**Q: Packet loss / NIC errors on an edge server.**
`ip -s link show eth0` (errors, dropped, overruns), `ethtool -S eth0 | grep -iE 'err|drop|miss'`, `ethtool eth0` (speed/duplex negotiation), ring buffers `ethtool -g` (increase with `-G`), softirq CPU (`mpstat`, `/proc/softirqs`, irqbalance / RSS queues), `nstat -az | grep -i drop`, `ss -s`, cable/optics (`ethtool -m`), switch port errors. MTU mismatch: `ping -M do -s 1472 host` (fragmentation needed) – common with VXLAN/OVN overlays (MTU 1450 on OpenStack tenant networks).

**Q: Thousands of connections in TIME_WAIT / CLOSE_WAIT.**
TIME_WAIT is normal on the side that closes first (lasts 2×MSL, 60 s on Linux); a problem only when ephemeral ports run out for outgoing connections (`ss -s`, `net.ipv4.ip_local_port_range`, `tcp_tw_reuse=1`, connection pooling/keep-alive). **CLOSE_WAIT** = remote closed but **our application never called close()** → app bug (socket leak), grows with fd count.

**Q: Ephemeral port exhaustion on a proxy: "Cannot assign requested address".**
EADDRNOTAVAIL on `connect()`. Too many outgoing connections to the same dst ip:port. Fix: keep-alive/pooling, widen `ip_local_port_range`, `tcp_tw_reuse`, more source IPs, spread over more upstream IPs.

**Q: `rm -rf` deleted files by mistake / a disk is corrupted – what now?**
Stop writes immediately (remount ro) to avoid overwriting blocks; if a process still has the file open, copy it back from `/proc/<pid>/fd/<n>`; restore from backup/snapshot (LVM/Cinder/Ceph snapshot); `extundelete`/`testdisk` as last resort. Then: postmortem – backups tested? `--preserve-root`, safer scripts (`set -u`, `${var:?}` in `rm -rf "${dir:?}/"`).

**Q: SELinux is blocking my service (RHEL).**
`ausearch -m AVC -ts recent`, `sealert -a /var/log/audit/audit.log` (setroubleshoot), check `ls -Z`, `ps -eZ`. Fix with correct labels (`restorecon -Rv`, `semanage fcontext`), ports (`semanage port -a`), booleans (`setsebool -P`). `audit2allow` only as a reviewed last resort. Never disable SELinux in prod.

**Q: You suspect a server is compromised.**
Don't power off immediately (lose memory evidence) – isolate it from the network (security group / switch port), inform security team, preserve evidence (memory dump, disk snapshot). Look: `last`, `lastb`, `/var/log/auth.log`, unknown users/keys (`authorized_keys`), `ss -tanp` unusual outbound, `ps` + `ls -l /proc/*/exe` (deleted binaries), cron jobs, systemd units, `rpm -Va` / `debsums -c`, high CPU (crypto miner). Rebuild from a known-good image; rotate credentials.

**Q: The same issue happens on 500 servers. How do you work?**
Don't SSH into 500 boxes – use Prometheus/Grafana to see the scope and what they share (rack, kernel, region, recent deploy), Ansible ad-hoc commands to collect facts (`ansible all -m shell -a 'uptime' -f 50`), stop or roll back the rollout, fix on a canary, then roll out in batches (`serial:` in Ansible) with health checks between batches.

**Q: Disk latency is high but `%util` is only 40%.**
`%util` is misleading on SSD/NVMe/RAID (parallel). Look at `r_await`/`w_await`, `aqu-sz`, and whether it is one device. Check the backend (SAN/Ceph RBD latency, noisy neighbour on the hypervisor – `st` steal time, Cinder QoS limits), filesystem fragmentation, `sync`-heavy workload (`fsync` per write – `strace -e fsync`).

**Q: A process is stuck and `kill -9` doesn't work.**
It's in **D** state (waiting on I/O in the kernel – NFS, dead disk, FUSE) or a zombie (already dead). Check `ps -o stat,wchan`, `cat /proc/<pid>/stack`, `dmesg` for hung-task messages ("blocked for more than 120 seconds"). Fix the I/O source (NFS server, storage path); sometimes only a reboot clears it.

**Q: High `%sy` (system CPU) / high softirq on a busy web/edge server.**
Many syscalls or interrupts: `pidstat -u` (which process has %system), `perf top` (kernel functions), `strace -c -p` (syscall counts), `/proc/softirqs` (NET_RX on one CPU → configure RSS/RPS, irqbalance), conntrack table full (`dmesg: nf_conntrack: table full, dropping packet` → `net.netfilter.nf_conntrack_max`), too small socket buffers.

**Q: Memory "used" is 95% – is it a problem?**
Look at `available`, not `free`. If `buff/cache` is big and `available` is fine, it's page cache – healthy. Problem signs: `available` low, swap in/out (`vmstat si/so`), PSI memory pressure, OOM kills, increasing major page faults.

---

Next: [04 Interview Q&A](./04_Linux_Interview_QA.md) and [05 Cheat Sheet](./05_Linux_Cheat_Sheet.md).
