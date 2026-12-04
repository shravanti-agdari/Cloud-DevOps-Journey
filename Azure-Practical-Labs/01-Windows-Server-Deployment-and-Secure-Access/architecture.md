# Architecture – Windows Server 2022 on Azure

```mermaid
flowchart LR
 A[Authorized administrator workstation] -->|RDP TCP 3389| B[Azure public endpoint]
 B --> C[Network Security Group]
 C -->|Allow configured source IPv4 /32| D[Virtual network and subnet]
 D --> E[VM network interface]
 E --> F[Windows Server 2022 VM]
 F --> G[Windows Defender Firewall]
 G --> H[Remote Desktop Services]
 I[Azure Activity Log] -. control-plane audit evidence .-> J[VM resource]
```

## Components

| Component | Responsibility |
|---|---|
| Administrator workstation | Initiates remote administration from the authorized source network |
| Azure public endpoint | RDP network destination |
| Network Security Group | Restricts inbound TCP 3389 by source IP |
| Virtual network and subnet | Private network placement |
| Network interface | Connects the VM to the virtual network |
| Windows Server 2022 | Guest operating system |
| Windows Defender Firewall | Guest-level host firewall policy |
| Remote Desktop Services | Handles RDP sessions |
| Azure Activity Log | Records Azure control-plane operations |

## Traffic flow and trust boundaries

1. The administrator initiates an RDP connection.
2. The Azure NSG evaluates inbound traffic.
3. The custom TCP 3389 rule permits the configured single-host source prefix.
4. Windows Defender Firewall evaluates traffic inside the guest.
5. Remote Desktop Services handles the session with NLA enabled.

The inspected Windows Firewall TCP rule had `RemoteAddress: Any`. The Azure NSG source restriction is therefore a critical external control; the two layers do not have identical scopes.

## Design considerations

- Avoid unrestricted internet exposure of TCP 3389.
- Use a single-host source prefix when direct RDP is required for a lab.
- Keep NLA enabled and use strong, unique administrator credentials.
- Never store secrets or public endpoint identifiers in this repository.
- Consider managed private-access options for future environments after reviewing their cost.
