# Linux Interview Questions & Answers

Answer pattern that works well: **definition → how it works → real example / command → gotcha**. Keep it short first; the interviewer will ask for more if they want depth.

Related: [01 Learning Guide](./01_Linux_Learning_Guide.md) · [02 Labs](./02_Linux_Practice_Labs.md) · [03 Troubleshooting](./03_Linux_Troubleshooting_Scenarios.md) · [05 Cheat Sheet](./05_Linux_Cheat_Sheet.md)

---

## A. Fundamentals, boot, kernel

**1. What is the Linux kernel and what does it do?**
The core of the OS running in privileged mode. It manages processes (scheduler), memory (virtual memory, page cache), filesystems (VFS), devices (drivers), networking (TCP/IP stack, netfilter), and security (permissions, namespaces, cgroups, LSMs). User programs talk to it through system calls.

**2. Explain the Linux boot process.**
Firmware (BIOS/UEFI) runs POST and loads the bootloader (GRUB2 from MBR or the EFI system partition) → GRUB loads the kernel (`vmlinuz`) and `initramfs` and passes the command line (`root=UUID=...`) → kernel initialises hardware and runs `/init` from initramfs → initramfs loads drivers needed for the real root (LVM, RAID, LUKS), mounts it, `switch_root` → `/sbin/init` = systemd (PID 1) → starts units until `default.target` (usually `multi-user.target`) → login prompt / sshd.

**3. What is initramfs and why is it needed?**
A small temporary root filesystem loaded into RAM by the bootloader. It contains the modules and tools needed to find and mount the real root filesystem (storage drivers, LVM, mdadm, encryption, network for NFS root). Without it, the kernel would need all those drivers built in. Rebuild with `update-initramfs -u` (RHEL `dracut -f`).

**4. Kernel space vs user space?**
Kernel space: privileged CPU mode, full access to hardware and memory. User space: restricted mode, each process only sees its own virtual memory. User space requests services via **system calls** (`open`, `read`, `write`, `fork`, `execve`, `socket`…). A crash in user space kills one process; a crash in kernel space is a kernel panic.

**5. What is a system call? Give examples.**
The controlled entry point from a user program into the kernel. Examples: `openat`, `read`, `write`, `close`, `stat`, `clone`/`fork`, `execve`, `wait4`, `mmap`, `brk`, `socket`, `connect`, `accept`, `kill`. Trace them with `strace`.

**6. What is a kernel module? How do you manage them?**
Code loaded into the running kernel (drivers, filesystems, netfilter). `lsmod`, `modinfo <mod>`, `modprobe <mod>` (loads with dependencies), `modprobe -r <mod>`. Persistent load: `/etc/modules-load.d/*.conf`; blacklist / options: `/etc/modprobe.d/*.conf`.

**7. What are runlevels / targets?**
SysV runlevels 0–6 map to systemd targets: 0 `poweroff`, 1 `rescue`, 3 `multi-user`, 5 `graphical`, 6 `reboot`. `systemctl get-default`, `systemctl set-default multi-user.target`, `systemctl isolate rescue.target`.

**8. How do you reset a lost root password?**
GRUB → `e` → append `init=/bin/bash` to the `linux` line → `Ctrl+X` → `mount -o remount,rw /` → `passwd root` → on SELinux systems `touch /.autorelabel` → `exec /sbin/init` or `reboot -f`. RHEL way: append `rd.break` → `mount -o remount,rw /sysroot` → `chroot /sysroot` → `passwd` → `touch /.autorelabel` → exit twice. On a cloud VM: rescue mode or cloud-init / key injection.

**9. systemd vs SysV init?**
SysV: shell scripts in `/etc/init.d`, started sequentially by runlevel, PID files, little supervision. systemd: declarative unit files, **parallel** start based on dependencies, socket/path/timer activation, tracks every process of a service in a **cgroup** (clean stop, resource limits), automatic restart, integrated journal, `systemctl` for everything. Criticism: big and does many things.

**10. What is PID 1 and why is it special?**
The first user-space process (systemd). It adopts orphan processes and must reap zombies. The kernel only delivers signals to it that it has handlers for (so `kill -9 1` does nothing), and if PID 1 exits the kernel panics. In containers your app often becomes PID 1, which is why `tini`/`--init` exist.

---

## B. Processes, signals, threads

**11. Process vs thread?**
A process has its own virtual address space, file descriptors and resources. Threads are execution units **inside** a process that share memory and fds but have their own stack, registers and thread ID. Threads are cheaper and communicate through shared memory (needs locking); processes are isolated (a crash doesn't kill the others). In Linux both are tasks created with `clone()`; `ps -eLf` shows threads.

**12. What happens when you run a command (e.g. `ls -l`) in the shell?**
1. The shell reads the line and parses it: tokenizing, alias expansion (`ls` is often `ls --color=auto`), variable/command substitution, globbing, quote removal.
2. It looks up `ls`: alias → shell function → builtin → hash table → directories in `$PATH` → `/usr/bin/ls`.
3. It calls `fork()` (really `clone()`) to make a child process (copy-on-write).
4. The child sets up redirections and calls `execve("/usr/bin/ls", ["ls","-l"], envp)`. The kernel loads the ELF binary, the dynamic linker (`ld-linux`) maps `libc` etc.
5. `ls` runs: `openat` + `getdents64` to read the directory entries, `statx`/`lstat` on each file for mode, links, owner, size, mtime; it converts UID/GID to names via NSS (`/etc/nsswitch.conf` → `/etc/passwd`, `/etc/group`, maybe LDAP/SSSD); checks locale and terminal (`ioctl` for width); `write()`s the output to fd 1 (the terminal).
6. `ls` exits with a status; the kernel makes it a zombie until the shell's `wait()` reaps it; the shell stores the status in `$?` and prints the prompt.
(`strace -f ls -l` shows all of this.)

**13. Explain fork() and exec().**
`fork()` creates a child that is a copy of the parent (memory is shared copy-on-write, so it is cheap); it returns 0 in the child and the child PID in the parent. `exec()` (`execve`) replaces the current process image with a new program – same PID, new code. Shells use fork+exec for every external command. `wait()` lets the parent collect the exit status.

**14. Process states in Linux?**
`R` running/runnable, `S` interruptible sleep (waiting for an event), `D` uninterruptible sleep (waiting for I/O in kernel, cannot be killed), `T` stopped, `t` traced, `Z` zombie, `I` idle kernel thread. Seen in `ps` STAT and `top` S column.

**15. What is a zombie process? How do you remove it?**
A process that has exited but whose parent hasn't read its exit status with `wait()`. It only holds a PID entry. You can't kill it (it's already dead). Fix the parent: make it call `wait()` (send `SIGCHLD` if it handles it) or kill/restart the parent – then PID 1 adopts the zombie and reaps it. Find: `ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'`.

**16. What is an orphan process?**
A process whose parent died while it is still running. It is re-parented to PID 1 (or a subreaper) which will reap it when it ends. Daemons become orphans on purpose (double fork); `nohup` / `setsid` are related.

**17. `kill -9` vs `kill -15`?**
`kill` sends SIGTERM (15) by default: a polite request – the process can catch it, clean up (flush data, close connections, remove lock files) and exit. SIGKILL (9) is handled by the kernel: immediate termination, cannot be caught/ignored, no cleanup → possible data corruption, stale locks, orphaned children. Always TERM first, wait, then KILL. (A process in D state or a zombie won't die even with -9.)

**18. What is SIGHUP used for?**
Originally "terminal hung up" (default action: terminate). Daemons use it as a convention to **reload configuration / reopen log files** without restarting (nginx, sshd, rsyslog, haproxy). `nohup` makes a command ignore SIGHUP so it survives logout.

**19. List important signals with numbers.**
1 SIGHUP, 2 SIGINT (Ctrl+C), 3 SIGQUIT (Ctrl+\\, core dump), 9 SIGKILL, 11 SIGSEGV, 13 SIGPIPE, 15 SIGTERM, 17 SIGCHLD, 18 SIGCONT, 19 SIGSTOP, 20 SIGTSTP (Ctrl+Z), 10/12 SIGUSR1/2. SIGKILL and SIGSTOP cannot be caught.

**20. What do nice and renice do?**
Change the scheduling priority of a process. Nice value from -20 (highest priority) to 19 (lowest), default 0. `nice -n 10 cmd` starts with lower priority; `renice -n 5 -p PID` changes a running one. Only root can lower the nice value (raise priority). For disk: `ionice`.

**21. How do you run a process that survives logout?**
`nohup cmd &`, `setsid cmd`, `disown` after `&`, `tmux`/`screen`, or – properly for services – a systemd unit (`systemd-run` for ad-hoc).

**22. What is a daemon?**
A background process without a controlling terminal, usually started at boot by systemd, providing a service (sshd, crond, nginx). Names often end in `d`.

---

## C. Files, filesystems, storage

**23. What is an inode?**
A data structure on the filesystem that stores a file's metadata: type, permissions, owner/group, size, timestamps, link count, and pointers to data blocks. It does **not** store the file name – names are stored in directories, which map name → inode number. `ls -i`, `stat`, `df -i`.

**24. Hard link vs soft link?**
Hard link = another directory entry pointing to the **same inode**; same data, increases link count, can't cross filesystems or link directories; the data survives if the original name is deleted. Soft (symbolic) link = a separate file containing a **path**; can cross filesystems and point to directories; breaks (dangling) if the target is removed. `ln file hard`, `ln -s target link`.

**25. What happens when you delete a file that a process has open?**
`rm` removes only the name (unlink). The inode and data stay until the link count is 0 **and** all open file descriptors are closed. So space is not freed – `df` shows used, `du` doesn't. Find with `lsof +L1`, fix by restarting/reloading the process or truncating `/proc/PID/fd/N`.

**26. How do you find large files and directories?**
`du -xh --max-depth=1 / | sort -h` (directories), `find / -xdev -type f -size +500M -exec ls -lh {} +` (files), `ncdu -x /` (interactive). `-x`/`-xdev` = stay on one filesystem.

**27. Disk shows 100% but you can't find big files. Why?**
1) Deleted-but-open files (`lsof +L1`). 2) Files hidden **under a mount point** (written before something was mounted on top – check with a bind mount: `mount --bind / /mnt/root && du -sh /mnt/root/var`). 3) Reserved blocks for root (5% on ext4). 4) Inode exhaustion (`df -i`) – different error, same "No space left on device".

**28. ext4 vs XFS?**
Both journaling filesystems. ext4: Ubuntu default, can grow online and shrink offline, fixed inode count. XFS: RHEL default, excellent for large files and parallel I/O, grows online (`xfs_growfs`), **cannot shrink**, dynamic inodes. Repair tools: `e2fsck` vs `xfs_repair`.

**29. What is /etc/fstab? What are its fields?**
Static list of filesystems to mount at boot: `device  mountpoint  type  options  dump  pass`. Use `UUID=`, test with `findmnt --verify` and `mount -a` before reboot, use `nofail` for non-critical disks and `_netdev` for network storage. A bad entry can drop the server into emergency mode.

**30. Explain LVM and how to extend a filesystem.**
LVM abstracts disks: Physical Volumes (`pvcreate`) are pooled into a Volume Group (`vgcreate`), from which Logical Volumes (`lvcreate`) are carved; you put filesystems on LVs. Benefits: resize online, span disks, snapshots, move data (`pvmove`). Extend: (add disk → `pvcreate` → `vgextend`) → `lvextend -r -L +10G /dev/vg/lv` (`-r` resizes the filesystem: `resize2fs` for ext4, `xfs_growfs` for XFS).

**31. What is a journaling filesystem?**
Before changing metadata (and optionally data), the FS writes the intended change to a journal. After a crash it replays/discards the journal instead of a full `fsck` scan → fast recovery and consistent metadata. ext4 default mode is `data=ordered`.

**32. What is swap? Is swap usage bad?**
Disk space used as an extension of RAM: the kernel moves rarely used anonymous pages out. Some swap usage is normal. **Continuous swapping** (non-zero `si`/`so` in `vmstat`) is bad – it means memory pressure and slow performance. `vm.swappiness` controls preference; `swapon --show`, `free -h`.

**33. What is the difference between `/dev/null`, `/dev/zero`, `/dev/urandom`?**
`/dev/null` discards writes and returns EOF on read. `/dev/zero` returns endless zero bytes. `/dev/urandom` returns cryptographically secure random bytes (non-blocking).

**34. What is a mount namespace/bind mount?**
A bind mount (`mount --bind /src /dst`) makes a directory visible in a second place. Mount namespaces give a process its own mount table (used by containers, `PrivateTmp=` in systemd).

---

## D. Permissions, users, security

**35. Explain Linux file permissions and octal notation.**
Three classes (user, group, others) × three bits (r=4, w=2, x=1). `chmod 754 file` = `rwxr-xr--`. On directories: r = list names, w = create/delete entries (with x), x = enter/traverse.

**36. What are SUID, SGID and sticky bit?**
SUID (4000): an executable runs with the file owner's UID (`/usr/bin/passwd` → root). SGID (2000): on executables run with the file's group; on directories new files inherit the directory's group. Sticky (1000): on directories only the file owner (or dir owner/root) can delete/rename files (`/tmp` is 1777). `chmod 4755`, `2775`, `1777`.

**37. What is umask?**
A mask that removes permission bits from newly created files (base 666) and directories (base 777). umask 022 → files 644, dirs 755; umask 027 → 640/750.

**38. What are ACLs and when would you use them?**
Access Control Lists give permissions to additional specific users/groups beyond owner/group/other: `setfacl -m u:bob:rw file`, `getfacl file`; default ACLs on directories for inheritance. Use when one group is not enough (e.g. a monitoring user needs read on app logs).

**39. What is in /etc/passwd and /etc/shadow?**
`/etc/passwd` (world-readable): `name:x:UID:GID:GECOS:home:shell`. `/etc/shadow` (root only): `name:hash:lastchange:min:max:warn:inactive:expire:reserved`. The hash prefix shows the algorithm: `$6$` SHA-512, `$y$` yescrypt. `!` or `*` = locked/no password.

**40. What is sudo and how do you configure it safely?**
Runs a command as another user (usually root) according to rules in `/etc/sudoers` and `/etc/sudoers.d/`. Edit only with `visudo`. Grant least privilege (specific commands), use groups (`%sudo` on Ubuntu, `%wheel` on RHEL), log is in `auth.log`/`secure`. `sudo -l` shows your rights.

**41. Why can root not delete a file?**
It has the immutable attribute (`lsattr` shows `i`; remove with `chattr -i`), the filesystem is read-only, it's on an NFS share with root squash, or SELinux/AppArmor denies it.

**42. What is SELinux? Modes?**
Mandatory Access Control in the kernel (RHEL default): every process and file has a security context; the policy decides which domain can access which type, even for root. Modes: Enforcing, Permissive (log only), Disabled. Troubleshoot: `getenforce`, `ausearch -m AVC`, `ls -Z`, fix with `restorecon`, `semanage fcontext/port`, `setsebool -P`. Ubuntu uses AppArmor instead (path-based profiles).

**43. How do you harden SSH?**
Key-only auth (`PasswordAuthentication no`), `PermitRootLogin no`, `AllowGroups`, `MaxAuthTries`, idle timeouts, access only via bastion/VPN and firewall, fail2ban, modern ciphers, `sshd -t` before reload, keep a session open while testing.

**44. What file permissions does SSH key auth need?**
`~/.ssh` 700, `~/.ssh/authorized_keys` 600 (must not be group/world-writable), home directory not writable by group/others, files owned by the user; private key on the client 600. Otherwise sshd (`StrictModes yes`) refuses: "bad ownership or modes".

**45. How do SSH tunnels work (-L, -R, -D)?**
`-L 8080:db:5432 bastion` = local port 8080 forwards through bastion to db:5432. `-R 9000:localhost:3000 server` = port 9000 on the server forwards back to my localhost:3000. `-D 1080 bastion` = SOCKS proxy; traffic exits from bastion. Add `-N -f` for background tunnels; `-J` for jump hosts.

---

## E. Memory, CPU, performance

**46. Explain the output of `free -h`. Buffers vs cache?**
`used` = memory used by processes, `free` = completely unused, `buff/cache` = kernel buffers (block device metadata) + page cache (file contents) + reclaimable slab, `available` = estimate of memory that can be given to new applications without swapping. **Cache** holds file data; **buffers** hold raw block/metadata. Both are reclaimable, so watch **available**, not free.

**47. What is the page cache?**
RAM used by the kernel to cache file data. Reads are served from RAM after the first read; writes go to cache as dirty pages and are flushed to disk later by writeback. It makes "free" memory look low – that is good. `sync` flushes, `drop_caches` empties (test only).

**48. What is the OOM killer?**
When memory (RAM + swap, or a cgroup's `memory.max`) is exhausted and nothing can be reclaimed, the kernel kills a process – the one with the highest `oom_score` (mainly memory usage, adjusted by `oom_score_adj`). Logged in `dmesg`/`journalctl -k` ("Out of memory: Killed process" or "Memory cgroup out of memory"). The victim exits with SIGKILL → exit code 137.

**49. What is load average?**
The exponentially-damped average number of tasks that are **runnable (R) or in uninterruptible sleep (D)** over 1, 5 and 15 minutes. Compare to the number of CPUs (`nproc`). On Linux, high load with idle CPU means tasks blocked on I/O (disk, NFS).

**50. Load average is 10 on a 4-CPU machine. Is that bad?**
It means on average 10 tasks wanted CPU or were waiting on I/O while only 4 can run → saturation. Check `vmstat 1`: if `r` is high and `us+sy` ~100% → CPU bound; if `b` and `wa` are high → I/O bound. Then check whether latency/users are affected; load alone is not an error.

**51. What is I/O wait (`wa`)?**
The percentage of time a CPU was idle **while** there were outstanding disk I/O requests. High `wa` points to slow/saturated storage. Confirm with `iostat -xz 1` (await, aqu-sz, %util) and find the process with `pidstat -d` / `iotop`.

**52. What is steal time (`st`)?**
Time the hypervisor gave your virtual CPU to another VM. High steal = overcommitted hypervisor / noisy neighbour (common question for OpenStack/cloud).

**53. How do you troubleshoot a slow server?**
Use the 60-second checklist: `uptime`, `dmesg | tail`, `vmstat 1`, `mpstat -P ALL 1`, `pidstat 1`, `iostat -xz 1`, `free -m`, `sar -n DEV 1`, `sar -n TCP,ETCP 1`, `top`. Apply the USE method (Utilization, Saturation, Errors) per resource, then go deeper with `strace`/`perf` on the guilty process, and compare with historical graphs.

**54. What is the USE method?**
Brendan Gregg's method: for every resource (CPU, memory, disk, network, …) check **Utilization** (how busy), **Saturation** (queued work), **Errors**. Gives a complete, quick checklist instead of guessing. RED (Rate, Errors, Duration) is the equivalent for services.

**55. What does `strace` do? When would you use it?**
Traces system calls and signals of a process. Use it when a process hangs (what syscall is it blocked in?), fails with an unclear error (which file is missing – `ENOENT`?), or is slow (`-T`, `-c` summary). `strace -f -tt -p PID`. It slows the process down – careful in production. `perf` is for CPU profiling.

**56. What is a context switch?**
The kernel saving one task's CPU state and loading another's. Voluntary (task waits for I/O/lock) or involuntary (time slice ended / preempted). Too many (`cs` in `vmstat`, `pidstat -w`) means overhead – lock contention or too many threads.

**57. What is `/proc`?**
A virtual filesystem created by the kernel in memory, exposing process info (`/proc/<pid>/status`, `fd/`, `limits`, `cmdline`, `environ`) and system info (`/proc/meminfo`, `cpuinfo`, `loadavg`, `mounts`) and tunables (`/proc/sys/`, used by `sysctl`). Tools like `ps`, `top`, `free` and node_exporter read it.

**58. What is `/sys`?**
sysfs: a virtual filesystem exposing kernel objects – devices, drivers, buses, block queue settings (`/sys/block/sda/queue/scheduler`), network interfaces (`/sys/class/net`), and the cgroup v2 hierarchy (`/sys/fs/cgroup`).

**59. What are cgroups and namespaces?**
cgroups (control groups) **limit and account** resources for groups of processes: CPU (`cpu.max`), memory (`memory.max`), I/O, PIDs. Namespaces **isolate** what a process can see: PID, network, mount, UTS, IPC, user, cgroup, time. Together (plus capabilities, seccomp, overlayfs) they make containers. systemd also uses cgroups for every service.

**60. What is a container, at the Linux level?**
A normal process (or group) running with its own namespaces (own PID 1, network stack, mounts, hostname), resource limits through cgroups, reduced capabilities, a seccomp filter, an LSM profile, and a root filesystem from image layers (overlayfs). It shares the host kernel – unlike a VM.

---

## F. Networking & services

**61. How do you find which process is using a port?**
`ss -ltnp 'sport = :80'` (or `ss -tulpn | grep :80`), `lsof -i :80`, `fuser -v 80/tcp`. Need root to see processes of other users.

**62. `ss` vs `netstat`?**
`netstat` (net-tools) is deprecated and slow on big systems (reads `/proc/net/*`). `ss` (iproute2) uses netlink, is faster, has filters (`state established`, `sport = :443`) and shows more TCP info (`ss -ti`). Similarly `ip` replaces `ifconfig`/`route`.

**63. What is the difference between "Connection refused" and "Connection timed out"?**
Refused: the host answered with TCP RST – it is reachable but nothing listens on the port (or a REJECT rule). Timed out: no answer – packets dropped by a firewall/security group, routing problem, or host down.

**64. How does DNS resolution work on a Linux host?**
App calls `getaddrinfo()` → glibc reads `/etc/nsswitch.conf` (`hosts: files dns`) → `/etc/hosts` → DNS servers from `/etc/resolv.conf` (on Ubuntu the systemd-resolved stub `127.0.0.53`, which forwards to upstream servers from netplan/DHCP) → recursive resolver → root → TLD → authoritative server. Tools: `getent hosts` (app view), `dig`, `resolvectl`.

**65. How do you check open files for a process?**
`ls -l /proc/<pid>/fd`, `lsof -p <pid>`, count: `ls /proc/<pid>/fd | wc -l`, limit: `grep "open files" /proc/<pid>/limits`. Which process has a file open: `lsof /path/file` or `fuser -v /path/file`.

**66. What is ulimit? How do you raise the open files limit for a service?**
Per-process resource limits (soft/hard): `ulimit -a`, `ulimit -n`. For login sessions: `/etc/security/limits.conf` (pam_limits). For systemd services: `LimitNOFILE=65536` in the unit / drop-in, then `daemon-reload` + restart. Verify with `/proc/PID/limits`. System-wide max: `fs.file-max`.

**67. What is sysctl? Give tuning examples.**
Reads/writes kernel parameters in `/proc/sys`. `sysctl -w key=value` (runtime), persist in `/etc/sysctl.d/*.conf` and apply with `sysctl --system`. Examples: `net.core.somaxconn`, `net.ipv4.ip_local_port_range`, `net.ipv4.tcp_tw_reuse`, `net.ipv4.ip_forward`, `vm.swappiness`, `fs.file-max`, `fs.inotify.max_user_watches`.

**68. How do you write a systemd service?**
Create `/etc/systemd/system/app.service` with `[Unit]` (Description, After/Wants), `[Service]` (Type, User, ExecStart with absolute path, Restart=on-failure, Environment/EnvironmentFile, LimitNOFILE), `[Install]` (WantedBy=multi-user.target), then `systemctl daemon-reload && systemctl enable --now app`. Override packaged units with `systemctl edit`.

**69. How do you see logs of a service?**
`journalctl -u app -f`, `-n 100`, `--since "1 hour ago"`, `-p err`, `-b` (this boot); `systemctl status app` shows the last lines. Classic files: `/var/log/syslog` (RHEL `/var/log/messages`), app-specific under `/var/log/`.

**70. cron vs systemd timers?**
cron: simple, `crontab -e`, minimal environment, output via mail. Timers: unit-based, logs in journal, `Persistent=true` catches up missed runs, `RandomizedDelaySec` spreads load across a fleet, dependencies and cgroup limits, easy to run manually (`systemctl start x.service`). Both fine; timers are better for observability.

**71. Explain the cron syntax `*/15 2-4 * * 1-5`.**
Every 15 minutes (0, 15, 30, 45) during hours 2, 3 and 4, every day of month, every month, Monday–Friday.

**72. How does logrotate work?**
Runs daily (systemd timer or cron), reads `/etc/logrotate.conf` and `/etc/logrotate.d/*`, rotates logs by time or size, keeps N copies, compresses. The app must reopen its file after rotation (`postrotate` reload/HUP) – or use `copytruncate`. Test with `logrotate -d`, force with `-f`.

---

## G. Bash & text processing

**73. What do exit codes mean? Name the special ones.**
0 = success, non-zero = failure. 1 general error, 2 misuse/usage error, 126 found but not executable (permission), 127 command not found, 128+N killed by signal N (130 Ctrl+C, 137 SIGKILL/OOM, 143 SIGTERM), 255 out-of-range / ssh error. `$?` holds the last one; `exit 256` wraps to 0.

**74. What does `set -euo pipefail` do?**
`-e`: exit when a command fails (not in `if`/`while` conditions or `&&`/`||` lists). `-u`: error on unset variables (catches typos – think `rm -rf "$DIR/"*` with empty DIR). `-o pipefail`: a pipeline fails if any command in it fails, not only the last. Add `trap ... ERR` for good error messages.

**75. Difference between `$@` and `$*`?**
Quoted `"$@"` expands to each argument as a separate word (preserves arguments with spaces – almost always what you want). `"$*"` joins all arguments into one string separated by the first character of IFS.

**76. Single vs double quotes?**
Single quotes: everything literal. Double quotes: variables `$x`, command substitution `$(...)` and `\` escapes are expanded, but no word splitting/globbing. Always double-quote variables.

**77. `[ ]` vs `[[ ]]`?**
`[` is the POSIX `test` command – needs careful quoting. `[[ ]]` is a bash keyword: no word splitting, supports `&&`, `||`, pattern matching `==` and regex `=~`. Use `[[ ]]` in bash scripts, `[ ]` in `/bin/sh` scripts.

**78. What is `2>&1`? Why does order matter?**
Redirect stderr (fd 2) to wherever stdout (fd 1) currently points. `cmd > file 2>&1` → both go to file. `cmd 2>&1 > file` → stderr goes to the terminal (old stdout), only stdout to file. Bash shortcut: `&> file`.

**79. What is a here-document?**
A way to feed multi-line input to a command inside a script: `cat <<EOF ... EOF`. With `<<'EOF'` no expansion happens; `<<-EOF` strips leading tabs. Used to write config files or run remote commands (`ssh host bash <<'EOF'`).

**80. How do you get the top 10 IPs from an access log?**
`awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10`. (`uniq` only counts **adjacent** lines – sort first.)

**81. sed vs awk vs grep?**
grep: search/filter lines by pattern. sed: stream editor – substitute/delete/insert lines (`sed -i 's/a/b/g'`). awk: a small language for field/column processing, conditions, sums, arrays (`awk -F: '$3>=1000{print $1}'`).

**82. What does `xargs` do? Why `-print0`/`-0`?**
Builds command lines from stdin (`find ... | xargs rm`), can parallelise (`-P`). `find -print0 | xargs -0` uses NUL separators so file names with spaces/newlines are safe. Alternative: `find ... -exec cmd {} +`.

**83. How do you debug a bash script?**
`bash -x script.sh` or `set -x` (prints each command after expansion), `set -v`, `trap 'echo "line $LINENO"' ERR`, `shellcheck script.sh` for static analysis.

---

## H. Scenario questions – model answers

**S1. "A web server is down." Walk me through it.**
"First scope: is it one server or all, since when, any change? Check from the user side (`curl -v` – DNS, connect, TLS, HTTP code). On the server: `systemctl status nginx` and `journalctl -u nginx` for the error; `ss -ltnp` to see if it listens; `nginx -t` for config; then resources – `df -h` (full disk often kills services), `free -h`, `dmesg` for OOM; firewall/security group if it listens but is unreachable. Fix the cause, restart, verify with curl and monitoring, then write down the root cause and add an alert/automation."

**S2. "Disk is 95% full on /var at 3 AM."**
"Check `df -h` and `df -i`, find the culprit with `du -xh --max-depth=2 /var | sort -h` – usually logs, journal, docker images or a core dump. Quick, safe actions: truncate or compress huge logs, `journalctl --vacuum-size`, remove old rotated logs/packages; check `lsof +L1` for deleted-but-open files. If it's real growth, extend the LV online with `lvextend -r`. Next day: fix logrotate/retention and use a `predict_linear` alert so we're warned hours before."

**S3. "Server load is 50 but CPU is mostly idle."**
"On Linux load includes D-state tasks, so this is almost always I/O. `vmstat 1` shows high `b` and `wa`, `ps -eo stat,pid,wchan,cmd | grep ^D` shows which processes are blocked and where, `iostat -xz 1` shows device latency, and `dmesg` shows disk or NFS errors ('server not responding'). Fix the storage side – NFS server, failing disk, saturated SAN/Ceph – the processes can't be killed until the I/O completes."

**S4. "An application keeps getting killed every few hours."**
"Check how it dies: `systemctl status` / `journalctl -u` for exit code – 137 means SIGKILL; `journalctl -k | grep -i oom` confirms the OOM killer and tells me if it's the cgroup limit or the host. Then I look at the memory graph: a steady ramp = leak → give developers the evidence (heap dump), temporarily raise the limit or schedule restarts; if it's legit peak usage → right-size the limit. Also check `oom_score_adj` so critical system daemons aren't chosen."

**S5. "You can't SSH into a server."**
"Is it the network or SSH? `ping` / `nc -zv host 22` – timeout means firewall/routing/host down, refused means sshd not listening. If the port answers, `ssh -vvv` shows where it fails: host key, auth methods, key offered. On the server via console: `journalctl -u ssh` – often permissions on `~/.ssh`, wrong owner, `AllowUsers`, account locked/expired, disk full, or a broken `sshd_config` (check with `sshd -t`). In OpenStack I'd use the console or rescue mode, and check security groups."

**S6. "A cron job didn't run last night."**
"Did cron start it? `journalctl -u cron` (or /var/log/cron on RHEL) shows a CMD line per run. If not: syntax, wrong user field, file name in cron.d, server was down at that time. If it ran but failed: environment – PATH, no profile, sh vs bash, `%` not escaped, relative paths. I reproduce with `env -i` and always log output. For important jobs I'd move to a systemd timer with `Persistent=true` and alert if the job's last-success timestamp is too old."

**S7. "Users report intermittent slowness on one of many edge servers."**
"Compare this server with its peers in Grafana: CPU, steal time, disk latency, network errors/retransmits, connection counts. On the box: 60-second checklist; `ip -s link` and `ethtool -S` for NIC drops; `ss -s` for socket states; `sar` history to correlate with the slow periods; `dmesg` for hardware errors. If it is hardware or noisy neighbours, drain it from the load balancer first, then investigate – user traffic shouldn't wait for my debugging."

**S8. "After a reboot, a filesystem is missing / server is in emergency mode."**
"Console in. Emergency mode is usually a bad `/etc/fstab` line or a failed fsck. `journalctl -xb` shows which mount unit failed. Remount root rw, fix the entry (correct UUID from `blkid`, add `nofail` for non-critical disks), `systemctl daemon-reload`, `mount -a` to test, then reboot. Afterwards: always `findmnt --verify` before reboot and manage fstab via Ansible."

**S9. "You need to apply a sysctl or config change to 2,000 servers."**
"Test it on one canary and measure; then Ansible with `serial` batches (e.g. 1%, 10%, 50%, 100%), health checks between batches and `max_fail_percentage` so it stops automatically; idempotent tasks (`ansible.posix.sysctl` writes `/etc/sysctl.d/` and applies it); keep a rollback playbook; watch dashboards/alerts during rollout; record the change in the change-management ticket."

**S10. "How would you monitor a Linux fleet?"**
"node_exporter on every host → Prometheus (CPU, memory available, disk space and inodes with `predict_linear`, load vs cores, network errors, NTP offset, systemd unit state, OOM kills, file descriptors), Alertmanager for routing/grouping/inhibition, Grafana dashboards. Logs via Fluent Bit to central storage. Blackbox exporter for external checks (HTTP, DNS, TCP). Alerts must be actionable and link to a runbook; page only for user-impacting symptoms, ticket for the rest."

---

## I. Quick-fire one-liners

| Question | Answer |
|---|---|
| Check kernel version | `uname -r` |
| Check OS version | `cat /etc/os-release` |
| How long is the server up? | `uptime` / `uptime -p` |
| Number of CPUs | `nproc` / `lscpu` |
| Memory available | `free -h` (look at `available`) |
| Disk space / inodes | `df -h` / `df -i` |
| Biggest dirs | `du -xh --max-depth=1 / \| sort -h` |
| Files > 1 GB | `find / -xdev -type f -size +1G` |
| Deleted but open files | `lsof +L1` |
| Who uses port 443 | `ss -ltnp 'sport = :443'` |
| All listening ports | `ss -tulpn` |
| Process tree | `pstree -p` / `ps -ef --forest` |
| Top memory processes | `ps aux --sort=-rss \| head` |
| Kill all processes by name | `pkill nginx` / `killall nginx` |
| Find a process' open files | `lsof -p PID` |
| Find a process' limits | `cat /proc/PID/limits` |
| Find which package owns a file | `dpkg -S /path` / `rpm -qf /path` |
| List failed services | `systemctl --failed` |
| Logs since 1 hour, errors only | `journalctl --since "1 hour ago" -p err` |
| Kernel messages with time | `dmesg -T` / `journalctl -k` |
| Who is logged in | `who` / `w` |
| Last logins / reboots | `last` / `last -x reboot` |
| Check DNS | `dig +short name` / `getent hosts name` |
| Default route | `ip r` / `ip route get 8.8.8.8` |
| Test a TCP port | `nc -zv host 443` |
| HTTP timing | `curl -o /dev/null -s -w '%{time_total}\n' URL` |
| Exit code of last command | `echo $?` |
| Exit code 127 / 126 / 137 | not found / not executable / SIGKILL (OOM) |
| Signal of Ctrl+C / Ctrl+Z | SIGINT (2) / SIGTSTP (20) |
| Default signal of `kill` | SIGTERM (15) |
| Octal of `rwxr-x---` | 750 |
| Default perms with umask 022 | files 644, dirs 755 |
| SUID / SGID / sticky octal | 4000 / 2000 / 1000 |
| Make file immutable | `chattr +i file` |
| Add user to group | `usermod -aG group user` |
| Check sudo rights | `sudo -l` |
| Validate sudoers | `visudo -c` |
| Validate sshd config | `sshd -t` |
| Validate nginx config | `nginx -t` |
| Validate fstab | `findmnt --verify` + `mount -a` |
| Reload systemd units | `systemctl daemon-reload` |
| Enable + start | `systemctl enable --now svc` |
| Set kernel param permanently | file in `/etc/sysctl.d/` + `sysctl --system` |
| Raise nofile for a service | `LimitNOFILE=` in unit/drop-in |
| Grow LV + FS | `lvextend -r -L +5G /dev/vg/lv` |
| Is it cgroup v2? | `stat -fc %T /sys/fs/cgroup` → `cgroup2fs` |
| Enter container network ns | `nsenter -t PID -n ip a` |
| SELinux mode | `getenforce` |
| Clock sync status | `timedatectl` / `chronyc tracking` |
| Count lines with "error" | `grep -ci error file` |
| Replace text in file | `sed -i 's/old/new/g' file` |
| Print 2nd column | `awk '{print $2}'` |
| Unique sorted count | `sort \| uniq -c \| sort -rn` |
| Run every 5 min (cron) | `*/5 * * * *` |
| Load average meaning | avg # of R + D tasks over 1/5/15 min |
| Zombie fix | reap/restart the parent |

---

Next: [05 Cheat Sheet](./05_Linux_Cheat_Sheet.md) for the morning revision.
