# Project 01 – Windows Server 2022 Deployment and Secure Remote Access

**Implementation:** Completed  
**Initial validation:** Completed  
**Documentation and evidence packaging:** In progress

## Objective

Deploy a Windows Server 2022 virtual machine in Microsoft Azure; configure remote administration; validate NSG and guest firewall controls; inspect Windows services; and investigate operating-system events alongside Azure Activity Log records.

## Environment summary

| Component | Observed configuration |
|---|---|
| Cloud | Microsoft Azure |
| Resource group | `rg-it-infrastructure-labs1` |
| VM resource | `vm-windows-server-lab01` |
| Region | Canada East |
| OS | Windows Server 2022 Datacenter: Azure Edition |
| Version/build | 21H2 / 20348.5873 |
| VM size | `Standard_B2ts_v2` |
| Compute | 2 vCPU, 1 GiB RAM |
| OS disk | Standard SSD, 127 GiB |
| VNet / subnet | `vnet-canadaeast-3` / `snet-canadaeast-1` |
| NSG | `vm-windows-server-lab01-nsg` |
| Private IP | `172.16.0.4` |
| Windows hostname | `vm-windows-serv` |
| Local administrator account | `azureuser` |

Public endpoint details, exact source IP, credentials, subscription IDs and tenant identifiers are intentionally excluded.

## Work performed

1. Deployed the VM in Canada East.
2. Inspected the virtual network, subnet, NIC and NSG association.
3. Configured inbound TCP 3389 with an authorized single-host source prefix (/32).
4. Verified RDP service settings and Network Level Authentication.
5. Reset the local VM administrator password through Azure Portal; the password is not recorded.
6. Successfully connected through RDP.
7. Inspected Server Manager, server roles and Windows features without adding roles.
8. Inspected selected Windows services.
9. Queried Windows Defender Firewall Remote Desktop rules and address filters.
10. Reviewed System log critical/error events and Azure Activity Log entries.

## Remote access and security

The observed NSG rule was `Allow-RDP-Home-IP`, priority 300, TCP destination port 3389, source restricted to an authorized single IPv4 address (/32), action Allow. The default inbound deny rule remained present.

RDP validation:
- `fDenyTSConnections = 0`
- `UserAuthentication = 1` (NLA enabled)
- Remote Desktop Services running during inspection
- Successful RDP login

The following Windows Defender Firewall rules were enabled for Domain, Private and Public profiles:
- Remote Desktop – Shadow (TCP-In)
- Remote Desktop – User Mode (TCP-In)
- Remote Desktop – User Mode (UDP-In)

The TCP User Mode address filter returned `LocalAddress: Any` and `RemoteAddress: Any`. The guest firewall rule itself was not source-IP restricted; the Azure NSG provided the external source-IP restriction. This layered-control distinction is documented explicitly.

## Diagnostics summary

The System log returned eight Critical/Error events:

| Source | Event ID | Level | Count |
|---|---:|---|---:|
| Serial | 36 | Error | 4 |
| Kernel-Power | 41 | Critical | 1 |
| EventLog | 6008 | Error | 1 |
| TPM-WMI | 1801 | Error | 1 |
| Service Control Manager | 7031 | Error | 1 |

Kernel-Power 41 reported an unclean shutdown/restart. Inspected event data showed BugcheckCode 0 and zeroed bugcheck parameters. EventLog 6008 reported an unexpected shutdown at 4:11:15 AM on December 4, 2026.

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

The existing VM was reused; no second VM or additional billable service is required for documentation. Deallocation stops compute billing but does not necessarily stop managed disk or public IP charges. Check current Azure Cost Analysis before further deployments.

## Project files

- [Architecture](architecture.md)
- [Validation report](validation-report.md)
- [Secure RDP runbook](runbooks/secure-rdp-access.md)
- [Evidence inventory](evidence/README.md)

## Completion criteria

Project closure requires redacted evidence screenshots to be committed, documentation reviewed for accuracy and sensitive data, cleanup guidance checked, and the VM's final power state recorded.
