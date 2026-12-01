# Linux Learning Guide (Interview Focused – SRE / DevOps / Infra / NOC)

Read this top to bottom once, then use the other files:
[02 Labs](./02_Linux_Practice_Labs.md) · [03 Troubleshooting](./03_Linux_Troubleshooting_Scenarios.md) · [04 Q&A](./04_Linux_Interview_QA.md) · [05 Cheat Sheet](./05_Linux_Cheat_Sheet.md)

> All commands are for **Ubuntu 22.04 / 24.04**. Where RHEL / Rocky / Alma is different, you see **RHEL:**.
> Akamai runs a huge fleet of Linux edge servers. Interviewers like answers that show you think about **many servers at once** (automation, monitoring, safe changes) – connect answers to your OpenStack / Prometheus / Ansible experience.

---

## Table of contents
1. [Boot process](#1-boot-process)
2. [Kernel space vs user space, system calls](#2-kernel-space-vs-user-space-system-calls)
3. [Processes](#3-processes)
4. [Signals](#4-signals)
5. [Threads](#5-threads)
6. [systemd](#6-systemd)
7. [File system hierarchy](#7-file-system-hierarchy-fhs)
8. [Inodes and links](#8-inodes-hard-links-and-soft-links)
9. [Permissions](#9-permissions)
10. [Users, groups, sudo](#10-users-groups-sudo)
11. [Filesystems, mount, fstab](#11-filesystems-mount-fstab)
12. [LVM](#12-lvm)
13. [Disk space problems](#13-disk-space-problems)
14. [Memory](#14-memory)
15. [CPU and load average](#15-cpu-and-load-average)
16. [/proc and /sys](#16-proc-and-sys)
17. [Package management](#17-package-management)
18. [cron and systemd timers](#18-cron)
19. [Logs](#19-logs)
20. [Shell and bash scripting](#20-shell-and-bash-scripting)
21. [Text processing](#21-text-processing)
22. [SSH](#22-ssh)
23. [Networking basics](#23-networking-basics)
24. [Performance tools and methods](#24-performance-tools-and-methods)
25. [Kernel tuning: sysctl, ulimit, file descriptors](#25-kernel-tuning-sysctl-ulimit-file-descriptors)
26. [Containers under the hood](#26-containers-under-the-hood-namespaces--cgroups-v2)
27. [SELinux and AppArmor](#27-selinux-and-apparmor)
28. [Security hardening basics](#28-security-hardening-basics)

---

## 1. Boot process

```
 Power ON
    │
    ▼
┌──────────────────┐  POST (hardware self test), find boot device
│  BIOS  or  UEFI  │  BIOS: reads MBR (first 512 bytes of disk)
└────────┬─────────┘  UEFI: reads EFI System Partition (/boot/efi, FAT32) → shimx64.efi → grubx64.efi
         ▼
┌──────────────────┐  Shows menu, reads /boot/grub/grub.cfg (RHEL: /boot/grub2/grub.cfg or BLS entries)
│      GRUB2       │  Loads kernel (vmlinuz-x.y.z) + initramfs (initrd.img-x.y.z) into RAM
└────────┬─────────┘  Passes kernel command line: root=UUID=... ro quiet splash
         ▼
┌──────────────────┐  Decompresses itself, detects CPU/memory, starts drivers built into kernel,
│     KERNEL       │  mounts initramfs as a temporary root (/) and runs its /init
└────────┬─────────┘
         ▼
┌──────────────────┐  Small temporary root filesystem with the drivers/tools needed to find the
│    INITRAMFS     │  REAL root: storage/RAID/LVM/LUKS/NFS modules. Mounts real root, then
└────────┬─────────┘  switch_root → executes /sbin/init on the real root
         ▼
┌──────────────────┐  PID 1. Reads unit files, starts services in parallel based on dependencies,
│  systemd (PID 1) │  until the default target is reached
└────────┬─────────┘
         ▼
   default.target → multi-user.target (servers)  or  graphical.target (desktops)
         ▼
   getty / sshd → login prompt
```

| Stage | Key files / commands |
|---|---|
| UEFI | `efibootmgr -v` (boot entries), `/boot/efi/EFI/ubuntu/` |
| GRUB2 | `/etc/default/grub` → apply with `update-grub` (**RHEL:** `grub2-mkconfig -o /boot/grub2/grub.cfg` or `grubby`) |
| Kernel | `/boot/vmlinuz-*`, `uname -r`, `cat /proc/cmdline` |
| initramfs | `/boot/initrd.img-*`, rebuild: `update-initramfs -u` (**RHEL:** `dracut -f`) |
| systemd | `systemctl get-default`, `systemctl set-default multi-user.target` |
| Boot timing | `systemd-analyze`, `systemd-analyze blame`, `systemd-analyze critical-chain` |
| Boot logs | `journalctl -b` (this boot), `journalctl -b -1` (previous boot, needs persistent journal), `dmesg` |

**Old SysV runlevels vs systemd targets**

| Runlevel | systemd target | Meaning |
|---|---|---|
| 0 | `poweroff.target` | Shut down |
| 1 | `rescue.target` | Single user, root shell, minimal services |
| 2,3,4 | `multi-user.target` | Full multi-user, networking, no GUI |
| 5 | `graphical.target` | multi-user + GUI |
| 6 | `reboot.target` | Reboot |
| – | `emergency.target` | Even less than rescue: root fs mounted read-only, nothing else |

**Recovery tricks (verbal answer):** at the GRUB menu press `e`, add `systemd.unit=rescue.target` (or `emergency.target`, or `init=/bin/bash`) to the `linux` line, then `Ctrl+X`. For a forgotten root password: boot with `init=/bin/bash`, `mount -o remount,rw /`, `passwd`, (RHEL with SELinux: `touch /.autorelabel`), `exec /sbin/init` or reboot (`reboot -f` may be needed because systemd is not PID 1 here).

**Say:** "Firmware → bootloader → kernel + initramfs → switch_root → systemd as PID 1 → default target. If a server does not boot, I find which stage failed: no GRUB menu = firmware/disk; kernel panic 'unable to mount root' = initramfs/driver/root= parameter; drops to emergency shell = usually a bad /etc/fstab entry or fsck failure."

---

## 2. Kernel space vs user space, system calls

```
 ┌───────────────────── USER SPACE (ring 3) ─────────────────────┐
 │  bash   nginx   python   sshd   prometheus   your programs     │
 │            │  glibc (open(), read(), malloc(), printf())        │
 └────────────┼───────────────────────────────────────────────────┘
              │  SYSTEM CALL (syscall instruction → mode switch)
 ┌────────────▼──────────── KERNEL SPACE (ring 0) ───────────────┐
 │ process scheduler │ memory mgmt (VM, page cache) │ VFS → ext4/xfs │
 │ network stack (TCP/IP, netfilter) │ device drivers │ cgroups/ns   │
 └────────────────────────────┬──────────────────────────────────┘
                              ▼
                       HARDWARE (CPU, RAM, disk, NIC)
```

- **Kernel space**: full access to hardware and all memory. A bug here = kernel panic (whole machine).
- **User space**: restricted. A program can only touch its own virtual memory. To do anything "real" (open a file, send a packet, create a process) it must ask the kernel through a **system call**.
- Common syscalls: `open/openat`, `read`, `write`, `close`, `stat`, `fork/clone`, `execve`, `wait4`, `exit`, `mmap`, `brk`, `socket`, `connect`, `accept`, `bind`, `listen`, `kill`, `ioctl`.
- **glibc** wraps syscalls into C functions. `strace` shows the syscalls a program makes; `ltrace` shows library calls.
- In `top`, `%us` = time in user space, `%sy` = time in kernel space (syscalls, interrupts). High `%sy` often means too many syscalls, lock contention or network/interrupt load.

```bash
strace -c ls /           # summary: which syscalls, how many, how long
strace -f -e trace=openat,execve bash -c 'cat /etc/hostname'
```

---

## 3. Processes

A **process** = a running program: its own virtual memory, PID, open file descriptors, environment, credentials (UID/GID), current directory, and at least one thread.

### fork + exec + wait (how every command starts)
```
 bash (PID 100)
   │ fork()/clone()   → creates a copy (child PID 200); memory is shared copy-on-write
   ├──────────────► child (PID 200, still "bash")
   │                    │ execve("/usr/bin/ls", ...)  → replaces the program image with ls
   │                    │ ls runs ... exit(0)
   │                    ▼
   │                 becomes ZOMBIE until parent collects exit status
   │ wait4()/waitpid() ◄─ parent reaps the child, gets exit code → $?
   ▼
 prints next prompt
```

### Process states (the `STAT` column in `ps`, `S` column in `top`)
| Code | State | Meaning |
|---|---|---|
| `R` | Running / runnable | On CPU or waiting in run queue |
| `S` | Interruptible sleep | Waiting for an event (network, timer, input). Most processes. Can be woken by signals |
| `D` | Uninterruptible sleep | Waiting on I/O inside kernel (disk, NFS). **Cannot be killed, even with -9**, until I/O returns. Counts in load average |
| `Z` | Zombie | Finished, but parent has not called `wait()` yet. Uses only a PID table slot |
| `T` | Stopped | Stopped by SIGSTOP / SIGTSTP (Ctrl+Z) |
| `t` | Tracing stop | Stopped by debugger (ptrace / strace) |
| `I` | Idle | Idle kernel thread (newer kernels) |
| `X` | Dead | Should never be seen |

Extra characters in `ps aux` STAT: `s` session leader, `<` high priority, `N` low priority (niced), `l` multi-threaded, `+` foreground process group.

### Zombies and orphans
- **Zombie**: child exited, parent did not reap it. You **cannot kill a zombie** (it is already dead). Fix the **parent**: send it `SIGCHLD`, or restart/kill the parent → the zombie is re-parented to PID 1, which reaps it. A few zombies are harmless; thousands can exhaust PIDs (`kernel.pid_max`).
- **Orphan**: parent died while the child is still running. The child is adopted by PID 1 (or by a "subreaper", e.g. `systemd --user`). Orphans are normal (daemons do this on purpose).

```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'      # list zombies with their parent PID
ps -o ppid= -p <zombie_pid>                      # find the parent
pstree -p                                        # tree view (package psmisc)
```

### PID 1
- First user-space process (systemd on modern distros). Parent of all orphans, must reap zombies.
- Kernel does not deliver signals to PID 1 unless PID 1 installed a handler → `kill -9 1` does nothing. If PID 1 dies → kernel panic.
- In containers your app is often PID 1 → it may not reap zombies or handle SIGTERM. Use `tini` / `docker run --init` / `dumb-init`.

### Priority: nice and renice
- Nice value: **-20 (highest priority) to 19 (lowest)**. Default 0. Only root can set negative values or decrease nice.
- `PR` in top = kernel priority (for normal tasks `PR = 20 + NI`).

```bash
nice -n 10 tar czf /backup.tgz /data      # start with lower priority
renice -n 5 -p 1234                       # change running process
renice -n 5 -u alice                      # all processes of user alice
ionice -c3 -p 1234                        # I/O priority: idle class
chrt -p 1234                              # real-time scheduling policy
```

### Useful process commands
```bash
ps aux                       # BSD style: USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND
ps -ef                       # System V style, shows PPID
ps -eo pid,ppid,user,stat,%cpu,%mem,rss,etime,cmd --sort=-%cpu | head
ps -eLf                      # show threads (LWP column)
pgrep -a nginx; pkill -HUP nginx
pidof sshd
top / htop                   # interactive; in top press P (cpu), M (mem), 1 (per-cpu), H (threads), c (full cmd)
jobs; bg; fg; Ctrl+Z; nohup cmd &; disown
```
`VSZ` = virtual size (everything mapped, not all real). `RSS` = resident memory actually in RAM (includes shared libraries).

---

## 4. Signals

A signal is a small asynchronous notification sent to a process. Numbers below are for Linux x86/ARM (the common ones are the same everywhere).

| # | Name | Default action | Typical use |
|---|---|---|---|
| 1 | `SIGHUP` | Terminate | Terminal closed. Daemons use it as "reload config" (nginx, rsyslog, sshd) |
| 2 | `SIGINT` | Terminate | Ctrl+C |
| 3 | `SIGQUIT` | Core dump | Ctrl+\\ |
| 9 | `SIGKILL` | Terminate | Force kill. **Cannot be caught, blocked or ignored** |
| 11 | `SIGSEGV` | Core dump | Invalid memory access (segfault) |
| 13 | `SIGPIPE` | Terminate | Writing to a pipe/socket with no reader |
| 15 | `SIGTERM` | Terminate | Polite stop request. **Default of `kill`**. Can be caught → app cleans up |
| 17 | `SIGCHLD` | Ignore | Child stopped or exited |
| 18 | `SIGCONT` | Continue | Resume stopped process (`bg`/`fg`) |
| 19 | `SIGSTOP` | Stop | Pause. Cannot be caught |
| 20 | `SIGTSTP` | Stop | Ctrl+Z (can be caught) |
| 10 / 12 | `SIGUSR1` / `SIGUSR2` | Terminate | App-defined (e.g. reopen logs, dump stats) |

```bash
kill -l                  # list all signals
kill 1234                # = kill -15 / kill -TERM
kill -9 1234             # last resort
kill -HUP $(pidof rsyslogd)
systemctl kill -s SIGUSR1 myapp.service
```

**kill -15 vs kill -9:** SIGTERM lets the process close files, flush buffers, remove PID/lock files, finish requests. SIGKILL is done by the kernel immediately – no cleanup, possible corrupted data, leftover lock files, child processes may become orphans. Always TERM first, wait, then KILL. systemd does exactly this on `systemctl stop` (SIGTERM, wait `TimeoutStopSec` = 90 s by default, then SIGKILL).

**Exit code after a signal** = 128 + signal number: 130 = SIGINT (Ctrl+C), 137 = SIGKILL (often OOM killer), 143 = SIGTERM.

---

## 5. Threads

| | Process | Thread |
|---|---|---|
| Memory | Own virtual address space | Shares address space with other threads of the same process |
| Files, cwd, signals handlers | Own | Shared |
| Stack, registers, thread ID | Own | Own |
| Creation cost | Higher (fork, even with copy-on-write) | Lower |
| Crash | Only that process dies | One bad thread can crash the whole process |
| Communication | IPC (pipes, sockets, shared memory) | Directly via shared memory (needs locks) |

In Linux both are **tasks** created by `clone()` with different sharing flags. Each thread has its own TID; the PID of the process = TID of the main thread (TGID).

```bash
ps -eLf | grep nginx          # LWP column = thread ID, NLWP = thread count
ps -o nlwp= -p <pid>          # number of threads
ls /proc/<pid>/task/           # one directory per thread
top -H -p <pid>               # per-thread CPU
```

---

## 6. systemd

systemd = PID 1 + service manager + logging (journald) + more (timers, logind, resolved, networkd, timesyncd).

### Unit types
| Type | Example | Purpose |
|---|---|---|
| `.service` | `nginx.service` | A daemon or one-shot job |
| `.socket` | `ssh.socket` | Socket activation (start service on first connection) |
| `.timer` | `logrotate.timer` | Scheduled activation (cron replacement) |
| `.target` | `multi-user.target` | Group of units (like runlevel) |
| `.mount` / `.automount` | `home.mount` | Mount points (generated from /etc/fstab too) |
| `.path` | – | Start unit when a file/dir changes |
| `.slice` / `.scope` | `system.slice` | cgroup hierarchy for resource control |

Unit file locations (highest priority first): `/etc/systemd/system/` (admin) → `/run/systemd/system/` (runtime) → `/lib/systemd/system/` = `/usr/lib/systemd/system/` (packages). Never edit package files; use `systemctl edit nginx` (creates a drop-in `/etc/systemd/system/nginx.service.d/override.conf`).

### systemctl
```bash
systemctl status nginx            # state, main PID, cgroup, last log lines
systemctl start|stop|restart|reload nginx
systemctl enable --now nginx      # start at boot + start now
systemctl disable nginx; systemctl mask nginx   # mask = cannot be started at all (link to /dev/null)
systemctl is-active nginx; systemctl is-enabled nginx; systemctl is-failed nginx
systemctl list-units --type=service --state=failed
systemctl --failed
systemctl list-unit-files --state=enabled
systemctl cat nginx               # show unit file + drop-ins
systemctl show nginx -p MainPID,Restart,LimitNOFILE
systemctl list-dependencies multi-user.target
systemctl daemon-reload           # REQUIRED after editing unit files
systemctl reset-failed            # clear failed state / start-limit counter
```

### journalctl
```bash
journalctl -u nginx -f                    # follow one unit
journalctl -u nginx --since "1 hour ago" --until "10 min ago"
journalctl -b -p err                      # this boot, priority err and worse (0-3)
journalctl -k                             # kernel messages (like dmesg)
journalctl -b -1                          # previous boot (needs persistent journal)
journalctl _PID=1234;  journalctl -t sshd    # by PID / by syslog identifier
journalctl -o json-pretty -n 5
journalctl --disk-usage; journalctl --vacuum-size=500M; journalctl --vacuum-time=7d
```
Journal is persistent if `/var/log/journal/` exists (`Storage=auto` in `/etc/systemd/journald.conf`), otherwise it lives in `/run/log/journal` and is lost at reboot.

### Writing a unit file
`/etc/systemd/system/myapp.service`
```ini
[Unit]
Description=My demo app
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
Environment=APP_ENV=prod
EnvironmentFile=-/etc/default/myapp
ExecStart=/opt/myapp/bin/server --port 8080
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
MemoryMax=512M
# Hardening (optional)
NoNewPrivileges=true
ProtectSystem=full
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```
```bash
systemctl daemon-reload && systemctl enable --now myapp
systemd-analyze verify /etc/systemd/system/myapp.service   # lint the unit
```

| `Type=` | When the service is considered "started" |
|---|---|
| `simple` (default) | Immediately after fork |
| `exec` | After `execve()` of the binary succeeded |
| `forking` | When the parent process exits (classic daemons; use `PIDFile=`) |
| `oneshot` | When the process exits (scripts; often with `RemainAfterExit=yes`) |
| `notify` | When the app sends `READY=1` via sd_notify |

Important: `ExecStart` needs an **absolute path** (or a program found in systemd's fixed search path); there is **no shell** – pipes, `>`, `&&`, `$(...)` do not work unless you use `ExecStart=/bin/bash -c '...'`. A service does **not** read `/etc/profile` or `~/.bashrc` and does **not** use `/etc/security/limits.conf` – use `Environment=` and `LimitNOFILE=`.

Common failure codes in `systemctl status`: `status=203/EXEC` (binary missing / not executable / bad shebang), `status=217/USER` (User= does not exist), `status=200/CHDIR` (WorkingDirectory missing), `code=killed, signal=KILL` + `Result: oom-kill`.

### systemd timers
`/etc/systemd/system/backup.service`
```ini
[Unit]
Description=Nightly backup
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```
`/etc/systemd/system/backup.timer`
```ini
[Unit]
Description=Run backup daily at 02:00
[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=300
[Install]
WantedBy=timers.target
```
```bash
systemctl daemon-reload && systemctl enable --now backup.timer
systemctl list-timers
systemd-analyze calendar "Mon..Fri *-*-* 09:00"   # test a calendar expression
```
Timers vs cron: logs in journal, `Persistent=true` catches up missed runs, random delay avoids a whole fleet hitting the same backend at 02:00, dependencies and resource limits, `systemctl start backup.service` to test now.

---

## 7. File system hierarchy (FHS)

| Path | Contents |
|---|---|
| `/` | Root of everything |
| `/bin`, `/sbin`, `/lib` | On modern Ubuntu/RHEL these are **symlinks** to `/usr/bin`, `/usr/sbin`, `/usr/lib` ("usr merge") |
| `/usr` | Installed software, libraries, docs (read-only in theory) |
| `/usr/local` | Software installed manually by the admin |
| `/etc` | System configuration (text files) |
| `/var` | Variable data: `/var/log`, `/var/lib` (DBs, docker, apt state), `/var/spool` (cron, mail), `/var/cache` |
| `/tmp` | Temporary files, sticky bit, may be tmpfs, cleaned at boot |
| `/home`, `/root` | User homes; root's home |
| `/boot` | Kernel, initramfs, GRUB files |
| `/dev` | Device files (`/dev/sda`, `/dev/null`, `/dev/zero`, `/dev/urandom`) – devtmpfs |
| `/proc` | Virtual FS: processes and kernel info |
| `/sys` | Virtual FS: devices, drivers, kernel objects |
| `/run` | Runtime data since boot (PID files, sockets) – tmpfs |
| `/opt` | Optional / third-party apps |
| `/mnt`, `/media` | Temporary / removable mounts |
| `/srv` | Data served by this system (web, ftp) |

File types in `ls -l` first character: `-` regular, `d` directory, `l` symlink, `c` character device, `b` block device, `s` socket, `p` named pipe (FIFO).

---

## 8. Inodes, hard links and soft links

An **inode** is the on-disk data structure that describes a file. It stores: file type, permissions, owner UID/GID, size, timestamps (atime, mtime, ctime; birth time on newer FS), **link count**, and pointers to data blocks (ext4 uses extents).
It does **NOT** store the **file name**. The name lives in the **directory**, which is just a table `name → inode number`.

```
 Directory /home/alice            Inode 523411                    Data blocks
 ┌───────────────┬────────┐      ┌───────────────────────┐       ┌────────────┐
 │ notes.txt     │ 523411 │ ───► │ type=file perms=0644   │ ────► │ "hello..." │
 │ hard.txt      │ 523411 │ ───► │ uid=1000 size=6        │       └────────────┘
 │ soft.txt      │ 523499 │ ─┐   │ links=2  mtime=...     │
 └───────────────┴────────┘  │   └───────────────────────┘
                             └─► Inode 523499 (type=symlink, content = "notes.txt")
```

```bash
ls -li                 # first column = inode number
stat file              # all inode fields
df -i                  # inode usage per filesystem
find / -inum 523411    # find all names of an inode (same FS)
```

| | Hard link | Soft (symbolic) link |
|---|---|---|
| Command | `ln target link` | `ln -s target link` |
| What it is | Another name (directory entry) for the **same inode** | A **separate small file** whose content is a path |
| Inode number | Same as target | Different |
| Across filesystems | **No** | Yes |
| Link to directories | No (not allowed for users) | Yes |
| If original is deleted | Data still exists (link count > 0) | Link becomes **dangling** (broken) |
| Permissions shown | Real file permissions | `lrwxrwxrwx` (target's permissions are used) |

A file's data is freed only when **link count = 0 AND no process has it open**. That is why deleting a big log that a process still writes to does not free space (see [section 13](#13-disk-space-problems)).

Timestamps: **atime** = last read, **mtime** = content changed, **ctime** = inode changed (perms, owner, link count, or content). You cannot set ctime manually. `relatime` (default mount option) updates atime only if older than mtime or older than 24 h.

---

## 9. Permissions

```
 -rwxr-x---  1 alice devs 1024 Jan 1 10:00 script.sh
 │└┬┘└┬┘└┬┘
 │ │  │  └── others: ---  = 0
 │ │  └───── group:  r-x  = 4+0+1 = 5
 │ └──────── user:   rwx  = 4+2+1 = 7      → octal 750
 └────────── file type
```

| | On a file | On a directory |
|---|---|---|
| `r` (4) | Read content | List names (`ls`) |
| `w` (2) | Modify content | Create / delete / rename entries **in** it (needs `x` too) |
| `x` (1) | Execute | Enter / traverse (`cd`, access files by path) |

Key fact: **deleting a file needs `w`+`x` on the directory, not on the file.** To reach `/a/b/c/file` you need `x` on every directory in the path.

```bash
chmod 750 script.sh;  chmod u+x,g-w,o= file;  chmod -R g+rX dir   # X = x only on dirs (and files already executable)
chown alice:devs file;  chown -R alice: /data;  chgrp devs file
```

### umask
Removes bits from the default creation mode. Files start from 666, directories from 777.

| umask | New file | New dir |
|---|---|---|
| `022` (root / typical) | 644 `rw-r--r--` | 755 `rwxr-xr-x` |
| `002` (Ubuntu users with private group) | 664 | 775 |
| `027` (hardened) | 640 | 750 |
| `077` | 600 | 700 |

`umask` shows current value; set in shell or `/etc/login.defs`, `UMask=` in systemd units.

### Special bits
| Bit | Octal | On a file | On a directory | `ls` shows |
|---|---|---|---|---|
| **SUID** | 4000 | Runs with the **file owner's** UID (e.g. `/usr/bin/passwd` runs as root) | (no effect on Linux) | `-rwsr-xr-x` (`S` if no x) |
| **SGID** | 2000 | Runs with the file's group | New files inherit the **directory's group** (shared team dirs) | `drwxrwsr-x` |
| **Sticky** | 1000 | (ignored) | Only the file owner (or dir owner/root) can delete/rename files (`/tmp` = 1777) | `drwxrwxrwt` (`T` if no x) |

```bash
chmod 4755 /usr/local/bin/tool;  chmod u+s file
chmod 2775 /srv/team;            chmod g+s dir
chmod 1777 /shared;              chmod +t dir
find / -xdev -perm -4000 -type f 2>/dev/null     # audit SUID files (security!)
```
SUID is ignored on scripts (security) and on filesystems mounted `nosuid`.

### ACLs (finer control than user/group/other)
```bash
setfacl -m u:bob:rw file          # give bob rw
setfacl -m g:ops:rx dir
setfacl -d -m g:ops:rwX dir       # default ACL: inherited by new files in dir
getfacl file
setfacl -x u:bob file; setfacl -b file    # remove one / all
ls -l   # a "+" after permissions (-rw-rw-r--+) means ACLs exist
```
The ACL **mask** limits the maximum effective permission for named users/groups and the group owner.

### File attributes (chattr)
```bash
chattr +i /etc/resolv.conf   # immutable: nobody, not even root, can modify/delete/rename until -i
chattr +a /var/log/app.log   # append-only
lsattr /etc/resolv.conf
```
Classic interview trap: "root gets `Operation not permitted` when deleting a file" → check `lsattr` for `i`.

### Capabilities
Root power split into pieces: `getcap /usr/bin/ping` → `cap_net_raw=ep`. `setcap cap_net_bind_service=+ep /opt/app/bin/server` lets a non-root binary bind port < 1024. In systemd: `AmbientCapabilities=CAP_NET_BIND_SERVICE`.

---

## 10. Users, groups, sudo

`/etc/passwd` (world-readable):
```
alice:x:1001:1001:Alice Smith,,,:/home/alice:/bin/bash
 name │  UID  GID      GECOS        home       login shell
      └ x = password is in /etc/shadow
```
`/etc/shadow` (root only, mode 640 root:shadow on Ubuntu / 000 on RHEL):
```
alice:$y$j9T$...hash...:19700:0:99999:7:::
 name │ hash          │ last change (days since 1970-01-01) │ min │ max │ warn │ inactive │ expire │ reserved
```
Hash prefix: `$1$` MD5 (old), `$5$` SHA-256, `$6$` SHA-512, `$y$` yescrypt (Ubuntu 22.04+ / RHEL 9 default). `!` or `*` at start = locked / no password login.

`/etc/group`: `devs:x:1002:alice,bob` · `/etc/gshadow` – group passwords.

UID ranges: 0 = root; 1–999 system accounts; 1000+ normal users (from `/etc/login.defs`).

```bash
useradd -m -s /bin/bash -G sudo alice    # Ubuntu also has interactive `adduser`
passwd alice;  chage -l alice;  chage -M 90 alice     # password aging
usermod -aG docker alice      # -a is IMPORTANT, without it you REPLACE all supplementary groups
usermod -L alice / -U alice   # lock / unlock;  usermod -s /usr/sbin/nologin svc
userdel -r alice;  groupadd ops;  gpasswd -d alice ops
id alice;  groups alice;  getent passwd alice;  who;  w;  last;  lastb
su - alice                    # full login shell as alice;  sudo -i  /  sudo -u alice cmd
```
New group membership needs a new login (or `newgrp`).

**sudo**: rules in `/etc/sudoers` and `/etc/sudoers.d/*`. **Always edit with `visudo`** (syntax check – a broken sudoers file locks everyone out of sudo).
```
%sudo   ALL=(ALL:ALL) ALL                       # Ubuntu admin group   (RHEL: %wheel)
deploy  ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp
```
`sudo -l` lists what you may run. Logs: `/var/log/auth.log` (**RHEL:** `/var/log/secure`) or `journalctl _COMM=sudo`.

---

## 11. Filesystems, mount, fstab

| | ext4 | XFS |
|---|---|---|
| Default on | Ubuntu, Debian | RHEL / Rocky / Alma |
| Grow | Online (`resize2fs`) | Online (`xfs_growfs <mountpoint>`) |
| Shrink | Yes, **offline** only | **No** – never |
| Inodes | Fixed number at `mkfs` time → can run out | Allocated dynamically → inode exhaustion is rare |
| Check / repair | `fsck.ext4` / `e2fsck` (unmounted) | `xfs_repair` (unmounted) |
| Strengths | Simple, reliable, good general use | Large files, parallel I/O, very big filesystems |

Others: **tmpfs** (RAM), **btrfs** (snapshots, CoW), **overlayfs** (container image layers), **NFS** (network), **vfat** (EFI partition).

```bash
lsblk -f                     # disks, partitions, FS type, UUID, mount points
blkid                        # UUIDs and types
df -hT;  df -i               # space and inode usage
findmnt;  findmnt /var       # mount tree
mkfs.ext4 /dev/sdb1;  mkfs.xfs /dev/sdb1
mount /dev/sdb1 /data;  mount -o remount,ro /data;  umount /data
umount -l /data              # lazy unmount (detach now, clean when not busy)
fuser -vm /data;  lsof +f -- /data      # who keeps the mount busy ("target is busy")
```

### /etc/fstab
```
# <device>                                  <mountpoint> <type> <options>          <dump> <pass>
UUID=3b5c...e1  /           ext4   errors=remount-ro  0  1
UUID=8a1f...22  /data       xfs    defaults,noatime   0  2
/swap.img       none        swap   sw                 0  0
nfs01:/export   /mnt/nfs    nfs    defaults,_netdev,nofail  0  0
```
- Use **UUID=** or **LABEL=**, not `/dev/sdb1` (device names can change between boots).
- `pass`: 1 = root fsck first, 2 = others, 0 = no fsck (XFS uses 0 – fsck does nothing for it).
- `nofail` = do not fail boot if device is missing. `_netdev` = network FS, wait for network. `x-systemd.automount` = mount on first access.
- **A wrong line can drop the server into emergency mode at boot.** Always test before reboot:

```bash
findmnt --verify            # check syntax / devices / FS types of /etc/fstab
mount -a                    # try to mount everything not yet mounted – errors show now, not at boot
systemctl daemon-reload     # systemd generates .mount units from fstab
```
Useful options: `ro`, `rw`, `noexec` (cannot execute binaries), `nosuid`, `nodev`, `noatime`, `defaults` (= rw,suid,dev,exec,auto,nouser,async).

---

## 12. LVM

```
  Physical disks / partitions      /dev/sdb        /dev/sdc
             │ pvcreate               │               │
             ▼                        ▼               ▼
  Physical Volumes (PV)            [ PV ]          [ PV ]
             │ vgcreate               └──────┬────────┘
             ▼                               ▼
  Volume Group (VG)                [        vg_data  (pool of extents)   ]
             │ lvcreate                 │              │
             ▼                          ▼              ▼
  Logical Volumes (LV)            /dev/vg_data/lv_app  /dev/vg_data/lv_logs
             │ mkfs + mount             │              │
             ▼                          ▼              ▼
  Filesystems                        /app (xfs)      /var/log (ext4)
```

```bash
pvs; vgs; lvs;  pvdisplay; vgdisplay; lvdisplay
pvcreate /dev/sdb /dev/sdc
vgcreate vg_data /dev/sdb /dev/sdc
lvcreate -n lv_app -L 10G vg_data;   lvcreate -n lv_logs -l 100%FREE vg_data
mkfs.xfs /dev/vg_data/lv_app

# EXTEND (the most asked task)
vgextend vg_data /dev/sdd                    # 1. add a disk to the VG if VG has no free space
lvextend -r -L +5G /dev/vg_data/lv_app       # 2. grow LV AND filesystem (-r = --resizefs)
#   or in two steps:
lvextend -L +5G /dev/vg_data/lv_app
xfs_growfs /app                              #   XFS: give mount point
resize2fs /dev/vg_data/lv_logs               #   ext4: give device
```
Also: snapshots (`lvcreate -s -L 1G -n snap /dev/vg_data/lv_app`), `pvmove` to migrate data off a disk online, `vgreduce` to remove a disk. LV device names also appear as `/dev/mapper/vg_data-lv_app`.

Growing a cloud disk (e.g. OpenStack Cinder volume resized): `growpart /dev/vda 1` (package cloud-guest-utils) → `pvresize /dev/vda1` (if LVM) → `lvextend -r ...` or `resize2fs`/`xfs_growfs`.

---

## 13. Disk space problems

Three different problems give "No space left on device" (ENOSPC):

| Problem | How you see it | Fix |
|---|---|---|
| **Blocks full** | `df -h` shows 100% | Find big files (`du`, `find -size`), clean/rotate/compress, extend LV |
| **Inodes full** | `df -h` has free space but `df -i` shows **IUse% 100%** | Find dirs with millions of small files (sessions, cache, mail queue), delete them; ext4 inode count is fixed – reformat with more inodes (`mkfs.ext4 -i`/`-N`) or move data |
| **Deleted but still open** | `df` says full, `du` says much less | `lsof +L1` (or `lsof \| grep deleted`) → restart/reload that process, or truncate via `/proc/<pid>/fd/<n>` |

Also: ext4 reserves **5% of blocks for root** by default (`tune2fs -l /dev/sda1 | grep -i reserved`; change with `tune2fs -m 1`). So users get "disk full" while root can still write.

```bash
df -hT; df -i
du -xh --max-depth=1 / 2>/dev/null | sort -h          # -x = stay on this filesystem
du -sh /var/log/* | sort -h | tail
find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null
find /var -xdev -type f -mtime +30 -name "*.log" -delete    # careful!
lsof +L1                                              # open files with link count 0 (deleted)
: > /proc/<pid>/fd/<fd>                               # truncate a deleted-but-open file to 0
journalctl --vacuum-size=200M; apt-get clean; docker system prune
# inode hunt: count files per directory
find / -xdev -type f 2>/dev/null | cut -d/ -f2-3 | sort | uniq -c | sort -rn | head
```

**Why `rm` on an open file does not free space:** `rm` only removes the directory entry (`unlink`). The inode and blocks are freed when the link count is 0 **and** the last open file descriptor is closed. The correct way to empty an active log is `truncate -s 0 file` or `: > file` (not `rm`), or configure logrotate with `copytruncate` / a `postrotate` reload.

---

## 14. Memory

```
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       2.1Gi       1.2Gi       120Mi       4.4Gi       5.3Gi
Swap:          2.0Gi       0.0Ki       2.0Gi
```
| Column | Meaning |
|---|---|
| `used` | Memory used by processes (and kernel), not including buff/cache |
| `free` | Completely unused RAM. **Low "free" is normal and good** – Linux uses RAM for cache |
| `buff/cache` | **Buffers** (block device metadata) + **page cache** (file contents read/written) + reclaimable slab |
| `available` | Estimate of memory available for new apps **without swapping** (free + reclaimable cache). **This is the number to alert on** |
| `shared` | tmpfs / shared memory |

- **Page cache**: when you read a file, its pages stay in RAM; next read is fast. Dirty pages (written but not yet on disk) are flushed by kernel writeback (`vm.dirty_ratio`, `vm.dirty_background_ratio`; `sync` forces it).
- `echo 3 > /proc/sys/vm/drop_caches` drops clean caches – only for testing, never as a "fix".
- **Swap**: disk area used when RAM is short. Some swap use is fine; **continuous swap-in/out (`si`/`so` in `vmstat`) = memory pressure → slow**. `vm.swappiness` (default 60) = how willing the kernel is to swap vs drop cache. `swapon --show`.
- **Virtual memory & overcommit**: `malloc` reserves address space; real RAM is used only when pages are touched. Linux allows overcommit (`vm.overcommit_memory` 0 = heuristic default, 1 = always, 2 = strict).
- **OOM killer**: when RAM + swap are exhausted and nothing can be reclaimed, the kernel kills the process with the highest `oom_score` (mostly by memory size, adjusted by `oom_score_adj` -1000..1000; -1000 = never kill). Look for it:

```bash
journalctl -k | grep -iE "out of memory|oom-kill|killed process"
dmesg -T | grep -i oom
cat /proc/<pid>/oom_score; echo -1000 > /proc/<pid>/oom_score_adj
```
With **cgroup limits** (systemd `MemoryMax=`, containers/K8s limits), the OOM kill happens inside the cgroup ("Memory cgroup out of memory") even if the host has free RAM → exit code 137.

Memory tools: `free -h`, `vmstat 1`, `cat /proc/meminfo` (MemAvailable, Dirty, Slab, HugePages), `top` (sort `M`), `ps aux --sort=-rss | head`, `smem`, `pmap -x <pid>`, `slabtop`.

**Memory leak pattern:** RSS of one process grows steadily over hours/days (Prometheus: `process_resident_memory_bytes` or `container_memory_working_set_bytes` rising like a ramp), until OOM kill and restart → "saw-tooth" graph.

---

## 15. CPU and load average

```
$ uptime
 10:15:01 up 12 days,  3:02,  2 users,  load average: 3.50, 2.10, 1.05
                                                        1 min  5 min  15 min
```
- **Load average** = exponentially-damped moving average of the number of tasks that are **runnable (R)** + in **uninterruptible sleep (D)**, over 1, 5 and 15 minutes.
- Compare with number of CPUs (`nproc`): load 4 on 4 CPUs ≈ fully busy; load 16 on 4 CPUs = tasks waiting.
- Trend: 1-min > 15-min → load is rising; 1-min < 15-min → it is going down.
- **Linux special:** because D-state is included, **high load with idle CPU** usually means tasks stuck on **I/O** (slow disk, NFS hang, storage problem). Check `vmstat 1` column `b`, `top` `wa`, `ps -eo stat,pid,cmd | grep '^D'`.

**CPU time breakdown** (`top` line `%Cpu(s)` / `mpstat`):

| Field | Meaning | High value suggests |
|---|---|---|
| `us` | User code | App is busy (profile it) |
| `sy` | Kernel | Many syscalls, context switches, network |
| `ni` | Niced user processes | Batch jobs |
| `id` | Idle | – |
| `wa` | I/O wait – idle while waiting for disk | Disk bottleneck |
| `hi` / `si` | Hardware / software interrupts | Network-heavy (packets), see `/proc/interrupts`, `/proc/softirqs` |
| `st` | **Steal** – hypervisor gave our vCPU to another VM | Noisy neighbour / overcommitted hypervisor (relevant to OpenStack!) |

Other: **context switches** (`cs` in vmstat; `pidstat -w`), **run queue** (`r` in vmstat > nproc = CPU saturation), CPU throttling in cgroups (`cpu.stat` → `nr_throttled`).

---

## 16. /proc and /sys

`/proc` and `/sys` are **virtual filesystems** – nothing is on disk; the kernel generates content when you read.

| Path | What |
|---|---|
| `/proc/<pid>/cmdline` | Command line (NUL-separated: `tr '\0' ' ' < /proc/1/cmdline`) |
| `/proc/<pid>/environ` | Environment at start |
| `/proc/<pid>/status` | State, PPid, threads, VmRSS, UID |
| `/proc/<pid>/fd/` | Open file descriptors (symlinks) – `ls -l /proc/<pid>/fd \| wc -l` |
| `/proc/<pid>/limits` | Effective ulimits (check "Max open files" of a running service!) |
| `/proc/<pid>/cwd`, `exe`, `maps`, `io`, `stack` | Working dir, binary, memory maps, I/O counters, kernel stack |
| `/proc/cpuinfo`, `/proc/meminfo` | CPU and memory details |
| `/proc/loadavg` | `0.50 0.40 0.30 2/345 12345` – load, running/total tasks, last PID |
| `/proc/mounts`, `/proc/partitions`, `/proc/net/dev`, `/proc/net/tcp` | Mounts, disks, NIC counters, sockets |
| `/proc/sys/` | Tunable kernel parameters (= `sysctl`) |
| `/proc/pressure/{cpu,memory,io}` | PSI – how long tasks were stalled (great modern metric) |
| `/sys/class/net/eth0/` | NIC: `operstate`, `speed`, `statistics/rx_errors` |
| `/sys/block/sda/queue/scheduler` | I/O scheduler |
| `/sys/fs/cgroup/` | cgroup v2 hierarchy |

Prometheus **node_exporter** reads mostly these files – that is where `node_load1`, `node_memory_MemAvailable_bytes`, `node_filesystem_avail_bytes` come from.

---

## 17. Package management

| Task | Ubuntu / Debian | RHEL / Rocky |
|---|---|---|
| Refresh index | `apt update` | `dnf makecache` (automatic) |
| Install | `apt install -y nginx` | `dnf install -y nginx` |
| Remove | `apt remove nginx` / `apt purge nginx` (also config) | `dnf remove nginx` |
| Upgrade all | `apt upgrade` / `apt full-upgrade` | `dnf upgrade` |
| Search | `apt search nginx` | `dnf search nginx` |
| Info / versions | `apt show nginx`, `apt-cache policy nginx` | `dnf info nginx`, `dnf list --showduplicates nginx` |
| Installed list | `dpkg -l`, `apt list --installed` | `rpm -qa`, `dnf list installed` |
| Files of a package | `dpkg -L nginx` | `rpm -ql nginx` |
| Which package owns file | `dpkg -S /usr/sbin/nginx` | `rpm -qf /usr/sbin/nginx` |
| Which package provides a file (not installed) | `apt-file search bin/dig` | `dnf provides '*/bin/dig'` |
| Install local file | `apt install ./pkg.deb` / `dpkg -i` | `dnf install ./pkg.rpm` / `rpm -ivh` |
| Pin / hold version | `apt-mark hold nginx` | `dnf versionlock add nginx` (plugin) |
| History / rollback | `/var/log/apt/history.log` | `dnf history`, `dnf history undo <id>` |
| Repos | `/etc/apt/sources.list`, `/etc/apt/sources.list.d/` (24.04: `ubuntu.sources`) | `/etc/yum.repos.d/*.repo` |
| Fix broken | `apt --fix-broken install`, `dpkg --configure -a` | `rpm --verify`, `dnf check` |

"Could not get lock /var/lib/dpkg/lock-frontend" = another apt (often `unattended-upgrades`) is running. Wait or check `ps aux | grep -E 'apt|dpkg'` – do not just delete the lock.

---

## 18. cron

```
┌───────── minute (0-59)
│ ┌─────── hour (0-23)
│ │ ┌───── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─ day of week (0-7, 0 and 7 = Sunday)
│ │ │ │ │
*/5 * * * *  /usr/local/bin/check.sh >> /var/log/check.log 2>&1
0 2 * * 1-5  /usr/local/bin/backup.sh          # 02:00 Mon-Fri
```
- `crontab -e` / `crontab -l` / `crontab -u alice -l` → stored in `/var/spool/cron/crontabs/<user>` (**RHEL:** `/var/spool/cron/<user>`).
- System: `/etc/crontab` and `/etc/cron.d/*` have an extra **user** field: `0 3 * * * root /path/script`.
- `/etc/cron.{hourly,daily,weekly,monthly}/` run by run-parts – on Debian/Ubuntu, file names with a **dot** (e.g. `backup.sh`) are **skipped**!
- Service: `cron` on Ubuntu (**RHEL:** `crond`). Logs: `journalctl -u cron` or `grep CRON /var/log/syslog` (**RHEL:** `/var/log/cron`).

**Why cron jobs fail but work by hand** (very common question):
1. **PATH** is minimal (`/usr/bin:/bin`) – use full paths or set `PATH=` at top of crontab.
2. No `.bashrc` / `.profile` environment variables; shell is `/bin/sh` (dash on Ubuntu), not bash.
3. `%` is special in crontab (means newline) – escape as `\%` (e.g. `date +\%F`).
4. Script not executable, wrong owner, or CRLF line endings (written on Windows).
5. Output goes to local mail – if no MTA, it is discarded ("No MTA installed, discarding output"). Always redirect `>> log 2>&1`.
6. Different working directory (home of the user) – use absolute paths / `cd` in script.
7. File in `/etc/cron.d/` missing user field or missing newline at end of file.

Prevent overlapping runs: `flock -n /run/lock/job.lock /usr/local/bin/job.sh`.

---

## 19. Logs

| File (Ubuntu) | RHEL | Contents |
|---|---|---|
| `/var/log/syslog` | `/var/log/messages` | General system log |
| `/var/log/auth.log` | `/var/log/secure` | Logins, sudo, sshd |
| `/var/log/kern.log` | (in messages) | Kernel |
| `/var/log/dpkg.log`, `/var/log/apt/` | `/var/log/dnf.log` | Package changes |
| `/var/log/cloud-init.log` | same | VM first-boot provisioning (OpenStack!) |
| `/var/log/wtmp`, `btmp`, `lastlog` | same | Binary: `last`, `lastb`, `lastlog` |

Flow: application → `syslog()` / stdout → **journald** → (forwarded to) **rsyslog** → files in `/var/log` and/or remote (`*.* @@logserver:514` for TCP). Fluent Bit / Promtail / Filebeat tail the files or read the journal and ship them to central storage.

### logrotate
Runs daily (Ubuntu 22.04+ / RHEL 9: `logrotate.timer`; older releases: `/etc/cron.daily/logrotate`). Config `/etc/logrotate.conf` + `/etc/logrotate.d/*`.
```
/var/log/myapp/*.log {
    daily
    rotate 7
    maxsize 100M          # rotate earlier if bigger than 100M (checked when logrotate runs)
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp adm
    sharedscripts
    postrotate
        systemctl kill -s HUP myapp.service >/dev/null 2>&1 || true
    endscript
}
```
- `create` (set globally in Ubuntu's `/etc/logrotate.conf`): rename file, create new empty one → app must **reopen** its log (send HUP / reload in `postrotate`), otherwise it keeps writing into the renamed file.
- `copytruncate`: copy then truncate in place – for apps that cannot reopen; may lose a few lines.
- Test: `logrotate -d /etc/logrotate.d/myapp` (debug, dry run), force: `logrotate -f /etc/logrotate.d/myapp`. State file: `/var/lib/logrotate/status`.

---

## 20. Shell and bash scripting

### What happens when you type a command
1. Shell reads the line, splits into tokens, does **expansions** in order: brace `{a,b}` → tilde `~` → parameter `$VAR` → command substitution `$(...)` → arithmetic `$((...))` → word splitting → globbing `*.log` → quote removal.
2. Sets up **redirections** (`>`, `<`, `2>&1`) and pipes.
3. Looks up the command: **alias → keyword → function → builtin (`cd`, `echo`, `export`) → hash table → search `$PATH`**. (`type -a ls` shows this.)
4. For external commands: `fork()` → child does `execve()` → parent `wait()` → stores exit code in `$?`.

### Variables and quoting
```bash
name="world"            # no spaces around =
echo "Hello $name"      # double quotes: variables expand
echo 'Hello $name'      # single quotes: literal
echo "${name}_x"        # braces to separate name
files=$(ls /etc | wc -l)   # command substitution (prefer over backticks)
export PATH="$PATH:/opt/bin"   # export → visible to child processes
readonly PI=3.14               # constant; inside a function use: local x=1
echo "${var:-default}"         # default if unset/empty   (${var:=default} also assigns it)
echo "${#name}"                # length of the string
f=/var/log/app.log
echo "${f##*/} ${f%/*} ${f%.log} ${f//log/LOG}"   # basename, dirname, strip suffix, replace all
: "${CONFIG:?CONFIG must be set}"                # exit with error if CONFIG is unset
arr=(a b c); echo "${arr[1]}" "${#arr[@]}"; for i in "${arr[@]}"; do echo "$i"; done
declare -A m; m[host]=web1; echo "${m[host]}"     # associative array (bash 4+)
```
**Always quote variables**: `rm -rf "$dir"` – unquoted `$dir` with spaces or empty value is dangerous.

Special variables: `$0` script name, `$1..$9` args, `$#` count, `$@` all args (use `"$@"`), `$?` last exit code, `$$` PID of shell, `$!` PID of last background job, `$_` last argument.

### Exit codes
| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | General error |
| 2 | Misuse of shell builtin / bad usage (many tools use 2 for usage errors) |
| 126 | Command found but **not executable** (permission) |
| 127 | **Command not found** |
| 128+N | Killed by signal N: 130 = Ctrl+C (SIGINT), 137 = SIGKILL, 143 = SIGTERM |
| 255 | Exit status out of range (`exit -1` → 255); ssh uses 255 for its own errors |

Exit status is 0–255 (`exit 256` → 0). `grep` returns 0 = match, 1 = no match, 2 = error.

### Conditions, loops, functions
```bash
#!/usr/bin/env bash
set -euo pipefail           # -e exit on error, -u error on unset var, -o pipefail: pipeline fails if any part fails
IFS=$'\n\t'                 # (optional) safer word splitting

if [[ -f /etc/os-release && $(id -u) -eq 0 ]]; then echo "root on linux"; fi
# tests: -f file, -d dir, -e exists, -s non-empty, -x executable, -z empty string, -n non-empty
# numbers: -eq -ne -lt -le -gt -ge   strings: == != =~ (regex, only in [[ ]])

for host in web1 web2 web3; do ping -c1 -W1 "$host" >/dev/null && echo "$host up"; done
for i in {1..5}; do echo "$i"; done
for ((i=0; i<3; i++)); do echo "$i"; done
while read -r line; do echo "got: $line"; done < file.txt
until curl -sf http://localhost:8080/health; do sleep 2; done

case "$1" in
  start) echo starting ;;
  stop|halt) echo stopping ;;
  *) echo "usage: $0 {start|stop}"; exit 2 ;;
esac

log() { echo "$(date '+%F %T') [$1] ${*:2}"; }
log INFO "deploy started"
```
`[ ]` is the POSIX `test` command; `[[ ]]` is a bash keyword: no word splitting, supports `&&`, `||`, `=~`, patterns. Use `$(( a + b ))` for integer math, `bc`/`awk` for floats.

**set -e caveats:** not triggered inside `if` conditions, in `&&`/`||` lists (except last), or in commands with `!`. `cmd || true` to allow a failure.

### Traps, here-docs, redirection
```bash
tmp=$(mktemp -d)                         # in scripts, mktemp is the safe way to make temp dirs
trap 'rm -rf "$tmp"' EXIT                # cleanup always runs on exit
trap 'echo "interrupted"; exit 130' INT TERM
trap 'echo "error on line $LINENO" >&2' ERR

cat <<EOF > /etc/motd                    # here-doc: variables expand
Host: $(hostname)
EOF
cat <<'EOF' > script.sh                  # quoted 'EOF': NO expansion
echo $HOME
EOF
mysql <<< "SELECT 1;"                    # here-string

cmd > out.log 2>&1      # stdout + stderr to file (order matters!)
cmd &> out.log          # bash shortcut for the same
cmd 2>/dev/null; cmd >> append.log; cmd < input; cmd1 | tee file | cmd2
diff <(sort a) <(sort b)                 # process substitution
```
Debug a script: `bash -x script.sh` or `set -x` inside. Lint with `shellcheck`.

---

## 21. Text processing

```bash
grep -rin "error" /var/log/ --include=*.log   # recursive, ignore case, line numbers
grep -v "^#" file | grep -v "^$"               # remove comments and empty lines
grep -E "5[0-9]{2} " access.log                # extended regex;  grep -c (count)  -l (files)  -o (only match)  -A3 -B3 -C3 (context)  -w (word)  -F (fixed string)
sed -n '10,20p' file                           # print lines 10-20
sed -i.bak 's/old/new/g' file                  # in-place replace with backup
sed -i '/^#/d' file;  sed -i '3i\new line' file
awk '{print $1, $9}' access.log                # fields (default separator: whitespace)
awk -F: '$3 >= 1000 {print $1}' /etc/passwd    # users with UID >= 1000
awk '{sum += $10} END {print sum/1024/1024 " MB"}' access.log
awk '$9 ~ /^5/ {c[$7]++} END {for (u in c) print c[u], u}' access.log | sort -rn | head
cut -d: -f1,7 /etc/passwd;  cut -c1-10 file
sort -n / -h (human sizes) / -r / -k2,2 / -t: / -u;  uniq -c (count adjacent dups – sort first!)
tr 'a-z' 'A-Z';  tr -d '\r' < win.txt > unix.txt
wc -l;  head -n 20;  tail -n 50 -f file;  tail -F (follow by name, survives rotation)
column -t;  paste;  join;  tee;  less +F
jq '.items[] | .name' data.json                # JSON
find /var/log -name "*.gz" -mtime +7 -print0 | xargs -0 rm -f   # -print0/-0 safe for spaces
find . -type f -name "*.conf" -exec grep -l "listen" {} +
xargs -P4 -I{} ssh {} uptime < hosts.txt       # one host per line, 4 in parallel
```

Classic: **top 10 client IPs in an access log**
```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
```

---

## 22. SSH

```
 Client                                                Server (sshd, port 22)
 ~/.ssh/id_ed25519 (private, 600)                      ~/.ssh/authorized_keys (contains client's PUBLIC key)
 ~/.ssh/id_ed25519.pub                                 /etc/ssh/ssh_host_*_key (server identity)
 ~/.ssh/known_hosts (server host keys)                 /etc/ssh/sshd_config (+ sshd_config.d/*.conf)
 ~/.ssh/config
```
Handshake: TCP connect → version exchange → key exchange (Diffie-Hellman → shared session key) → **server proves its identity** with host key (client checks `known_hosts`) → **user authentication** (publickey: client signs a challenge with private key; server verifies with the public key in `authorized_keys`) → encrypted channel/session.

```bash
ssh-keygen -t ed25519 -C "me@laptop"
ssh-copy-id user@host                 # appends pub key to remote authorized_keys
ssh -i ~/.ssh/key -p 2222 user@host
ssh -v / -vvv user@host               # debug client side
eval "$(ssh-agent -s)"; ssh-add ~/.ssh/id_ed25519; ssh-add -l      # agent holds decrypted keys
ssh -A host                           # agent forwarding (risky on untrusted hosts – prefer ProxyJump)
ssh -J bastion user@internal          # jump host
scp file host:/tmp/;  rsync -avz --progress dir/ host:/data/
ssh-keygen -R host                    # remove old host key ("REMOTE HOST IDENTIFICATION HAS CHANGED")
```

**~/.ssh/config**
```
Host bastion
    HostName 203.0.113.10
    User ops
    IdentityFile ~/.ssh/id_ed25519
Host 10.20.*
    ProxyJump bastion
    User cloud-user
    ServerAliveInterval 30
```

**Tunnels**
```
 -L  Local forward:   ssh -L 8080:db.internal:5432 bastion
     "localhost:8080 on MY machine  →  through bastion  →  db.internal:5432"
     Use: reach a private DB / Grafana / Prometheus UI from your laptop

 -R  Remote forward:  ssh -R 9000:localhost:3000 server
     "port 9000 on SERVER  →  back through tunnel  →  localhost:3000 on MY machine"
     Use: expose a local service to a remote host (reverse tunnel)

 -D  Dynamic (SOCKS): ssh -D 1080 bastion
     "SOCKS5 proxy on localhost:1080, all traffic exits from bastion"
 Add -N (no remote command) and -f (background):  ssh -fN -L 9090:localhost:9090 prom-host
```

**Permissions sshd requires** (`StrictModes yes` default): home dir not writable by group/others, `~/.ssh` = **700**, `authorized_keys` = **600** (644 also accepted – must not be group/world-writable), private keys **600** (client refuses "UNPROTECTED PRIVATE KEY FILE").

**sshd hardening** (`/etc/ssh/sshd_config.d/99-hardening.conf`):
```
PermitRootLogin no                 # or prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowGroups sshusers
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
ClientAliveInterval 300
```
```bash
sshd -t                     # TEST config before restart! (-T prints the effective config)
systemctl reload ssh        # Ubuntu service name is "ssh"  (RHEL: sshd)
```
Note: in `sshd_config` the **first** value found for a keyword wins; `Include /etc/ssh/sshd_config.d/*.conf` is at the top of the Ubuntu file, so drop-ins override the main file. **Keep your current session open** while testing a new one. On Ubuntu 22.10+ sshd is socket-activated by default (`ssh.socket` listens on port 22). On 24.04 a generator reads `Port`/`ListenAddress` from `sshd_config`, so after changing the port run `systemctl daemon-reload && systemctl restart ssh.socket` (on 22.10 you had to override `ListenStream=` in `ssh.socket`). Extra: fail2ban, firewall to only allow bastion, 2FA, short-lived SSH certificates.

---

## 23. Networking basics

The Linux networking commands you must know (TCP/IP theory is a separate topic):

```bash
ip -br a;  ip a show eth0;  ip link set eth0 up
ip r;  ip route get 8.8.8.8          # which route/interface will be used
ip neigh                              # ARP table
ss -tulpn                             # listening TCP/UDP sockets + process
ss -tanp state established '( dport = :443 )'
ss -s                                 # socket summary (count TIME-WAIT etc.)
ping -c3 host; tracepath host; mtr host
dig example.com +short; dig @8.8.8.8 example.com; getent hosts example.com
resolvectl status                     # Ubuntu systemd-resolved (stub 127.0.0.53)
curl -v https://host; curl -o /dev/null -s -w '%{http_code} %{time_total}\n' URL
nc -zv host 443                       # port test
tcpdump -i any -nn port 53            # packet capture
nft list ruleset; iptables -L -n -v   # firewall rules (Ubuntu: ufw status; RHEL: firewall-cmd --list-all)
hostnamectl; cat /etc/hosts; cat /etc/nsswitch.conf    # "hosts: files dns" order
```
Netplan on Ubuntu: `/etc/netplan/*.yaml` → `netplan try` (auto-rollback) / `netplan apply`. RHEL: NetworkManager `nmcli`.

---

## 24. Performance tools and methods

### Install the tools (not all are default)
```bash
apt-get update && apt-get install -y sysstat htop iotop lsof strace psmisc     # sysstat = sar, iostat, mpstat, pidstat
apt-get install -y linux-tools-common linux-tools-$(uname -r)                  # perf (may not exist for every cloud kernel)
```

### Tool map (which tool looks at which layer)
```
 +-----------------------------------------------------------------+
 | Applications         strace, ltrace, perf, pidstat, lsof        |
 +-----------------------------------------------------------------+
 | System call layer    strace -c, perf trace                      |
 +----------------+----------------+---------------+---------------+
 | Scheduler/CPU  | Virtual memory | VFS / FS      | TCP/IP        |
 | top, mpstat,   | free, vmstat,  | df, du, lsof, | ss, sar -n,   |
 | pidstat,uptime | /proc/meminfo, | iotop         | nstat, ip -s, |
 |                | slabtop        |               | tcpdump       |
 +----------------+----------------+---------------+---------------+
 | Block devices        iostat -xz, iotop, pidstat -d               |
 +-----------------------------------------------------------------+
 | Hardware: CPU        RAM              Disk            NIC        |
 +-----------------------------------------------------------------+
```

| Tool | Use | Key things to read |
|---|---|---|
| `uptime` | Load trend | 1/5/15 vs `nproc` |
| `top` / `htop` | Overview | `%Cpu` line (us sy wa st), top consumers, `RES`, state `D`/`Z` |
| `vmstat 1` | CPU/mem/IO in one line per second | `r` (run queue), `b` (blocked on I/O), `si/so` (swap), `wa`, `cs` |
| `mpstat -P ALL 1` | Per-CPU | One CPU at 100% = single-threaded bottleneck |
| `pidstat 1` / `pidstat -d 1` / `-r` / `-w` | Per-process CPU / disk / memory / context switches | Which PID |
| `iostat -xz 1` | Per-disk | `r/s w/s`, `r_await w_await` (ms latency), `aqu-sz` (queue), `%util` |
| `sar` | Same data, **historical** (`sar -u`, `-r`, `-d`, `-n DEV`, `-f /var/log/sysstat/saXX`) | What happened at 03:00 |
| `free -h` | Memory | `available`, swap |
| `ss -s`, `ss -tan` | Sockets | Too many TIME-WAIT / CLOSE-WAIT, accept queue (`Recv-Q` on LISTEN) |
| `lsof` | Open files / sockets | `lsof -p PID`, `lsof -i :80`, `lsof +L1` |
| `strace` | Syscalls of a process | `strace -f -tt -T -p PID`, `strace -c -p PID` – what is it waiting on? |
| `perf` | CPU profiling | `perf top`, `perf record -g -p PID -- sleep 30; perf report` |
| `dmesg -T` | Kernel messages | OOM, disk errors, NIC resets, "task blocked for more than 120 seconds" |

### Brendan Gregg's "Linux performance analysis in 60 seconds"
```bash
uptime                 # 1. load averages – going up or down?
dmesg | tail           # 2. kernel errors: OOM, TCP drops, disk errors
vmstat 1               # 3. r, free, si/so, us/sy/id/wa/st
mpstat -P ALL 1        # 4. CPU balance – one hot CPU?
pidstat 1              # 5. which processes use CPU
iostat -xz 1           # 6. disk latency, utilisation, queue
free -m                # 7. memory and cache
sar -n DEV 1           # 8. network throughput vs NIC limit
sar -n TCP,ETCP 1      # 9. TCP connections/s, retransmits
top                    # 10. final overview
```

### USE method (for every resource: CPU, memory, disk, network, …)
| | CPU | Memory | Disk | Network |
|---|---|---|---|---|
| **U**tilization | `mpstat` %busy | `free` used | `iostat` %util | `sar -n DEV` vs link speed |
| **S**aturation | `vmstat` r > nCPU, load, PSI cpu | swapping `si/so`, OOM, PSI memory | `aqu-sz`, `await`, PSI io | drops, `ss` Recv-Q, retransmits |
| **E**rrors | MCE in `dmesg` | ECC errors | `dmesg` I/O errors, SMART | `ip -s link` errors/drops |

For services (what you graph in Grafana) use **RED**: Rate, Errors, Duration. Google SRE "4 golden signals": latency, traffic, errors, saturation.

`%util` caveat: for SSD/NVMe/RAID that serve many requests in parallel, 100 %util does **not** mean the device is maxed – look at `await` and `aqu-sz`.

---

## 25. Kernel tuning: sysctl, ulimit, file descriptors

### sysctl
```bash
sysctl -a | grep somaxconn
sysctl net.ipv4.ip_forward                  # read
sysctl -w net.ipv4.ip_forward=1             # set now (lost at reboot)
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-custom.conf && sysctl --system   # persistent
```
| Parameter | What |
|---|---|
| `net.core.somaxconn` | Max listen backlog (accept queue) |
| `net.ipv4.tcp_max_syn_backlog` | SYN queue size |
| `net.ipv4.ip_local_port_range` | Ephemeral ports for outgoing connections (exhaustion on busy proxies) |
| `net.ipv4.tcp_tw_reuse` | Reuse TIME-WAIT sockets for outgoing connections |
| `net.core.rmem_max` / `wmem_max`, `net.ipv4.tcp_rmem` / `tcp_wmem` | Socket buffer sizes (high bandwidth × latency links) |
| `net.ipv4.ip_forward` | Act as router (needed for Docker/K8s/OpenStack network nodes) |
| `vm.swappiness` | Swap tendency (0–100 in practice, max 200 on newer kernels) |
| `vm.overcommit_memory` | 0 heuristic, 1 always, 2 strict |
| `vm.dirty_background_ratio` / `vm.dirty_ratio` | % of memory dirty when background writeback starts / when writing processes are forced to write (blocked) |
| `fs.file-max` / `fs.nr_open` | System-wide max file handles / max per-process limit ceiling |
| `fs.inotify.max_user_watches` | inotify watches (file watchers, log shippers) |
| `kernel.pid_max` | Max PID number |

### ulimit and limits.conf
Per-process resource limits (soft ≤ hard). A user can raise soft up to hard; only root can raise hard.
```bash
ulimit -a                 # all limits of current shell
ulimit -n                 # max open files (soft) – often 1024
ulimit -Hn                # hard
ulimit -n 65535           # raise for this shell and its children
cat /proc/<pid>/limits    # REAL limits of a running process
```
Persistent for **login sessions** (PAM `pam_limits`): `/etc/security/limits.conf` or `/etc/security/limits.d/*.conf`
```
nginx   soft  nofile  65535
nginx   hard  nofile  65535
*       soft  nproc   4096
```
For **systemd services** limits.conf is ignored → use `LimitNOFILE=65535` in the unit (`systemctl edit app`), or `DefaultLimitNOFILE=` in `/etc/systemd/system.conf`.

### File descriptors
Every open file, socket, pipe = a **file descriptor** (integer). 0 = stdin, 1 = stdout, 2 = stderr.
```bash
ls /proc/<pid>/fd | wc -l           # fds used by a process
lsof -p <pid> | wc -l
cat /proc/sys/fs/file-nr            # allocated  0  max   (system-wide)
```
Error **"Too many open files" (EMFILE, errno 24)** = process hit its `nofile` limit (or ENFILE = system-wide `fs.file-max`). Causes: real high traffic (raise limit) or an fd **leak** (count keeps rising – fix the app).

---

## 26. Containers under the hood (namespaces + cgroups v2)

**A container is just a normal Linux process** with:
- **Namespaces** → what it can **see** (isolation)
- **cgroups** → what it can **use** (resource limits)
- plus: capabilities dropped, seccomp syscall filter, AppArmor/SELinux label, and a root filesystem from an image (**overlayfs** layers).

| Namespace | Isolates | Effect in container |
|---|---|---|
| `pid` | Process IDs | App sees itself as PID 1 |
| `net` | Interfaces, IPs, routes, iptables, ports | Own `eth0`, own port 80 |
| `mnt` | Mount points | Own root filesystem |
| `uts` | Hostname, domain name | Own hostname |
| `ipc` | System V IPC, POSIX message queues | Own shared memory |
| `user` | UID/GID mapping | root inside = unprivileged user outside (rootless) |
| `cgroup` | View of cgroup tree | Sees only its own cgroup |
| `time` | CLOCK_MONOTONIC/BOOTTIME offsets | (rarely used) |

```bash
lsns                                        # list namespaces
ls -l /proc/$$/ns                           # namespaces of my shell
unshare --pid --fork --mount-proc --uts bash   # new PID+UTS namespace: ps shows only bash as PID 1
nsenter -t <pid> -n ip a                    # run a command inside the net namespace of a container process
ip netns add test; ip netns exec test ip a  # named network namespaces (OpenStack Neutron uses qrouter-/qdhcp- netns!)
```

**cgroups v2** (unified hierarchy at `/sys/fs/cgroup`, default on Ubuntu 22.04+ and RHEL 9):
```bash
stat -fc %T /sys/fs/cgroup                   # cgroup2fs = v2
systemd-cgls;  systemd-cgtop                 # tree / top by cgroup
cat /sys/fs/cgroup/system.slice/nginx.service/memory.current
cat /sys/fs/cgroup/system.slice/nginx.service/memory.max     # "max" = no limit
cat /sys/fs/cgroup/system.slice/nginx.service/cpu.max        # "max 100000" or "50000 100000" (= 0.5 CPU)
cat /sys/fs/cgroup/system.slice/nginx.service/cpu.stat       # nr_throttled, throttled_usec
cat /sys/fs/cgroup/system.slice/nginx.service/memory.events  # oom, oom_kill counters
systemd-run --scope -p MemoryMax=200M -p CPUQuota=50% bash   # run something in a limited cgroup
```
Key files: `memory.max`, `memory.high`, `memory.current`, `memory.events`, `cpu.max`, `cpu.weight`, `io.max`, `pids.max`. Docker `--memory=512m` / Kubernetes `limits.memory` become `memory.max`; CPU limits become `cpu.max` (CFS quota → throttling).

---

## 27. SELinux and AppArmor

**SELinux** (RHEL default, also OpenShift nodes): Mandatory Access Control. Every process and file has a **label/context** `user:role:type:level`; policy says which process **type** may access which file **type**. Even root is restricted.

```bash
getenforce;  sestatus                      # Enforcing / Permissive / Disabled
setenforce 0                               # permissive until reboot (for TESTING only); config: /etc/selinux/config
ls -Z /var/www/html;  ps -eZ | grep httpd  # contexts (httpd_sys_content_t, httpd_t)
ausearch -m AVC -ts recent                 # denials (/var/log/audit/audit.log)
ausearch -m AVC -ts recent | audit2why     # why denied
restorecon -Rv /var/www/html               # reset labels to policy default (after mv/cp -a)
semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?" && restorecon -Rv /web   # custom path
semanage port -a -t http_port_t -p tcp 8081    # allow httpd on another port
getsebool -a | grep httpd;  setsebool -P httpd_can_network_connect on
```
Classic: "Permissions are 755, still Permission denied, works with `setenforce 0`" → wrong SELinux label (often after `mv` from home dir, which keeps the old label) → `restorecon`. **Never "fix" by disabling SELinux.**

**AppArmor** (Ubuntu default): path-based profiles. `aa-status`, profiles in `/etc/apparmor.d/`, `aa-complain` / `aa-enforce <profile>` (package apparmor-utils), denials in `journalctl -k | grep apparmor` ("apparmor=DENIED").

---

## 28. Security hardening basics

- **Patch**: `unattended-upgrades` (Ubuntu) / `dnf-automatic`; reboot for kernel (or livepatch). Check `needrestart`.
- **SSH**: keys only, no root login, AllowGroups, bastion/jump host, fail2ban (see section 22).
- **Least privilege**: no shared accounts, sudo with specific commands, `nologin` shell for service users, services run as non-root (`User=` in systemd), systemd sandboxing (`NoNewPrivileges`, `ProtectSystem`, `PrivateTmp`).
- **Minimal surface**: remove unused packages/services (`systemctl list-unit-files --state=enabled`, `ss -tulpn` – what is listening and why?).
- **Firewall**: default deny inbound (`ufw default deny incoming; ufw allow from 10.0.0.0/8 to any port 22`; RHEL `firewall-cmd`), nftables/iptables.
- **Filesystems**: separate `/var`, `/tmp` with `nodev,nosuid,noexec`; audit SUID files; correct permissions on `/etc/shadow`, keys.
- **MAC**: keep SELinux enforcing / AppArmor enabled.
- **Audit & logging**: `auditd` rules (`auditctl -w /etc/passwd -p wa -k passwd_changes`), central logging (rsyslog/Fluent Bit → SIEM), time sync (NTP – logs must have correct timestamps).
- **Kernel**: sysctl hardening (`net.ipv4.conf.all.rp_filter=1`, `kernel.kptr_restrict`, `net.ipv4.tcp_syncookies=1`, disable `accept_redirects`).
- **Compliance**: CIS Benchmarks (automate with Ansible, check with OpenSCAP / Lynis).
- **Secrets**: not in scripts or git; use Vault / Ansible Vault; rotate.

---

### Final tip for the interview
For every troubleshooting question, speak in this order: **"First I check impact and what changed → then I look at the symptom with a quick command → narrow down with logs/metrics → fix safely (least risky first) → verify → find root cause and prevent it (monitoring alert, automation, runbook)."**
Next: practise with the [labs](./02_Linux_Practice_Labs.md).
