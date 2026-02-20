# Computing Basics — Notes

## Overview

This module introduced practical system concepts required for day-to-day engineering work: users, permissions, processes, and ports.

Understanding these helps debug real-world issues like:
- Port already in use
- Permission denied
- Background processes
- Non-executable scripts

---

## 1. User Identity

Command used:


whoami


Purpose:
Identifies the current logged-in user.

Checked home directory:


echo $HOME


This confirms user context and environment boundaries.

---

## 2. Processes

A process is a running program.

Listed processes using:


ps
ps aux


Observed system processes such as:
- bash
- systemd
- python (when server was running)

Processes have:
- PID (Process ID)
- Owner
- CPU & memory usage

---

## 3. File Permissions

Checked permissions using:


ls -l


Example permission:


-rwxr-xr--


Breakdown:
- First character → file type
- rwx → owner permissions
- r-x → group permissions
- r-- → others permissions

Modified permissions using:


chmod +x hello.sh


This allowed script execution.

---

## 4. Creating and Running a Script

Created:


hello.sh


Added:


echo "Hello World"


Made executable:


chmod +x hello.sh


Executed using:


./hello.sh


Understanding executable permission is critical in development workflows.

---

## 5. Ports and Servers

Started a local server:


python3 -m http.server 8000


Accessed via:

http://localhost:8000

A port is a communication endpoint where a process listens for network requests.

---

## 6. Inspecting and Killing Processes

Found process using:


ps aux | grep 8000


Killed process using:


kill <PID>


Confirmed port became free after stopping the process.

---

## 7. Port Conflict Simulation

Started server on port 3000.
Attempted to start another server on same port.

Observed error indicating port already in use.

This demonstrates how operating systems prevent multiple processes from binding to the same port.

---

## Safety Awareness

### Why sudo should be used carefully:
- Grants root privileges.
- Can modify system files.
- Increases risk of accidental system damage.

Understanding privilege boundaries is essential for secure system operation.

---

## Key Takeaways

- A process is a running program.
- Ports allow servers to communicate.
- Permissions control execution rights.
- PID helps identify and stop programs.
- System literacy improves debugging confidence.
