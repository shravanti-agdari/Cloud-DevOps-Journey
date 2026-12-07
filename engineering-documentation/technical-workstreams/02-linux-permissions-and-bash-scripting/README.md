# Linux, permissions and Bash scripting

**Roadmap days:** 8–11  
**Roadmap stage:** 02 of 19  
**Status:** In progress

## Roadmap focus
Linux, permissions and Bash scripting

## Milestone
Linux administration and system-info.sh

## Daily learning records
- [x] Day 008 – Linux fundamentals practical and knowledge check recorded (5/5)
- [ ] Day 009 – Core permissions and ownership practical recorded; process-management coverage still requires verification
- [ ] Day 010 – Practical and technical validation recorded; knowledge assessment pending
- [ ] Day 011 – Bash scripting continuation and remaining validation

Historical progress from the earlier Days 1–10 summary has been consolidated into this workstream. Day 1–7 high-level Git/GitHub progress is recorded in [Workstream 01 – Git and GitHub](../01-git-and-github/README.md).

**Day 10 lab record:** [Bash scripting, debugging and error handling](day-10-bash-scripting-and-error-handling.md)  
**Day 10 evidence PDF:** [View the lab evidence](evidence/day-10-bash-scripting-lab-evidence.pdf)

## Implementation summary

### Day 8 – Linux fundamentals
Recorded practical work includes WSL2 Ubuntu, filesystem navigation, absolute and relative paths, file and directory creation, Nano editing, permission inspection, exploring `/etc`, and reading `/var/log` content with `less`, `head` and `tail`. The knowledge check was recorded as 5/5.

### Day 9 – Linux permissions and ownership
Recorded commands and concepts include `ls`, `id`, `whoami`, `getent passwd`, `stat`, `chmod`, `chgrp` and `umask`. With umask `0022`, a regular file was observed with mode `644` and a directory with mode `755`. The knowledge check was recorded as 5/5. Process-management coverage remained outstanding at the last checkpoint, so Day 9 is not marked fully closed.

### Day 10 – Bash scripting, debugging and error handling
The Day 10 lab record documents the system-information script using `df -h`, `free -h` and `uptime`; executable permissions; exit-status checks; Bash tracing with `bash -x`; a controlled `set -e` failure demonstration; and syntax checks with `bash -n`.

## Evidence register
- Day 10 terminal screenshots were reviewed in the lab session and compiled into the linked PDF evidence report.
- The Markdown lab record contains commands, observed results, validation notes and outstanding work.
- Do not publish secrets, credentials, subscription or tenant identifiers, public/home IP addresses, or unredacted personal information.

## Validation and troubleshooting
Day 10 observed checks:
- `./system-info.sh` – exit status `0`
- `bash -x ./system-info.sh` – execution trace displayed
- `bash error-demo.sh` with `set -e` – stopped at the intentionally failing `ls`; exit status `2`
- `bash -n system-info.sh` – exit status `0`
- `bash -n error-demo.sh` – exit status `0`
- `ls -l system-info.sh` – `-rwxr-xr-x`

## Outcome
Day 8 practical and assessment results are recorded. Day 9 core permissions work is recorded, but process-management coverage requires verification. Day 10 practical work and technical validation are recorded, but the knowledge assessment remains pending. Keep this workstream in progress until the outstanding activities have been completed and reviewed.
