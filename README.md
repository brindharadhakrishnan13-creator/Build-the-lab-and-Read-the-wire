# Build the Lab, and Read the Wire

A hands-on cybersecurity lab project completed as part of Crunchy Code Task 1.

## Project Overview

This project demonstrates the setup of an isolated virtual cybersecurity lab, network discovery using Nmap, and packet-level traffic analysis using Wireshark.

The objective was to understand how devices communicate over a network and how unencrypted traffic can expose sensitive information.

## Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows |
| Virtualisation | Oracle VirtualBox |
| Testing machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Web application | DVWA |
| Packet analyser | Wireshark |
| Network mode | Host-only |

## Network Configuration

| Machine | IP address |
|---|---|
| Kali Linux | 192.168.56.101 |
| Metasploitable 2 | 192.168.56.102 |

The virtual machines communicated through a private host-only network. Internet connectivity was unavailable during the isolation test.

## Practical Work

### 1. Isolated Lab Setup
- Configured Kali Linux and Metasploitable 2 in VirtualBox.
- Used a host-only network.
- Checked network connectivity and routing.

### 2. Network Discovery
- Used Nmap to scan the authorised lab target.
- Identified active services and open ports.
- Saved the scan output for analysis.

### 3. Network Documentation
- Created a network diagram.
- Prepared Rules of Engagement (ROE) defining the lab scope and safety boundaries.

### 4. TCP Handshake Analysis
Used Wireshark to identify the TCP three-way handshake:

1. SYN
2. SYN-ACK
3. ACK

### 5. HTTP Traffic Analysis
- Performed a test login on the lab's DVWA application.
- Examined the HTTP POST request in Wireshark.
- Observed why unencrypted HTTP traffic can expose form data.

## Key Learnings

- Virtual network isolation
- Linux networking fundamentals
- Nmap network discovery
- TCP communication analysis
- Wireshark packet inspection
- HTTP security fundamentals
- Technical documentation and evidence handling

## Project Structure

```text
build-the-lab-read-the-wire/
├── README.md
├── Session-2/
│   └── metasploitable-nmap.txt
├── Session-3/
│   ├── network-diagram.md
│   └── ROE.md
├── Session-5/
│   └── http-analysis.md
└── Final-Report/
    └── findings.md
```

## Safety and Scope

All testing was performed in my own isolated virtual lab.

No third-party systems or networks were targeted.

Original packet captures containing test credentials are kept private and are not included in this public repository.

## Conclusion

This project strengthened my practical understanding of network discovery, TCP communication, packet analysis and basic web application security. It provides a foundation for further learning in cybersecurity and digital forensics.
