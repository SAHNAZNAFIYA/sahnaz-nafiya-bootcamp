# Foundations — Notes
Author: Sahnaz Nafiya J  
Bootcamp Track: Full Stack  
Environment: Ubuntu 24.04 LTS (VM)

---

## 01 — Motivation & Professional Mindset

This bootcamp emphasizes disciplined practice over passive learning. The focus is on:

- Daily progress
- Structured workflows
- Real-world engineering habits
- Tool proficiency
- Clear documentation

Key mindset shift:
Move from theory-heavy learning to execution-driven problem solving.

---

## 02 — Development Environment Setup

### Environment Choice

- Ubuntu 24.04.4 LTS (Linux VM)
- Oracle VirtualBox
- 50GB Disk (Dynamic)
- 15GB RAM allocated

Reason:
To simulate production-like Unix environments and maintain system isolation from host OS.

---

### Filesystem Organization

Structured workspace:

- `~/work` → Projects
- `~/scratch` → Experiments
- `~/notes` → Learning logs
- `~/bin` → Custom scripts

This improves clarity and separation of concerns.

---

### Core Tool Installation

Installed:

- build-essential
- curl
- git
- nvm
- Node (LTS)
- pnpm
- jq
- pandoc

This establishes a production-ready development environment.

---

## 03 — Git & GitHub

Key Learnings:

- Configured Git identity and SSH authentication.
- Initialized repository at project root.
- Practiced branching and merge workflow.
- Created annotated tag `v0.1.0`.
- Understood binary file discipline.
- Explored `git log`, `git diff`, `git show`.

Git provides structured change tracking and release discipline.

---

## 04 — Shell Basics

Practiced:

- Filesystem navigation
- File creation and manipulation
- grep, pipes, and redirection
- history and reverse search
- alias creation
- Safety awareness (`rm -rf`, unnecessary sudo)
- Mini data-playground exercise

The shell is now comfortable for daily engineering use.

---

## 05 — Computing Basics

Learned practical system-level fundamentals:

- Identified current user (`whoami`)
- Verified environment context (`echo $HOME`)
- Inspected running processes (`ps`, `ps aux`)
- Created and executed shell scripts using `chmod +x`
- Understood Linux file permissions (`rwx`)
- Started local HTTP servers on specific ports
- Identified process IDs (PID)
- Killed running processes cleanly
- Simulated port conflicts
- Practiced safe privilege usage (avoiding unnecessary sudo)

This module strengthened operational literacy required for backend and cloud environments.

---

## Reflection

The foundations phase improved:

- CLI confidence
- Version control discipline
- File and process management understanding
- Port-level debugging awareness
- Structured repository organization

System workflow is now aligned with professional engineering standards.
