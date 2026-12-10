# Cybersecurity Lab – Final Investigation Report

## 1. Project Overview
Project: Build the Lab, and Read the Wire

Objective:
To build an isolated virtual cybersecurity lab, perform authorised network discovery and analyse network traffic using Wireshark.

## 2. Lab Environment
- Virtualisation: Oracle VirtualBox
- Testing machine: Kali Linux
- Target machine: Metasploitable 2
- Network mode: Host-only
- Kali IP: 192.168.56.101
- Target IP: 192.168.56.102

## 3. Network Discovery
Nmap was used to identify the target's active services and open ports.

The scan identified services including HTTP, SSH, FTP and MySQL.

## 4. TCP Handshake Analysis
Wireshark was used to capture and inspect TCP communication.

The three-way handshake was identified:
1. SYN
2. SYN-ACK
3. ACK

This confirmed successful TCP connection establishment.

## 5. HTTP Credential Analysis
A test login was performed on the DVWA application over HTTP.

The POST request was captured and examined using Follow TCP Stream.

The login form fields were visible because HTTP did not encrypt the transmitted application data.

## 6. Security Observations
- Network isolation helps prevent unintended external communication.
- Nmap provides useful information about exposed services.
- TCP packet analysis helps reconstruct network connections.
- Unencrypted HTTP can expose sensitive information.
- HTTPS uses TLS to protect application data in transit.

## 7. Conclusion
The project provided practical experience in isolated lab setup, network discovery, TCP communication analysis and HTTP security investigation.

These skills form a foundation for further learning in cybersecurity and digital forensics.

## 8. Evidence
- Network configuration and isolation screenshots.
- Network diagram and Rules of Engagement.
- Nmap scan output.
- TCP handshake packet capture and analysis.
- HTTP packet capture and analysis.

Original packet captures containing test credentials are retained privately and are not included in public project materials.
