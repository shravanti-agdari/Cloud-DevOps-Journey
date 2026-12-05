# Day 03 – Windows Server Local User, Security Group and NTFS Permission Management

<text></text>

**Status:** Completed  
**Environment:** Azure-hosted Windows Server VM  
**Administration tools:** Computer Management and Windows PowerShell

## 1. Objective

Create a local Windows user and security group, assign the user to the group, configure NTFS folder permissions for the group, and validate authentication and file access using the standard user account.

## 2. Lab configuration

| Item | Value |
|---|---|
| Local test user | `labuser01` |
| User full name | IT Support User 01 |
| Local security group | `IT-Support` |
| Group description | IT Support Department Security Group |
| Test folder | `C:\ITSupportData` |
| Permission assigned | Modify and Synchronize |
| Permission inheritance flags | Object Inherit (OI), Container Inherit (CI) |

No passwords or credentials are included in this documentation.

## 3. Tasks completed

### A. Local user administration

- Created local user `labuser01`.
- Set the full name to IT Support User 01.
- Verified the account with `Get-LocalUser`.

### B. Security group administration

- Created the local security group `IT-Support`.
- Added `labuser01` to the group.
- Verified group membership with `Get-LocalGroupMember`.

### C. NTFS permission configuration

- Created `C:\ITSupportData`.
- Granted Modify permission to the `IT-Support` group.
- Applied object and container inheritance so the permission can flow to files and subfolders.
- Verified the resulting ACL with `icacls` and `Get-Acl`.

### D. Authentication and access validation

- Started a PowerShell session using the standard account credentials.
- Confirmed the current identity with `whoami`.
- Checked the user's security token with `whoami /groups`.
- Successfully created a test file inside `C:\ITSupportData` using the standard user account.

## 4. Commands practiced

```powershell
Get-LocalUser -Name "labuser01"

Get-LocalGroup -Name "IT-Support"

Add-LocalGroupMember -Group "IT-Support" -Member "labuser01"

Get-LocalGroupMember -Group "IT-Support"

New-Item -Path "C:\ITSupportData" -ItemType Directory

icacls "C:\ITSupportData" /grant "IT-Support:(OI)(CI)M"

icacls "C:\ITSupportData"

Get-Acl "C:\ITSupportData" | Format-List

whoami

whoami /groups
```

## 5. Key concepts demonstrated

- Local Windows user accounts
- Local security groups and group-based access management
- NTFS access control lists (ACLs)
- Modify permission compared with read-only access
- Object Inherit (OI) and Container Inherit (CI)
- Windows authentication and security tokens
- PowerShell-based administration and validation

## 6. Evidence

The evidence report should show the following, where available:

1. Local user creation and verification.
2. Security group creation.
3. Group membership verification.
4. NTFS permission assignment.
5. ACL verification.
6. Standard-user authentication and identity verification.
7. Successful test-file creation using the standard account.

Only reviewed, redacted evidence should be committed. Do not include passwords, credential dialogs with exposed secrets, personal account details, or unrelated Azure identifiers.

See [Evidence README](evidence/README.md) for the evidence register.

## 7. Outcome

**Day 03 completed.** The local user, security group, group membership and NTFS permissions were configured and verified. The standard user successfully created a test file in the target folder.

## 8. Next session

Continue with Day 04 of the approved IT Infrastructure Operations roadmap.
