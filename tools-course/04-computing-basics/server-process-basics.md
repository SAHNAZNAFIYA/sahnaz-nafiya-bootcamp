# Mini Server Investigation

## Scenario

Started a Python HTTP server on port 5000:


python3 -m http.server 5000


Verified in browser:
http://localhost:5000

---

## Investigation

### 1. Identify Process ID

Used:


ps aux | grep 5000


Observed:
- Process ID (PID)
- Command used to start it
- User owning the process

---

### 2. Stop the Process

Stopped server using:


kill <PID>


Confirmed:
- Server stopped
- Port 5000 became free

---

### 3. Restart on New Port

Restarted server on port 7000:


python3 -m http.server 7000


Verified successful startup.

---

## What I Learned

- Every running program becomes a process.
- Each server binds to a specific port.
- Only one process can use a port at a time.
- PID helps identify and control running programs.
- Killing the correct PID frees the port.

This exercise simulates real-world debugging of development servers.
