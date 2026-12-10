# Rules of Engagement (ROE)

## 1. Project Information
Project: Build the Lab, and Read the Wire
Environment: VirtualBox isolated cybersecurity lab
Purpose: Learn network discovery and packet analysis.

## 2. Scope – Authorised Systems

Only the following virtual machines are included:

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | 192.168.56.101 | Testing machine |
| Metasploitable 2 | 192.168.56.102 | Vulnerable target |

Network: 192.168.56.0/24 (Host-only)

## 3. Permitted Activities
- Network connectivity testing between lab machines.
- Nmap service and version detection.
- Wireshark packet capture and analysis.
- Documentation of network observations.
- Testing with dummy credentials in the isolated lab, when required.

## 4. Prohibited Activities
- Scanning public IP addresses or third-party systems.
- Testing campus, office or public Wi-Fi networks.
- Attacking systems without written authorisation.
- Denial-of-service or destructive testing.
- Sharing captured credentials or sensitive packet data publicly.

## 5. Isolation Requirements
- Both VMs must use the VirtualBox Host-only network.
- NAT and Bridged networking are prohibited.
- Other unnecessary virtual network adapters must remain disabled.
- Internet connectivity must not be enabled for the lab machines.

## 6. Evidence Handling
- Record screenshots and command outputs.
- Maintain original packet captures securely.
- Use dummy credentials only.
- Redact sensitive information before public sharing.
- Do not upload raw captures containing credentials to GitHub.

## 7. Stop Conditions
Stop testing immediately if:
- Traffic reaches an unintended system.
- An unexpected network connection appears.
- The lab loses its isolation.
- Any activity falls outside the authorised scope.

## 8. Declaration
All activities are restricted to the user's own isolated virtual lab and are performed for educational and defensive cybersecurity learning.
