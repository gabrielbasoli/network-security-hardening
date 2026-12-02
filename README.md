# Network Security Hardening — SSH & ACL

## Project Overview

This hands-on network security laboratory was developed using Cisco Packet Tracer to demonstrate network device hardening, secure remote administration, access control and TCP packet analysis.

The project is part of my practical learning journey in Cybersecurity, with a focus on Network Security, SOC and Blue Team fundamentals.

## Objectives

- Configure Cisco network devices using Cisco IOS.
- Understand the security risks associated with Telnet.
- Implement secure remote administration using SSH version 2.
- Configure RSA keys and local user authentication.
- Restrict administrative access using Access Control Lists (ACLs).
- Analyze the TCP three-way handshake.
- Compare plaintext and encrypted network traffic.
- Understand network hardening principles.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Cisco 2911 Router
- Cisco 2960 Switch
- IPv4
- TCP/IP
- Telnet
- SSH
- RSA
- Access Control Lists (ACLs)
- ICMP
- ARP

## Network Topology

The laboratory consists of one router, one Layer 2 switch and two end devices connected to the same IPv4 subnet.

- R1: Network router and remote administration target.
- S1: Layer 2 switch.
- PC0: Authorized administrative workstation.
- PC1: Standard user workstation.

![Network Security Topology](network-topology.png)

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| S1 | VLAN 1 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC0 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | FastEthernet0 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |

## Basic Network Configuration

The initial configuration included:

- Device hostname configuration.
- IPv4 addressing.
- Router interface activation.
- Switch management interface configuration.
- Default gateway configuration.
- ICMP connectivity testing.

## Telnet Security Analysis

Telnet was initially configured to demonstrate traditional remote administration and its associated security risks.

### Cisco IOS Configuration

```cisco
line vty 0 4
 password <LAB_PASSWORD>
 login
 transport input telnet
```

### Security Risks

- Uses TCP port 23.
- Does not provide traffic encryption.
- Credentials and commands may be exposed to packet interception.
- Is unsuitable for secure remote administration.

Packet analysis in Cisco Packet Tracer demonstrated readable Telnet application data.

## SSH Configuration

SSH was introduced as a secure alternative to Telnet.

### Cisco IOS Configuration

```cisco
hostname R1
ip domain-name lab.local
enable secret <LAB_ENABLE_SECRET>
username admin secret <LAB_USER_SECRET>
crypto key generate rsa
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
 no password
```

### Security Improvements

- Uses TCP port 22.
- Provides encrypted communication.
- Supports secure user authentication.
- Protects administrative commands and credentials in transit.
- Disables Telnet on the configured VTY lines.

## Access Control Lists (ACLs)

The access control policy is designed to restrict remote administrative access to the authorized workstation.

### Access Policy

| Device | Source IP | SSH Policy |
|---|---|---|
| PC0 | 192.168.10.10 | Permit |
| PC1 | 192.168.10.20 | Deny |

A standard IPv4 ACL applied to the VTY lines can restrict remote access based on the source IP address.

This demonstrates the principles of least privilege and administrative access restriction.

## TCP Three-Way Handshake

TCP connection establishment was analyzed using Cisco Packet Tracer Simulation Mode.

| Step | Source | Destination | TCP Flags |
|---|---|---|---|
| 1 | Client | Server | SYN |
| 2 | Server | Client | SYN-ACK |
| 3 | Client | Server | ACK |

Both Telnet and SSH use TCP to establish reliable communication before exchanging application data.

## Telnet vs. SSH

| Feature | Telnet | SSH |
|---|---|---|
| Transport Protocol | TCP | TCP |
| Default Port | 23 | 22 |
| Encryption | No | Yes |
| Traffic Confidentiality | No | Yes |
| Secure Remote Administration | Not recommended | Recommended |

## Packet Analysis

The following network characteristics were inspected:

- Source and destination IPv4 addresses.
- Source and destination MAC addresses.
- TCP source and destination ports.
- TCP sequence and acknowledgment numbers.
- SYN, ACK and PSH flags.
- TCP connection establishment.
- Plaintext Telnet application data.
- Simulated encrypted SSH application data.

Although SSH protects application data, network metadata remains available for traffic analysis.

## Security Validation

The laboratory validation procedure includes:

- Testing basic network connectivity.
- Establishing a Telnet connection.
- Inspecting Telnet application data.
- Establishing an SSH connection.
- Inspecting encrypted SSH traffic.
- Verifying Telnet access restrictions.
- Testing authorized and unauthorized SSH access.
- Confirming that administrative access restrictions do not unnecessarily block normal network connectivity.

## SOC & Blue Team Relevance

This laboratory introduces fundamental concepts relevant to security monitoring and defensive cybersecurity operations:

- Network traffic analysis.
- Identification of insecure protocols.
- Secure remote administration.
- Network device hardening.
- Administrative access control.
- TCP session analysis.
- Network security troubleshooting.
- Security configuration validation.

These concepts provide a foundation for future studies involving network monitoring, SIEM platforms, incident detection and security operations.

## Skills Developed

- Cisco IOS configuration
- Network device hardening
- SSH configuration
- Telnet security analysis
- RSA key generation
- Local user authentication
- Access control fundamentals
- TCP/IP packet analysis
- Network troubleshooting
- Technical documentation

## Project Files

- `Lab03_Network_Security_Hardening.pkt` — Cisco Packet Tracer laboratory.
- `README.md` — Technical project documentation.

## Technical Evidence

The following screenshots document the security configuration, remote access validation and packet analysis performed in Cisco Packet Tracer.

### 1. Access Control List (ACL)

Command: `show access-lists`

Standard ACL 10 restricts remote administrative access to the authorized workstation (192.168.10.10).

![ACL Configuration](evidence/acl-configuration.png)

### 2. Authorized SSH Access

PC0 successfully establishes an authenticated SSH session with the router.

![SSH Access Permitted](evidence/ssh-access-permitted.png)

### 3. Unauthorized SSH Access

PC1 is denied remote administrative access while maintaining basic network connectivity.

![SSH Access Denied](evidence/ssh-access-denied.png)

### 4. Telnet Access Restriction

Telnet access is disabled on the VTY lines, preventing administrative sessions through an insecure remote access protocol.

![Telnet Access Denied](evidence/telnet-access-denied.png)

### 5. SSH Version Verification

Command: `show ip ssh`

The router is configured to operate using SSH version 2.0.

![SSH Version Status](evidence/ssh-version-status.png)

### 6. VTY Security Configuration

The VTY lines enforce local authentication, SSH-only access and source IP restrictions through ACL 10.

![VTY Security Configuration](evidence/vty-security-configuration.png)

### 7. Encrypted SSH Packet Analysis

Packet inspection demonstrates TCP port 22 communication and the representation of encrypted SSH application data in Cisco Packet Tracer.

![SSH Encrypted PDU](evidence/ssh-encrypted-pdu.png)

This analysis demonstrates the importance of encrypted remote administration and restricted management access in network security.

## Project Status

- Network topology configured.
- IPv4 addressing implemented.
- Telnet communication analyzed.
- SSH configuration implemented.
- TCP three-way handshake analyzed.
- Plaintext and encrypted traffic compared.
- Administrative access control policy documented.

## Author

Gabriel Henrique Guadallini Basoli

Cybersecurity Student | Network Security | SOC | Blue Team

## Disclaimer

This project was developed in a simulated educational environment using Cisco Packet Tracer as part of guided practical cybersecurity and networking studies.

All credentials used in the laboratory are intended exclusively for educational purposes. No real production systems or sensitive information were used.
