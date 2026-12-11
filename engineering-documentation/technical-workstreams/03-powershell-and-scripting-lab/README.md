# PowerShell and scripting lab

**Roadmap days:** 12–14  
**Roadmap stage:** 03 of 19  
**Status:** In progress

## Roadmap focus
PowerShell fundamentals, scripting constructs, reusable functions and automation.

## Daily learning records
- [x] Day 012 – PowerShell fundamentals and file/system-report automation
- [x] Day 013 – PowerShell conditions, loops and functions
- [ ] Day 014 – To be documented after completion

## Day 12 – PowerShell fundamentals and file operations

### Scope completed
- PowerShell shell and cmdlet fundamentals, including Verb-Noun naming
- Directory navigation and listing with Set-Location and Get-ChildItem
- File and directory creation with New-Item
- Variables and environment variables
- File copying with Copy-Item
- Writing and reading content with Set-Content and Get-Content
- File metadata inspection with Get-Item and Select-Object
- Pipeline usage with |
- Date/time retrieval with Get-Date
- Report generation with Out-File and -Append

### Lab implementation and validation
The Day12-Lab workspace contained server.txt, network.txt, server-backup.txt and system-report.txt. The server.txt file was populated with 'Azure Windows Server Lab' and its observed length was 26 bytes. A system report was generated using $env:COMPUTERNAME and Get-Date, then read back using Get-Content.

### Evidence
Day12-PowerShell-Practical-Evidence.pdf is uploaded and verified in the evidence/ directory.

## Day 13 – PowerShell conditions, loops and functions

### Scope completed
- Conditional logic using if/else
- Comparison operators including -eq, -ne, -gt, -lt, -ge and -le
- Iteration through a collection using foreach
- Function definition and invocation
- Function parameters, including a string array and a folder path
- File existence validation using Test-Path
- Path construction using Join-Path
- Troubleshooting PowerShell execution policy for the current session

### Lab implementation
Created a deployment prerequisite checker in Day13-Lab. The script defines Test-DeploymentPrerequisites with RequiredFiles and FolderPath parameters. It loops through each required filename, constructs the full path with Join-Path, checks it with Test-Path, and reports success or warning using if/else.

The required-file list contained config.json and app.zip. config.json was created with development environment content. app.zip was initially absent so the script could demonstrate the missing-file warning; an empty app.zip placeholder was then created to validate the successful path.

### Troubleshooting and validation
- Initial script execution was blocked by the local PowerShell execution policy.
- Inspected policy scopes using Get-ExecutionPolicy -List; the displayed scopes were Undefined.
- Applied Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass for the current PowerShell session only.
- Identified that the first saved deployment-check.ps1 file was empty; rewrote it and verified its contents using Get-Content.
- First successful run reported config.json as available and app.zip as missing.
- After creating app.zip, reran the script and confirmed both files were reported as available.
- Completed the Day 13 knowledge check with 5/5.

### Evidence
Day13-PowerShell-Conditions-Loops-Functions-Evidence.pdf contains four screenshots covering the initial execution-policy issue, policy inspection and session workaround, prerequisite checker detecting the missing file, and successful validation after app.zip was created.

Evidence file: Day13-PowerShell-Conditions-Loops-Functions-Evidence.pdf
Upload destination: evidence/Day13-PowerShell-Conditions-Loops-Functions-Evidence.pdf

## Day 14
Pending.

## Outcome
Days 12 and 13 practical exercises are completed. Day 12 evidence is uploaded. Day 13 evidence is documented here and is awaiting PDF upload. The workstream remains in progress until Day 14 is completed.