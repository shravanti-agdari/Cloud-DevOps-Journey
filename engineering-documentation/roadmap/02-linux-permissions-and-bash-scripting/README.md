# Linux, permissions and Bash scripting

**Roadmap days:** 8–11  
**Roadmap stage:** 02 of 19  
**Status:** In progress

## Roadmap focus

Linux, permissions and Bash scripting

## Milestone

Linux administration and system-info.sh

## Daily learning records

- [ ] Day 008 – Linux fundamentals (previously recorded; verify stage closure before marking the full day complete)
- [ ] Day 009 – Linux permissions and ownership practical recorded; process-management coverage still requires verification
- [ ] Day 010 – Practical lab and technical validation recorded; knowledge assessment pending
- [ ] Day 011 – Bash scripting continuation and remaining validation

**Day 10 lab record:** [Bash scripting, debugging and error handling](day-10-bash-scripting-and-error-handling.md)

## Implementation summary

The Day 10 practical record documents the system-information script using `df -h`, `free -h` and `uptime`; executable permissions; exit-status checks; Bash tracing with `bash -x`; a controlled `set -e` failure demonstration; and syntax checks with `bash -n`.

## Evidence register

See the Day 10 record for the evidence inventory and observed results. Terminal screenshots were reviewed in the lab session but are not yet committed as image files. Add sanitized PNG evidence to this folder when the original screenshots are copied into the repository.

Never publish secrets, credentials, subscription or tenant identifiers, public/home IP addresses, or unredacted personal information.

## Validation and troubleshooting

Day 10 observed checks:
- `./system-info.sh` – exit status `0`
- `bash -x ./system-info.sh` – execution trace displayed
- `bash error-demo.sh` with `set -e` – stopped at the intentionally failing `ls`; exit status `2`
- `bash -n system-info.sh` – exit status `0`
- `bash -n error-demo.sh` – exit status `0`
- `ls -l system-info.sh` – `-rwxr-xr-x`

## Outcome

Day 10 practical work and technical validation are recorded. Keep the day and this roadmap stage in progress until the knowledge assessment and remaining stage activities have been completed and reviewed.
