# Day 10 – Bash scripting, debugging and error handling

**Roadmap stage:** 02 – Linux, permissions and Bash scripting  
**Roadmap days:** 8–11  
**Session date:** 2026-12-07  
**Status:** Practical lab and technical validation recorded; knowledge assessment pending

## Objective

Build and validate a Bash system-information script, inspect its execution with Bash tracing, and demonstrate how Bash handles command failures with `set -e`.

## Environment

- VS Code integrated terminal
- WSL Ubuntu
- Working directory shown in the terminal: `~/Linux-Practice`

## Concepts practised

- Bash script execution
- Disk, memory and uptime inspection
- Executable file permissions
- Exit status using `$?`
- Execution tracing with `bash -x`
- Early termination behavior with `set -e`
- Syntax validation with `bash -n`

## Implementation

### 1. System information script

The existing `system-info.sh` script was executed directly:

```bash
./system-info.sh
```

Commands visible in the script and its output:

```bash
df -h
free -h
uptime
```

Purpose:
- `df -h`: display filesystem capacity and usage in human-readable units.
- `free -h`: display memory and swap statistics in human-readable units.
- `uptime`: display uptime, logged-in users and load averages.

### 2. Verify execution status and permissions

```bash
echo $?
ls -l system-info.sh
```

Observed results:
- Direct execution of `system-info.sh` completed and the immediately checked exit status was `0`.
- Permission listing showed `-rwxr-xr-x`, confirming executable permission for the owner, group and others (read/execute for group and others).

### 3. Trace script execution

Bash tracing was used with:

```bash
bash -x ./system-info.sh
```

Observed behavior:
- Bash printed commands as they were executed, using the `+` trace prefix.
- Some trace lines belonged to VS Code's interactive Bash integration (for example, `__vsc_update_cwd`), not to the system-information script. These were distinguished from the script's own trace lines.

### 4. Demonstrate `set -e`

Created a separate test script named `error-demo.sh`:

```bash
#!/bin/bash

set -e

echo "Starting error handling test"

ls /nonexistent-folder

echo "Script completed successfully"
```

Executed and inspected its status:

```bash
bash error-demo.sh
echo $?
```

Observed terminal output included:

```text
Starting error handling test
ls: cannot access '/nonexistent-folder': No such file or directory
2
```

The final `echo` statement in the script did not run. The failing `ls` command returned status `2`, and `set -e` caused the script to exit at that unhandled failure.

### 5. Syntax validation

```bash
bash -n system-info.sh
echo $?

bash -n error-demo.sh
echo $?
```

Observed result: both syntax checks returned `0`. This verifies that Bash could parse both scripts; it does not assert that every command in `error-demo.sh` succeeds at runtime.

## Validation and observed results

| Check | Observed result | Interpretation |
|---|---|---|
| `./system-info.sh` | Exit status `0` | System information script executed successfully |
| `df -h` | Filesystem usage displayed | Disk inspection command ran |
| `free -h` | Memory and swap displayed | Memory inspection command ran |
| `uptime` | Uptime and load averages displayed | System uptime command ran |
| `bash -x ./system-info.sh` | Commands displayed with `+` trace prefix | Execution tracing demonstrated |
| `bash error-demo.sh` with `set -e` | Failed at missing directory; status `2` | Early exit on an unhandled failure demonstrated |
| `bash -n system-info.sh` | Exit status `0` | Syntax check passed |
| `bash -n error-demo.sh` | Exit status `0` | Syntax check passed |
| `ls -l system-info.sh` | `-rwxr-xr-x` | Executable permissions confirmed |

## Evidence register

The following evidence was captured in the 2026-12-07 lab session and reviewed during the session:

1. **System information execution:** terminal screenshot showing `./system-info.sh`, disk output, memory/swap output, uptime output and exit status `0`.
2. **Bash tracing:** terminal screenshot showing `bash -x` trace output and the script's executed commands. VS Code prompt-integration trace lines were identified separately.
3. **Error handling:** terminal screenshot showing `error-demo.sh`, the missing-directory error, and exit status `2`.
4. **Final validation:** terminal screenshot showing both `bash -n` checks returning `0` and `ls -l system-info.sh` showing `-rwxr-xr-x`.

**Evidence file note:** The screenshots were shared in the ChatGPT lab session. They have not been added as binary image files to this repository in this change. If retaining the original PNGs in GitHub is desired, copy sanitized screenshots into this folder and link them here.

## Technical notes

- `$?` must be checked immediately after the command whose status is being evaluated, because the next command overwrites it.
- `bash -n` performs parsing/syntax validation without running the script.
- `bash -x` enables execution tracing for the script being launched.
- `set -e` has context-dependent exceptions; it should not be treated as a complete error-handling strategy by itself.
- The failing `ls` in this controlled test was intentional and did not indicate a defect in `system-info.sh`.

## Outstanding work

- Complete the Day 10 knowledge assessment.
- Review any missed assessment questions before closing Day 10.
- Continue with the remaining Day 11 Bash topics according to the roadmap after Day 10 is closed.

## Outcome

The system-information script, execution tracing, controlled `set -e` failure test, executable permission check and syntax checks were demonstrated with the observed results above. **Day 10 is not marked fully complete yet because the knowledge assessment is still pending.**
