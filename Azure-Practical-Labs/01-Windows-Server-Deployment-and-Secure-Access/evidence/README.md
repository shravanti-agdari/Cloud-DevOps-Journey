# Evidence Inventory – Project 01

This directory is reserved for actual, reviewed, redacted screenshots and supporting evidence.

**Current status:** Screenshot files have not yet been committed to this directory. The inventory below is a capture checklist, not a claim that these files are present.

| Suggested filename | Evidence to demonstrate | Status |
|---|---|---|
| `01-azure-vm-overview.png` | VM overview, OS, region, and size | To add |
| `02-vm-network-configuration.png` | VNet, subnet, NIC, and private networking | To add |
| `03-nsg-rdp-security-rule.png` | NSG TCP 3389 rule, priority, and redacted /32 source | To add |
| `04-windows-server-version.png` | Windows Server version/build | To add |
| `05-server-manager-local-server.png` | Local Server properties | To add |
| `06-windows-server-roles.png` | Server Roles inspection | To add |
| `07-windows-services-validation.png` | Selected service states and startup types | To add |
| `08-windows-firewall-rdp-rules.png` | Enabled Remote Desktop firewall rules | To add |
| `09-firewall-address-filter.png` | TCP rule address filter | To add |
| `10-event-viewer-system-errors.png` | Filtered System log event list | To add |
| `11-kernel-power-event-41.png` | Event 41 General and Details tabs | To add |
| `12-eventlog-event-6008.png` | Event 6008 General message | To add |
| `13-azure-activity-log.png` | VM operations and health events | To add |
| `14-rdp-successful-connection.png` | Successful RDP session | To add |

## Public-repository redaction checklist

Before committing any image, inspect it at full size and permanently mask or crop:

- Public IP addresses, home/client IP addresses, and public endpoints
- Subscription, tenant, directory, and account identifiers
- Email addresses, personal profile details, and unrelated browser tabs
- Usernames where they identify a real account or administrator
- Credentials, tokens, keys, recovery information, and QR codes
- Billing details, payment information, and unrelated resource identifiers

Preserve the technical evidence being demonstrated: setting names, relevant values such as port/protocol/priority, status indicators, and error/event IDs. Use opaque masks rather than reversible blur where sensitive text is visible.

Do not rely on automated redaction alone. Review every image manually before upload. Keep original screenshots in a private location; commit only the reviewed redacted copies.

Use screenshots captured from the actual lab. Do not create synthetic screenshots or represent placeholders as evidence. Update each status only after the corresponding image is committed.
