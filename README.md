SOC Traffic Analysis Lab
Overview
This project documents the investigation and analysis of Secure Shell (SSH) traffic within a controlled virtualized environment.

Network traffic was captured using Wireshark while establishing encrypted communications between a Windows workstation and an Ubuntu Linux server. The objective was to analyze protocol activity, reconstruct communication timelines, identify key exchange processes, and document findings using a Security Operations Center (SOC) methodology.

Investigation Objectives
Capture network traffic during an SSH session
Identify TCP session establishment
Analyze SSH protocol negotiation
Observe cryptographic key exchange activity
Verify encrypted communications
Document findings using analyst-style reporting
Lab Environment
Host System
Windows 11

Target System
Ubuntu 24.04 LTS

Hypervisor
VMware

Tools
Wireshark
OpenSSH
PowerShell
Ubuntu Linux
Investigation Timeline
Step 1
SSH service was installed and configured on the Ubuntu server.

Step 2
Network connectivity was validated between the Windows workstation and Linux server.

Step 3
A Secure Shell connection was established:

ssh ac@192.168.118.145
Step 4
Traffic was captured using Wireshark.

Step 5
Captured packets were analyzed to identify session establishment, protocol negotiation, cryptographic exchange, and encrypted communications.

Findings
Finding 1: TCP Session Establishment
Analysis identified a complete TCP three-way handshake.

Observed Traffic:

SYN
SYN-ACK
ACK
Conclusion:

Communication between the Windows workstation and Ubuntu server successfully established a reliable transport-layer session.

Finding 2: SSH Protocol Identification
Analysis identified SSH Version 2 communications.

Observed Protocols:

SSH-2.0-OpenSSH_for_Windows_9.5
SSH-2.0-OpenSSH_9.6p1 Ubuntu
Conclusion:

The client and server successfully negotiated SSH protocol communications.

Finding 3: Cryptographic Key Exchange
Analysis identified Elliptic Curve Diffie-Hellman key exchange activity.

Observed Events:

Elliptic Curve Diffie-Hellman Key Exchange Init
Elliptic Curve Diffie-Hellman Key Exchange Reply
Conclusion:

A secure cryptographic exchange occurred before encrypted communications began.

Finding 4: Encrypted Communications
Analysis identified encrypted SSH payload traffic.

Observed Traffic:

Client: Encrypted Packet
Conclusion:

Communication contents were protected by encryption and could not be directly inspected during packet analysis.

Screenshots
TCP Three-Way Handshake
TCP Handshake

SSH Session Establishment
SSH Session

SSH Key Exchange
SSH Key Exchange

Security Concepts Demonstrated
Authentication
Encryption
Secure Remote Administration
Cryptographic Key Exchange
TCP/IP Networking
SSH
Network Monitoring
Packet Inspection
Defensive Security Operations
Skills Demonstrated
Wireshark Packet Analysis
Network Traffic Investigation
Linux Administration
TCP/IP Analysis
Secure Shell Administration
Documentation and Reporting
Security Operations Center Methodology
Lessons Learned
This investigation demonstrated how encrypted administrative traffic can still be analyzed without access to packet contents. Through protocol analysis and timeline reconstruction, it is possible to identify communication patterns, session establishment, authentication activity, and cryptographic exchanges while maintaining confidentiality of transmitted data.

The project also reinforced troubleshooting methodology through SSH deployment, connectivity validation, traffic capture, and protocol investigation.
