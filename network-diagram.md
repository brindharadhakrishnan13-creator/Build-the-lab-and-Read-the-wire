# Cybersecurity Lab Network Diagram

## Lab Environment

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Testing machine | 192.168.56.101 |
| Metasploitable 2 | Vulnerable target | 192.168.56.102 |

## Network Configuration

- Network Mode: Host-only Adapter
- Subnet: 192.168.56.0/24
- Internet Access: Not available
- VirtualBox Adapter 1: Host-only
- Other adapters: Disabled

## Network Flow

Kali Linux (192.168.56.101)
        |
        | Host-only Network
        |
Metasploitable 2 (192.168.56.102)

## Isolation Boundary

Both virtual machines communicate through
the private VirtualBox host-only network.
No internet or external targets are in scope.
