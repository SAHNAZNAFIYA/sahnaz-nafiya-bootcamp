# Shell Basics — Notes

## Overview

In this module, I practiced essential shell commands required for daily development work. The goal was to become comfortable navigating the filesystem, managing files, inspecting content, and combining commands efficiently.

---

## Navigation

Commands used:

- `pwd` → Shows current working directory.
- `ls` → Lists files and folders.
- `cd` → Changes directory (absolute and relative paths).

Understanding absolute vs relative paths improved my confidence navigating projects.

---

## File & Folder Operations

Commands practiced:

- `mkdir` → Create directories.
- `touch` → Create files.
- `mv` → Rename or move files.
- `cp` → Copy files.
- `rm` → Delete files safely.

These commands form the foundation of file management in Linux environments.

---

## Writing & Inspecting Files

Used redirection operators:

- `>` → Overwrite file content.
- `>>` → Append to file.

File inspection commands:

- `cat` → Display file contents.
- `less` → View file interactively.
- `head` → View first lines.
- `tail` → View last lines.
- `wc -l` → Count lines.

---

## Searching & Pipes

Used:

- `grep` → Search for patterns inside files.
- `|` (pipe) → Pass output of one command as input to another.

Example:


cat log.txt | grep ERROR | wc -l


This helped combine commands to process data efficiently.

---

## History & Productivity

- `history` → View previous commands.
- `Ctrl + R` → Reverse search command history.
- Created alias in `.bashrc` for faster navigation.

Using history prevents retyping long commands and improves speed.

---

## Safety Awareness

### Why `rm -rf` is dangerous:
- Recursively deletes files and folders.
- Can wipe critical system directories.
- No recovery if misused.

### Why unnecessary `sudo` should be avoided:
- Executes commands as root.
- Can modify system files.
- Increases risk of accidental damage.

---

## Mini Data Playground

Created:


~/work/data-playground


Added sample log files and practiced:

- Counting lines (`wc -l`)
- Searching specific words (`grep`)
- Viewing first and last entries (`head`, `tail`)

This exercise reinforced stream-based command chaining and data inspection.

---

## Key Takeaways

- The shell is a powerful productivity tool.
- Small commands can be combined to solve complex tasks.
- Safety and discipline are critical when working in the terminal.
- Comfort with CLI is essential for professional engineering workflows.
