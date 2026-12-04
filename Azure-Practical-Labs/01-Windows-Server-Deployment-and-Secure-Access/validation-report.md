# Validation Report – Project 01

## Operating system
| Check | Observed result |
|---|---|
| OS | Windows Server 2022 Datacenter: Azure Edition |
| Version | 21H2 |
| Build | 20348.5873 |
| Architecture | x64 |

Hostnames, resource names, account identifiers, and IP addresses are intentionally omitted from this public report.

## RDP configuration
Previously verified:
- fDenyTSConnections = 0
- TermService: Running
- UserAuthentication = 1 (NLA enabled)
- Successful RDP login

## Services
| Service | Status | Startup type |
|---|---|---|
| Remote Desktop Services | Running | Manual |
| Remote Desktop Configuration | Running | Manual |
| Windows Update | Running | Manual (Trigger Start) |
| Background Intelligent Transfer Service | Stopped | Manual |
| Cryptographic Services | Running | Automatic |

No service configuration was changed.

## Windows Defender Firewall
Command:

```powershell
Get-NetFirewallRule -DisplayGroup "Remote Desktop" |
    Select-Object DisplayName, Enabled, Profile, Direction, Action
```

Three enabled inbound allow rules were observed: Remote Desktop – Shadow (TCP-In), Remote Desktop – User Mode (TCP-In), and Remote Desktop – User Mode (UDP-In). They applied to Domain, Private, and Public profiles.

Address-filter command:

```powershell
Get-NetFirewallRule -DisplayName "Remote Desktop - User Mode (TCP-In)" |
    Get-NetFirewallAddressFilter |
    Format-List LocalAddress, RemoteAddress
```

Observed: LocalAddress: Any; RemoteAddress: Any. The guest firewall rule itself was broad; the Azure NSG provided the external source-IP restriction.

## Azure NSG
Observed custom inbound rule:
- Priority: 300
- Protocol: TCP
- Destination port: 3389
- Source: authorized single IPv4 address (/32)
- Action: Allow

The default inbound deny rule remained present. Actual resource names and source IP are omitted from this public report.

## Event Viewer
Filtering the System log to Critical and Error returned eight events:

| Source | Event ID | Level | Count |
|---|---:|---|---:|
| Serial | 36 | Error | 4 |
| Kernel-Power | 41 | Critical | 1 |
| EventLog | 6008 | Error | 1 |
| TPM-WMI | 1801 | Error | 1 |
| Service Control Manager | 7031 | Error | 1 |

### Kernel-Power Event ID 41
Windows reported that the system rebooted without cleanly shutting down first. Inspected fields:

| Field | Value |
|---|---:|
| BugcheckCode | 0 |
| BugcheckParameter1–4 | 0x0 |
| SleepInProgress | 0 |
| PowerButtonTimestamp | 0 |
| BootAppStatus | 0 |

This event does not independently identify the cause.

### EventLog Event ID 6008
The General message reported an unexpected shutdown on December 4, 2026. The VM's configured time zone was UTC during inspection. Confirm the timestamp basis of other log sources before attempting precise correlation.

### Azure Activity Log
The Activity Log showed VM start operations, one failed VM start operation, health-event updates/resolution, and a successful deallocation initiated by Azure Lab Services.

The available evidence did not establish exact timestamp correlation between the Windows events and the deallocation. The cause remains undetermined; do not state that Azure Lab Services definitively caused the Windows event. No corrective changes were made during the investigation.

## Validation outcome
- VM deployed and accessible through RDP.
- RDP and NLA configuration verified.
- Azure NSG source restriction verified in the portal.
- Windows Defender Firewall rules inspected.
- Selected Windows services inspected.
- System log critical/error events reviewed.
- Azure Activity Log reviewed.
- No corrective changes made during inspection.

## Outstanding checks
- Add reviewed, redacted screenshots to the evidence folder.
- Review remaining event sources only if a specific operational issue warrants it.
- Record final VM power state and current cost exposure.
- Review cleanup instructions before project closure.
