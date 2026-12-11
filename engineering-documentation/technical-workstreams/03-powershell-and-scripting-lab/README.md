# PowerShell and scripting lab

**Roadmap days:** 12–14  
**Roadmap stage:** 03 of 19  
**Status:** Complete

## Roadmap focus
PowerShell fundamentals, scripting constructs, reusable functions and automation.

## Daily learning records
- [x] Day 012 – PowerShell fundamentals and file/system-report automation
- [x] Day 013 – PowerShell conditions, loops and functions
- [x] Day 014 – Windows health reporting, automated log cleanup and deployment prerequisite validation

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
Day13-PowerShell-Conditions-Loops-Functions-Evidence.pdf is uploaded and verified in the evidence/ directory.

Evidence file: Day13-PowerShell-Conditions-Loops-Functions-Evidence.pdf

## Day 14 – PowerShell automation

### Scope completed
- Windows server health information collection and text report generation
- Disk information retrieval using Get-CimInstance and Win32_LogicalDisk
- Running service enumeration using Get-Service, Where-Object and Select-Object
- File retention filtering using LastWriteTime and a configurable retention period
- Safe cleanup preview using -WhatIf
- Parameterized cleanup script with an explicit -Execute switch
- Deployment prerequisite validation using functions, arrays, foreach, Test-Path and Join-Path
- Deployment status report generation using Out-File
- Positive and negative validation scenarios

### Lab 1 – Windows Server Health Check
Created server-health-check.ps1. The script collected the local computer name and report date, retrieved fixed local disk details through Get-CimInstance Win32_LogicalDisk, calculated size and free space in GB, and listed the first ten running services using Get-Service. The output was saved to server-health-report.txt.

Validation confirmed successful report generation. The observed report included computer name KIRAN, the C: drive (475.86 GB total and 360.12 GB free at the time of the run), and ten running services.

### Lab 2 – Automated Log Cleanup
Created dummy .log files in the isolated Day14-Lab/LogCleanup-Lab test directory and assigned different LastWriteTime values. A seven-day retention filter identified app-old.log and system-old.log while preserving app-today.log.

Previewed the proposed deletions with Remove-Item -WhatIf before performing cleanup. Then created Automated-LogCleanup.ps1 with LogFolder and RetentionDays parameters and an optional -Execute switch. The default behavior reported cleanup candidates without deleting files; the explicit -Execute option performed the cleanup.

Validation confirmed that the two old dummy test files were deleted and app-today.log remained. Test-Path returned False for test-old1.log and test-old2.log after the reusable script executed.

### Lab 3 – Deployment Assistance Automation
Created Deployment-Assistant.ps1 to validate the Application folder, check for app.zip and config.json, ensure a Backups directory exists, and generate deployment-report.txt.

Positive test: both required files were available and the report showed READY FOR DEPLOYMENT.

Negative test: temporarily renamed config.json, reran the script, and confirmed that it reported MISSING: config.json, Missing Files: 1, and DEPLOYMENT BLOCKED. The original config.json file was restored after the test.

This lab validates deployment prerequisites and reports readiness; it does not perform an application deployment or create an application backup.

### Day 14 validation summary
All three practical labs were executed and their reported results were inspected. The exercises used local lab folders and dummy files; the log cleanup test did not target production or Windows system logs.

### Evidence
Evidence file: Day14-PowerShell-Automation-Evidence.pdf  
Upload destination: evidence/Day14-PowerShell-Automation-Evidence.pdf  
Status: PDF prepared; manual upload to GitHub is pending.

## Outcome
Days 12, 13 and 14 practical exercises are completed. The PowerShell and scripting lab workstream is complete. Day 14 evidence PDF is prepared and awaits upload to the evidence/ directory.
