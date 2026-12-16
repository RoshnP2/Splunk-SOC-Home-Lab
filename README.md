# Splunk SOC Home Lab | Security Monitoring & Incident Response

## Overview

I designed and implemented a multi-system Security Operations Center (SOC) home lab to gain hands-on experience with SIEM administration, security monitoring, log analysis, detection engineering, network monitoring, and incident investigation.

The environment integrates Windows and Linux endpoints with Splunk Enterprise for centralized log collection and analysis. I also deployed Suricata for network intrusion detection and used Wireshark to investigate network traffic.

This project was built to simulate common SOC analyst responsibilities in a controlled virtual environment.

## Technologies Used

| Technology | Purpose |
|---|---|
| Splunk Enterprise | SIEM and centralized log analysis |
| Splunk Universal Forwarder | Endpoint log collection |
| Windows 11 | Windows security event monitoring |
| Ubuntu Linux | Linux endpoint monitoring |
| Kali Linux | Controlled security testing |
| Suricata | Network intrusion detection |
| Wireshark | Packet analysis |
| VMware Workstation Pro | Virtual lab infrastructure |
| SPL | Security searches and detection logic |

## Lab Implementation

### 1. SIEM Deployment and Log Collection
- Installed and configured Splunk Enterprise.
- Configured Splunk Universal Forwarders on Windows and Ubuntu.
- Forwarded Windows Application, Security, and System logs.
- Configured Linux authentication log collection.
- Verified centralized ingestion and searched events across multiple systems.

### 2. Authentication Monitoring
- Investigated Windows failed logon events using Event ID 4625.
- Analyzed Linux SSH authentication failures.
- Extracted source IP addresses and usernames using SPL.
- Aggregated authentication failures and identified repeated attempts.
- Reviewed successful authentication events to distinguish attempted access from successful logins.

### 3. Network Monitoring
- Installed and configured Suricata IDS.
- Integrated Suricata EVE JSON alerts into Splunk.
- Used Wireshark to inspect TCP handshakes, SSH traffic, and network connections.
- Investigated IDS signatures and assessed whether alerts represented suspicious or benign activity.

### 4. Detection Engineering
Developed and tested scheduled Splunk detections for:
- SSH brute-force activity.
- Linux privilege-group changes.
- Windows failed authentication activity.

Configured scheduled searches to execute every five minutes and trigger when matching events were returned.

### 5. SPL Development
Developed searches using:
- `rex`
- `stats`
- `eval`
- `where`
- `dedup`
- `eventstats`
- `timechart`
- `lookup`
- `spath`

Used these commands to extract fields, aggregate events, identify suspicious sources, enrich results, and correlate activity across operating systems.

### 6. Security Dashboard
Created a Splunk dashboard containing:
- Windows failed logins.
- Linux SSH failed logins.
- Linux privilege changes.
- Suricata network alerts.
- Authentication failures by operating system.

### 7. Incident Investigation
Conducted a simulated SSH brute-force investigation by reviewing Linux authentication logs, successful login events, and Suricata alerts.

The investigation included source identification, event correlation, severity assessment, and incident documentation.

## Final Investigation Results

The final controlled investigation identified:

- 12 failed SSH authentication events associated with the Kali Linux test system.
- 6 failed SSH authentication events associated with the Ubuntu endpoint address.
- No successful SSH authentication from the Kali test system in the events reviewed.
- A successful SSH login originating from the VMware NAT gateway address.
- An informational Suricata DHCP hostname alert associated with Kali Linux.

The incident was assessed as **Medium severity** because repeated authentication failures warranted investigation, but the available evidence did not establish successful unauthorized access or a confirmed compromise.

## Skills Demonstrated

- SIEM deployment and administration
- Security log ingestion and analysis
- SPL search development
- Windows and Linux authentication monitoring
- Network traffic analysis
- IDS alert investigation
- Detection engineering
- Event correlation
- False-positive assessment
- Incident severity classification
- Security incident reporting

## Repository Contents

- `documentation/` — architecture, incident report, and detection documentation.
- `splunk-queries/` — SPL searches developed during the project.
- `screenshots/` — screenshots from the actual lab environment.

## Project Status

**Completed — Eight-phase hands-on SOC home lab.**

This is a self-directed educational project using simulated security activity in an isolated virtual environment.
