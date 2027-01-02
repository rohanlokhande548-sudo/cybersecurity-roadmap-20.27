# Day 02 — Files and Directories Operations

> **Date:** January 2, 2027  
> **Track:** Week 1 · Beginner Linux Module  
> **Commands Covered:** `touch`, `mkdir`, `cat`, `less`, `cp`, `mv`, `rm` (`rmdir`)  
> **Objective:** Practise creating, inspecting, copying, moving, and safely deleting files and directories from the Linux CLI.

---

## Table of Contents

- [Quick Reference](#quick-reference)
- [1. Creating Directories (`mkdir`)](#1-creating-directories-mkdir)
- [2. Creating & Timestamping Files (`touch`)](#2-creating--timestamping-files-touch)
- [3. Viewing & Writing Files (`cat` vs. `less`)](#3-viewing--writing-files-cat-vs-less)
- [4. Copying Files & Directories (`cp`)](#4-copying-files--directories-cp)
- [5. Moving & Renaming (`mv`)](#5-moving--renaming-mv)
- [6. Safely Deleting Files & Directories (`rm` & `rmdir`)](#6-safely-deleting-files--directories-rm--rmdir)
- [7. Hands-On Practice Lab](#7-hands-on-practice-lab)
- [8. Common Mistakes & Safety Checklist](#8-common-mistakes--safety-checklist)
- [9. Quick Self-Check](#9-quick-self-check)

---

## Quick Reference

| Command | Primary Action | Essential Safe Flags | Typical Example |
| :--- | :--- | :--- | :--- |
| `mkdir` | Create directories | `-p` (nested parents), `-v` (verbose) | `mkdir -p lab/drafts lab/archive` |
| `touch` | Create empty file or update timestamp | `-c` (do not create if missing) | `touch notes.txt todo.txt` |
| `cat` | Print file contents / quick write | `-n` (line numbers), `-A` (non-printing chars) | `cat -n notes.txt` |
| `less` | Page large files interactively | `-N` (line numbers), `-S` (no line wrap) | `less /var/log/syslog` |
| `cp` | Copy files or directories | `-i` (confirm overwrite), `-r` (recursive), `-p` (preserve metadata) | `cp -ri src_dir/ backup_dir/` |
| `mv` | Move or rename files/directories | `-i` (confirm overwrite), `-n` (no clobber), `-v` | `mv -i draft.txt final.txt` |
| `rmdir` | Remove **empty** directories only | `-p` (remove empty parent chain) | `rmdir empty_folder` |
| `rm` | Permanently delete files/directories | `-i` (confirm each), `-I` (confirm batch), `-r` (recursive) | `rm -i temp.txt` |

---

## 1. Creating Directories (`mkdir`)

`mkdir` (make directory) creates one or more directories in the specified path.

```bash
# Create a single directory in the current location
mkdir projects

# Create multiple sibling directories at once
mkdir drafts archive logs

# Create nested directories in one command (-p creates missing parents)
mkdir -p lab/2027/jan/logs

# Print confirmation for each created directory (-v)
mkdir -pv lab/2027/jan/scripts
```

> [!TIP]
> Without `-p`, `mkdir a/b/c` fails with `No such file or directory` if `a` or `a/b` does not exist yet. Using `mkdir -p` is also idempotent—it does not fail if the directory already exists.

---

## 2. Creating & Timestamping Files (`touch`)

`touch` creates an empty (0-byte) file if the target does not exist, or updates its access and modification timestamps (`mtime`/`atime`) if it already exists.

```bash
# Create one or multiple empty test files
touch test1.txt test2.txt notes.md

# Create a sequence of test files using brace expansion
touch sample_{1..3}.log

# Update timestamps only if the file already exists (-c / --no-create)
touch -c existing.txt
```

> [!NOTE]
> Running `touch` on an existing file **does not erase or modify its contents**—it only updates the timestamps.

---

## 3. Viewing & Writing Files (`cat` vs. `less`)

### `cat` (Concatenate & Print)

Best for **short files**, combining multiple files, or quickly writing small test notes.

```bash
# Display file contents
cat notes.txt

# Display with line numbers (-n)
cat -n notes.txt

# Reveal hidden characters, tabs (^I), and trailing spaces ($) — useful for spotting odd formatting
cat -A script.sh

# Write multi-line text into a new file (overwrites existing content)
cat > memo.txt
# Type lines here, then press Enter and Ctrl+D (EOF) to save

# Append lines to an existing file without overwriting
cat >> memo.txt
```

> [!WARNING]
> Redirecting with `>` overwrites the destination file immediately without warning. Use `>>` whenever you want to append.

### `less` (Interactive Pager)

Best for **long files** (configuration files, system logs, wordlists). Unlike `cat`, `less` loads content page by page without flooding the terminal scrollback.

```bash
# Open a file in the pager
less welcome.txt

# Open with line numbers (-N) and without wrapping long lines (-S)
less -NS sample.log
```

**Essential `less` Navigation Keys:**

| Key | Action |
| :--- | :--- |
| `Space` / `PageDown` | Scroll down one screen |
| `b` / `PageUp` | Scroll up one screen |
| `j` / `Down Arrow` | Scroll down one line |
| `k` / `Up Arrow` | Scroll up one line |
| `g` / `G` | Jump to start (`g`) or end (`G`) of file |
| `/pattern` | Search forward (`n` = next match, `N` = previous match) |
| `q` | Quit `less` and return to shell |

> [!TIP]
> **Security Habit:** Always prefer `less` over `cat` when inspecting unfamiliar files or large logs—`cat` on binary data or huge logs can garble your terminal session or flood output.

---

## 4. Copying Files & Directories (`cp`)

`cp` copies files or directory trees from source to destination while keeping the original intact.

```bash
# Copy a file to a new filename
cp notes.txt notes.bak

# Copy a file into an existing directory (keeps original filename)
cp notes.txt backup/

# Copy multiple files into a directory
cp file1.txt file2.txt backup/

# Prompt before overwriting an existing destination file (-i)
cp -i notes.txt backup/notes.txt

# Copy an entire directory recursively (-r)
cp -r drafts/ drafts_backup/

# Preserve timestamps, permissions, and ownership (-p) or archive mode (-a)
cp -rp drafts/ drafts_archive/
```

> [!NOTE]
> Copying a directory without `-r` (or `-R`) fails with: `cp: -r not specified; omitting directory '...'`.

---

## 5. Moving & Renaming (`mv`)

`mv` moves files/directories to a new path or renames them in place. Unlike `cp`, `mv` works on directories without `-r`.

```bash
# Rename a file in the same directory
mv old_name.txt new_name.txt

# Move a file into another directory
mv new_name.txt archive/

# Move and rename in one step
mv draft.txt archive/final_v1.txt

# Rename or move a directory
mv drafts_backup/ old_drafts/

# Safer moves: prompt before overwriting (-i) or never overwrite (-n)
mv -i report.txt archive/
mv -n report.txt archive/
```

> [!WARNING]
> Adding a trailing slash on the destination (`mv file.txt target_dir/`) tells Linux that `target_dir` **must** already exist as a directory. If it does not exist, `mv` fails instead of silently renaming `file.txt` to `target_dir`.

---

## 6. Safely Deleting Files & Directories (`rm` & `rmdir`)

In Linux CLI, `rm` unlinks files **directly and permanently**—there is no Recycle Bin or Trash recovery by default.

```bash
# Remove an empty directory safely (fails if any file/hidden file remains)
rmdir empty_folder

# Interactive delete: prompt (y/n) before deleting each file
rm -i test1.txt test2.txt

# Prompt once when deleting more than 3 files or recursively
rm -I *.tmp

# Safely remove a directory and its contents with confirmation
rm -ri test_folder/

# Verbose output showing each removed item
rm -iv old_note.txt
```

> [!CAUTION]
> Avoid running `rm -rf` blindly—especially with wildcards (`*`), spaces in variable names, or elevated (`sudo`) privileges. Always inspect what will be matched first using `ls`:
> ```bash
> ls -la target_dir/    # 1. Verify exact contents first
> rm -ri target_dir/    # 2. Confirm deletion interactively
> ```

---

## 7. Hands-On Practice Lab

Run this end-to-end drill inside an isolated practice folder (`~/linux-day2-lab`) so real files stay untouched:

```bash
# Step 1: Build a practice workspace
mkdir -p ~/linux-day2-lab/drafts ~/linux-day2-lab/backup
cd ~/linux-day2-lab

# Step 2: Create empty test files and write sample content
touch drafts/temp1.tmp drafts/temp2.tmp
cat > drafts/sample.txt << 'EOF'
Line 1: Linux file operations practice
Line 2: Always inspect before deleting
Line 3: Use less for large logs
EOF

# Step 3: Inspect the file and directory state
cat -n drafts/sample.txt
less drafts/sample.txt       # Press q to exit
ls -la drafts/

# Step 4: Copy a file and an entire folder safely
cp -iv drafts/sample.txt backup/sample.bak
cp -rv drafts/ drafts-copy/

# Step 5: Rename and move test files
mv -v drafts/temp1.tmp drafts/notes.tmp
mv -iv drafts/notes.tmp backup/

# Step 6: Verify contents, then clean up safely
ls -la drafts/ drafts-copy/ backup/
rm -iv drafts/temp2.tmp
rm -ri drafts-copy/
```

**Expected final structure before cleanup:**

```text
~/linux-day2-lab/
├── backup/
│   ├── notes.tmp
│   └── sample.bak
├── drafts/
│   ├── sample.txt
│   └── temp2.tmp
└── drafts-copy/
    ├── sample.txt
    ├── temp1.tmp
    └── temp2.tmp
```

---

## 8. Common Mistakes & Safety Checklist

- **Accidental overwrite with `>` / `cp` / `mv`:** Use `-i` (`cp -i`, `mv -i`) or `-n` (`--no-clobber`) when working near important files.
- **Hidden dotfiles missed by `ls`:** Always check with `ls -la` before assuming a folder is empty; `rmdir` will reject directories that still contain hidden files like `.gitkeep` or `.env`.
- **Unintended wildcard expansion (`*`):** Test wildcard patterns with `ls *.log` or `echo rm *.log` before executing `rm`.
- **Preserving timestamps during analysis:** Use `cp -p` when duplicating evidence/logs for inspection so original modification timestamps are not replaced with the current time.

---

## 9. Quick Self-Check

1. What is the difference between `mkdir a/b/c` and `mkdir -p a/b/c`?
2. Does `touch existing.txt` erase the text inside `existing.txt`?
3. Why is `less` preferred over `cat` for reading `/var/log/` files?
4. Which flag is required to copy a non-empty directory with `cp`, and why does `mv` not need it?
5. What happens if you run `rmdir logs/` when `logs/` still contains a hidden `.keep` file?