# Linux: Quick Revision Notes

_Updated through Day 1._

## 1. Linux basics (Day 1)

**Definitions**
- **Kernel:** core program between hardware and apps. Manages CPU (processes), memory, files/disk, network/devices.
- **OS:** kernel + system tools/libraries + shell (+ often a GUI). Windows (NT kernel), macOS (XNU), Ubuntu (Linux kernel) are all OSes.
- **Linux (strictly):** only the kernel. "Linux OS" in daily speech = a distro using that kernel.
- **System call:** a request from a user-space program to the kernel (`open`, `read`, `write`). Apps can't touch hardware directly; the kernel checks permissions first ("Permission denied" comes from here).
- **File descriptor:** number the kernel returns for an open file (`= 3` in strace).

**Why Linux for servers:** free, open source, stable, lightweight (no GUI), secure, scriptable/automatable. Powers cloud, containers, Kubernetes nodes.

## 2. Distros

- **Distro** = kernel + tools + package manager + defaults + support.

| Family | Examples | Package mgr | Format |
|---|---|---|---|
| Debian | Debian, Ubuntu | `apt`, `dpkg` | `.deb` |
| Red Hat | RHEL, Rocky, Alma, CentOS Stream, Fedora, Amazon Linux | `dnf`/`yum`, `rpm` | `.rpm` |
| Other | Alpine (tiny, Docker), Arch, SUSE | `apk`, `pacman`, `zypper` | varies |

- **Ubuntu vs RHEL:** Ubuntu is free, big community, fast releases. RHEL is paid support, enterprise/regulated, very stable. Mostly differ in package commands.
- **LTS:** Long Term Support, about 5 years of security/bug fixes, so no forced OS upgrade every 6–9 months. Use LTS in production.

## 3. Shell

- **Terminal:** window that displays text. **Shell** (bash): reads commands, asks kernel to run them. **Kernel:** checks permissions, allocates resources, starts the process.
- **Command anatomy:** `ls -l /etc` = command `ls`, option `-l`, argument `/etc`.
- **Flow:** prompt → shell parses → searches `$PATH` → kernel starts process → output → exit code → prompt.
- **Exit code:** `0` = success, non-zero = failure. `ls` returns `2` on a missing path. CI/CD uses exit codes to pass/fail steps.
- **"command not found":** program not in any `$PATH` directory (not installed, not in PATH, or typo). Suggestions are Ubuntu's `command-not-found` helper.

## Commands

| Command | Purpose |
|---|---|
| `uname -a` | kernel name/version/arch |
| `whoami` / `pwd` | current user / current directory |
| `cat /etc/os-release` | distro name, version, `ID_LIKE` (family) |
| `which cmd` | path of a command (is it installed?) |
| `man cmd` | manual (`q` to quit) |
| `echo $SHELL` / `echo $PATH` | current shell / command search dirs |
| `echo $?` | exit code of previous command |
| `cmd1; cmd2` | run sequentially (not `cmd1 cmd2`, the second becomes an argument) |
| `strace -e trace=openat cmd` | show a program's system calls |

## $PATH and case sensitivity
- `$PATH` = colon-separated directories searched **left to right**; first match wins. Typical: `/usr/local/bin`, `/usr/bin`, `/bin`.
- WSL appends Windows directories (`/mnt/c/...`) so Windows programs like `notepad.exe` run from Linux.
- Linux is **case-sensitive**: `$PATH` ≠ `$path`; `Notes.txt` ≠ `notes.txt`. An undefined variable expands to empty, silently.
- `printenv PATH` prints it directly.

## WSL2 notes
- WSL2 runs a real Linux kernel (`...microsoft-standard-WSL2`).
- `/mnt/c/...` is your Windows drive: slow, odd permissions. Practise in `~` (`cd ~`).

## Common mistakes
- Typing two commands on one line without `;`, so the second becomes arguments.
- Assuming every exit failure is `1`. Codes vary by program.
- Assuming "Linux servers have a UI". Most have none.
- Using `apt` on RHEL or `dnf` on Ubuntu.
- Working in `/mnt/c` instead of `~`.

## Interview Q&A (short answers)
- **Kernel vs OS?** Kernel is the core managing hardware resources. OS is kernel + tools + shell (+ GUI).
- **Is Linux an OS?** Strictly a kernel. Distros like Ubuntu are the OS.
- **Why can't apps access hardware directly?** Protection. Only the kernel touches hardware, via system calls, after permission checks.
- **Ubuntu vs RHEL?** Debian vs Red Hat family; `apt` vs `dnf`; community vs paid enterprise support.
- **What is LTS?** About 5 years of updates; stability for production.
- **Terminal vs shell?** Terminal displays text. Shell interprets commands.
- **What does exit code 0 mean?** The last command succeeded.
- **"command not found"?** Command isn't in `$PATH` (not installed, wrong path, or typo).

## Troubleshooting commands
`uname -a`, `cat /etc/os-release`, `which <cmd>`, `echo $PATH`, `echo $?`, `strace <cmd>`
