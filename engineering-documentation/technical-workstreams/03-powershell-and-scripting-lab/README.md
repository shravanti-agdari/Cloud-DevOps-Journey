# PowerShell and scripting lab

**Roadmap days:** 12–14  
**Roadmap stage:** 03 of 19  
**Status:** In progress

## Roadmap focus
PowerShell fundamentals, scripting constructs, reusable functions and automation.

## Daily learning records
- [x] Day 012 – PowerShell fundamentals and file/system-report automation
- [ ] Day 013 – To be documented after completion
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

### Lab implementation
The hands-on lab used a local Day12-Lab workspace and created server.txt, network.txt, server-backup.txt and system-report.txt.
The server.txt file was populated with 'Azure Windows Server Lab'. The observed file length was 26 bytes. A system report was generated using $env:COMPUTERNAME and Get-Date, then read back using Get-Content.

### Validation performed
- Confirmed the lab directory and created files using Get-ChildItem.
- Confirmed the copied backup file appeared in the directory listing.
- Read back the written file content using Get-Content.
- Inspected file name and length using Get-Item server.txt | Select-Object Name, Length.
- Generated and displayed system-report.txt; captured output showed the computer name and report timestamp.

### Evidence
The submitted three-page PDF contains screenshots of (1) file and folder operations, (2) file content and pipeline inspection, and (3) system report automation.

Evidence file: Day12-PowerShell-Practical-Evidence.pdf
Repository status: The PDF has been reviewed, but the connected GitHub actions do not provide a binary-file upload operation. Add the PDF manually under evidence/Day12-PowerShell-Practical-Evidence.pdf to complete the evidence upload.

## Day 13–14
Pending.

## Validation and troubleshooting
Record checks actually performed, expected and observed results, errors encountered and their resolutions as each remaining day is completed.

## Outcome
Day 12 practical exercises completed and validated from the submitted terminal screenshots. The workstream remains in progress until Days 13–14 are completed.