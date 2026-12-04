# Runbook – Secure RDP Access to the Azure Windows Server Lab VM

## Purpose
Record the validated remote-access design and provide a safe checklist for future lab sessions.

## Prerequisites
- VM is running.
- Administrator connects from the source network authorized in the NSG.
- NSG permits TCP 3389 only from the approved single-host source prefix.
- Remote Desktop Services is available.
- Network Level Authentication remains enabled.
- Administrator uses the VM's local credentials. Never store passwords in scripts or Git.

## Azure NSG validation
1. Open the VM in Azure Portal.
2. Open **Networking** or **Network settings**.
3. Locate the associated NSG.
4. Inspect the inbound RDP rule.
5. Confirm TCP, destination port 3389, authorized source /32, expected priority, and Allow.
6. Confirm the default inbound deny rule remains present.

Never replace the source with Any, Internet, or 0.0.0.0/0.

## Guest firewall validation
```powershell
Get-NetFirewallRule -DisplayGroup "Remote Desktop" |
    Select-Object DisplayName, Enabled, Profile, Direction, Action
```

```powershell
Get-NetFirewallRule -DisplayName "Remote Desktop - User Mode (TCP-In)" |
    Get-NetFirewallAddressFilter |
    Format-List LocalAddress, RemoteAddress
```

The lab inspection observed RemoteAddress: Any on the TCP User Mode rule. The Azure NSG remains essential for restricting external source addresses.

## Connection procedure
1. Confirm VM power state.
2. Confirm the client public IPv4 address matches the authorized NSG source entry. Do not disclose it publicly.
3. Start Remote Desktop Connection using mstsc.
4. Connect to the VM's current public endpoint.
5. Sign in using the VM's local administrator account.
6. Confirm the desktop session opens.
7. Disconnect when finished.

Never share or commit the administrator password.

## Troubleshooting checklist
If RDP fails:
- Confirm VM power state and current public endpoint.
- Confirm the client source IP still matches the NSG rule.
- Check NSG priority and rule status.
- Check Remote Desktop Services.
- Check Windows Firewall rules.
- Review relevant System log events.
- Review Azure Activity Log for start, stop, deallocation, or health events.

Do not open RDP to all source addresses as a troubleshooting shortcut.

## Routine shutdown and cost control
When the VM is not needed for the current session:
1. Save work and disconnect the RDP session.
2. Stop/deallocate the VM through Azure Portal when appropriate.
3. Verify the resulting power state in the portal.
4. Remember that managed disks and public IP resources may continue to incur charges after deallocation.
5. Review Azure Cost Analysis.

## Permanent lab cleanup
Use this procedure only when the project is finished and the resources are no longer required.

1. Capture and review all required evidence before deleting anything.
2. Confirm the resource group contains only resources dedicated to this lab. Do not delete a shared resource group.
3. Identify dependent resources, including the VM, OS/data disks, NIC, public IP, NSG, and virtual network. Check whether any resource is shared with another project.
4. Export any configuration or logs that must be retained.
5. In Azure Portal, review the selected resources and their names carefully before deletion.
6. Delete only the dedicated lab resources or the dedicated resource group after confirming its contents.
7. Verify deletion in the portal and review Cost Analysis later for any remaining resources or charges.

**Warning:** Deleting a VM or resource group is destructive and may permanently remove disks, network configuration, and evidence. Do not perform permanent cleanup until the evidence is backed up and the resource scope is confirmed.

## Security reminders
- Keep NLA enabled.
- Use a strong, unique local administrator password.
- Keep the NSG source restriction narrow.
- Do not publish public endpoint or source IP addresses.
- Do not store secrets in GitHub.
- Evaluate managed private-access options for future labs only after reviewing cost.
