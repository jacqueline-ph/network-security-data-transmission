# Network Security & Secure Data Transmission

Securing a small enterprise network and proving how encryption protects data in transit.

**Highlights:** captured live FTP credentials travelling in plain text — and proved the same file stayed unreadable over AES-256.

## Overview
I designed a segmented network in Cisco Packet Tracer, then used a Linux lab (Ubuntu + Kali) to perform reconnaissance, analyse traffic, and demonstrate encrypted vs unencrypted protocols.

## Tools & Technologies
Cisco Packet Tracer · VirtualBox · Ubuntu Server · Kali Linux · Nmap · Wireshark · OpenSSL · SSH/scp

## What I Did
- Built four department VLANs with router subinterfaces (inter-VLAN routing) and Extended ACLs to isolate departments
- Configured two Linux VMs and verified connectivity (ping, SSH)
- Ran Nmap reconnaissance: ping scan, full TCP port scan, service & OS detection
- Captured and analysed traffic in Wireshark (ICMP, HTTP, SSH, Nmap scans)
- Demonstrated secure transmission: SHA-256 hashing, AES-256 encryption (OpenSSL), and FTP vs scp

## Key Findings
- Ports 22 (SSH) and 80 (HTTP) open; HTTP readable in plain text, SSH encrypted
- FTP exposed login and file contents; the AES-256 file stayed unreadable even over FTP
- Recommended firewall, key-based SSH, and HTTPS/SFTP

## Screenshots
![Nmap scan — open ports 22 and 80](nmap-port-scan%20%284%29.png)
![Wireshark — SSH traffic encrypted](wireshark-ssh-encrypted.png)
![Wireshark — FTP credentials in plain text](ftp-password-plaintext.png)

## Full Report
See [network-security-report.pdf](network-security-report.pdf) for full documentation.

## Skills Demonstrated
Network segmentation · Reconnaissance · Packet analysis · Encryption & hashing · Secure protocols
