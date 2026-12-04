# Project 01 – Windows Server 2022 Deployment and Secure Remote Access

**Implementation:** Completed  
**Initial validation:** Completed  
**Documentation and evidence packaging:** In progress

## Objective
Deploy a Windows Server 2022 virtual machine in Microsoft Azure; configure remote administration; validate network security group (NSG) and guest firewall controls; inspect Windows services; and review operating-system events alongside Azure Activity Log records.

## Environment summary
| Component | Observed configuration |
|---|---|
| Cloud | Microsoft Azure |
| Region | Canada East |
| OS | Windows Server 2022 Datacenter: Azure Edition |
| Version/build | 21H2 / 20348.5873 |
| VM size | Standard_B2ts_v2 |
| Compute | 2 vCPU, 1 GiB RAM |
| OS disk | Standard SSD, 127 GiB |
| Network | Azure virtual network, subnet, NIC, and associated NSG |
| Private addressing | RFC 1918 private IPv4 address (specific value intentionally omitted) |

Resource names, host identifiers, administrator usernames, IP addresses, public endpoints, credentials, subscription IDs, and tenant identifiers are intentionally excluded from this public report.

## Work performed
1. Deployed a Windows Server virtual machine in Canada East.
2. Inspected the virtual network, subnet, NIC, and NSG association.
3. Configured inbound TCP 3389 with an authorized single-host source prefix (/32).
4. Verified Remote Desktop settings and Network Level Authentication (NLA).
5. Reset the local VM administrator password through Azure Portal; the password is not recorded.
6. Successfully connected through RDP.
7. Inspected Server Manager, server roles, and Windows features without adding roles.
8. Inspected selected Windows services.
9. Queried Windows Defender Firewall Remote Desktop rules and address filters.
10. Reviewed System log critical/error events and Azure Activity Log entries.

## Remote access and security
The observed NSG inbound rule used priority 300, TCP destination port 3389, an authorized single IPv4 source (/32), and Allow action. The default inbound deny rule remained present. The actual rule name and source address are not published.

RDP validation:
- fDenyTSConnections = 0
- UserAuthentication = 1 (NLA enabled)
- Remote Desktop Services running during inspection
- Successful RDP login

The following Windows Defender Firewall rules were enabled for Domain, Private, and Public profiles:
- Remote Desktop – Shadow (TCP-In)
- Remote Desktop – User Mode (TCP-In)
- Remote Desktop – User Mode (UDP-In)

The TCP User Mode address filter returned LocalAddress: Any and RemoteAddress: Any. The guest firewall rule itself was not source-IP restricted; the Azure NSG provided the external source-IP restriction. This distinction demonstrates why network-level and host-level controls must be assessed separately.

## Diagnostics summary
The System log returned eight Critical/Error events during the reviewed filter period:

| Source | Event ID | Level | Count |
|---|---:|---|---:|
| Serial | 36 | Error | 4 |
| Kernel-Power | 41 | Critical | 1 |
| EventLog | 6008 | Error | 1 |
| TPM-WMI | 1801 | Error | 1 |
| Service Control Manager | 7031 | Error | 1 |

Kernel-Power 41 reported an unclean shutdown/restart. Inspected event data showed BugcheckCode 0 and zeroed bugcheck parameters. EventLog 6008 reported an unexpected shutdown on December 4, 2026. The VM's configured time zone was UTC at the time of inspection; correlate timestamps only after confirming the time basis of each log source.

Azure Activity Log showed VM start operations, a failed start operation, health-event updates/resolution, and a successful deallocation initiated by Azure Lab Services. The available evidence did not establish exact timestamp correlation or prove causation. The underlying cause remains **undetermined**. No corrective changes were made during this investigation.

## Selected service observations
| Service | Status | Startup type |
|---|---|---|
| Remote Desktop Services | Running | Manual |
| Remote Desktop Configuration | Running | Manual |
| Windows Update | Running | Manual (Trigger Start) |
| BITS | Stopped | Manual |
| Cryptographic Services | Running | Automatic |

These are point-in-time observations; no service settings were changed.

## Cost considerations
The existing VM was reused; no second VM or additional billable service was required for the documented work. Deallocation stops compute billing but does not necessarily stop managed disk or public IP charges. Check current Azure Cost Analysis and resource pricing before further deployments.

## Project files
- [Architecture](architecture.md)
- [Validation report](validation-report.md)
- [Secure RDP runbook](runbooks/secure-rdp-access.md)
- [Evidence inventory](evidence/README.md)

## Completion criteria
Project closure requires reviewed and redacted evidence screenshots to be committed, documentation checked for accuracy and sensitive data, cleanup guidance reviewed, and the VM's final power state and remaining cost exposure recorded.
