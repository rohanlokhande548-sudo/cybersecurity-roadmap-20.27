# 01 — Networking Notes
    
    # Day 01 — OS Basics & Linux Navigation

- **Date:** Jan 1  
- **Environment:** Ubuntu 26.04.1 LTS on Windows Subsystem for Linux (WSL2)  
- **Topics:** Operating System fundamentals, terminal navigation (`pwd`, `ls -la`, `cd`, `man`), and exploring `/`, `/home`, `/etc`, and `/var/log`.

---

## 1. Operating System Basics

An Operating System (OS) acts as the bridge between hardware and the user:

1. **Hardware:** Physical resources (CPU, RAM, disk, network).
2. **Kernel (Linux):** The core of the OS. It manages CPU scheduling, memory, hardware access, and file permissions.
3. **Shell (Bash) & Terminal:**
   - The **Terminal** is the application window on screen.
   - The **Shell (`bash`)** is the command-line interpreter running inside it that reads commands and passes requests to the kernel.
4. **WSL (Windows Subsystem for Linux):** Runs a real Linux environment alongside Windows. Windows drives are mounted under `/mnt/` (for example, `C:\` is `/mnt/c` and `D:\` is `/mnt/d`).

### Key Mental Model: Windows vs. Linux Filesystem
- **Windows** uses separate drive roots (`C:\`, `D:\`) with backslashes (`\`).
- **Linux** uses **one single inverted tree** starting at `/` (**root**) with forward slashes (`/`).
- Linux commands and filenames are **case-sensitive** (`Downloads` ≠ `downloads`).

---

## 2. Essential Linux Navigation Commands

| Command | Meaning | Purpose | Example |
| :--- | :--- | :--- | :--- |
| `pwd` | Print Working Directory | Displays your current full path from `/` | `pwd` → `/home/<username>` |
| `ls` | List | Lists visible files and directories | `ls` |
| `ls -la` | List Long + All | Shows permissions, owners, sizes, and hidden `.` files | `ls -la` |
| `cd` | Change Directory | Moves between directories | `cd /etc` |
| `man` | Manual | Opens the built-in documentation for a command | `man ls` |

### Useful `cd` Shortcuts
- `cd ~` or `cd` → Return to your home directory (`/home/<username>`)
- `cd ..` → Move up one parent directory
- `cd ../..` → Move up two levels
- `cd -` → Switch back to the previous directory
- `cd /` → Jump to the root directory
- **`Tab` key** → Auto-complete directory and file names to prevent typos

### Decoding `ls -la` Output
```text
drwxr-xr-x  2  root  root  4096  Aug 27 14:12  apt
-rw-r--r--  1  root  root   105  Jan  1 10:00  os-release
lrwxrwxrwx  1  root  root    16  Aug 27 14:11  vconsole.conf -> default/keyboard
```
- **1st character (File Type):** `d` = directory, `-` = regular file, `l` = symbolic link (shortcut)
- **Next 9 characters (`rwxr-xr-x`):** Permissions for **Owner** (`rwx`), **Group** (`r-x`), and **Others** (`r-x`)
  - `r` = read, `w` = write, `x` = execute / enter directory
- **Owner & Group:** Who owns the item (e.g., `root root` for system files)
- **Hidden Files (`.`):** Files starting with a dot (like `.bashrc` and `.profile`) are hidden from plain `ls` and revealed with `-a`
- **`.` and `..`:** `.` represents the current directory; `..` represents the parent directory

### Navigating `man` Pages (Pager Controls)
- `Space` / `b` → Scroll down / up one full page
- `↓` / `↑` → Scroll down / up one line
- `/keyword` + `Enter` → Search inside the manual (`n` for next match)
- `q` → Quit back to the shell prompt *(if manuals are minimized, use `<command> --help`)*

---

## 3. Core Linux Directories Explored

| Directory | Role | Notable Files / Subfolders | Why It Matters in Cybersecurity |
| :--- | :--- | :--- | :--- |
| **`/`** *(Root)* | Top of the entire Linux filesystem tree | `etc/`, `home/`, `var/`, `bin/`, `mnt/` | Starting point for mapping every file, mount, and binary on a host |
| **`/home`** | Personal directories for standard users (`~`) | `/home/<username>`, `.bashrc`, `.profile`, `.ssh/` | Houses user scripts, shell history, and SSH keys (`.ssh/`) |
| **`/etc`** | System-wide configuration files (owned by `root`) | `passwd`, `shadow`, `sudoers`, `ssh/`, `hosts`, `os-release` | Critical for auditing user accounts, `sudo` privileges, SSH rules, and OS version |
| **`/var/log`** | Variable data — system & service logs | `dpkg.log`, `apt/`, `auth.log`, `syslog` | Primary source for incident response, login auditing, and troubleshooting |

---

## 4. Hands-On Practice Log & Key Takeaways

### Commands Practiced
```bash
pwd               # Verified starting path: /home/<username>
ls                # Returned empty on a fresh home folder (dotfiles hidden)
ls -la            # Revealed hidden config files (.bashrc, .profile)
cd / && ls -la    # Explored top-level root filesystem and /mnt/ WSL bridge
cd /etc && ls -la # Inspected system configs and root ownership
cd /var/log       # Checked system and package logs
ls -la
man ls            # Read manual documentation and exited with 'q'
cd && pwd         # Returned cleanly to /home/<username>
```

### Key Takeaways ("Aha!" Moments)
1. **Silence means success in Linux:** Commands like `cd /etc` don’t print a confirmation message—the updated path in the prompt (`...:/etc$`) confirms the move.
2. **A seemingly empty folder isn't always empty:** Running plain `ls` hides dotfiles (`.`), while `ls -la` reveals hidden configuration files and permissions.
3. **Syntax precision matters:** Linux requires spaces between commands and flags/paths (`ls -la`, `cd /etc`), forward slashes (`/`), and exact capitalization.

