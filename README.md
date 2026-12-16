# Splunk SOC Home Lab

## Project Overview
A self-directed, hands-on Security Operations Center (SOC) lab built to practice centralized security monitoring, log analysis, detection engineering, network alert triage, and incident investigation.

The lab uses Splunk Enterprise as the SIEM, Windows and Ubuntu endpoints as log sources, Kali Linux for controlled security testing, Suricata for network intrusion detection, and Wireshark for packet analysis.

> **Project type:** Self-directed educational lab using controlled, simulated security activity. This is not professional SOC employment experience.

## Environment and Tools
- Splunk Enterprise and Splunk Universal Forwarder
- Windows 11 security event logs
- Ubuntu Linux authentication logs
- Kali Linux (controlled testing source)
- Suricata IDS / EVE JSON
- Wireshark
- VMware Workstation Pro
- SPL (Search Processing Language)

## What I Built
1. **Centralized logging:** Forwarded Windows and Linux endpoint logs to Splunk.
2. **Authentication monitoring:** Investigated Windows failed logons (Event ID 4625) and Linux SSH authentication failures.
3. **Network monitoring:** Deployed Suricata and ingested EVE JSON alerts into Splunk; used Wireshark to inspect TCP and SSH traffic.
4. **Detection engineering:** Built scheduled detections for SSH brute-force activity and Linux privilege-group changes.
5. **SPL development:** Practiced filtering, field extraction with `rex`, aggregation with `stats`, risk classification with `eval`, time-based analysis, lookups, and cross-source searches.
6. **Dashboarding:** Built a Splunk dashboard covering Windows failed logons, Linux SSH failures, Linux privilege changes, Suricata alerts, and authentication failures by operating system.
7. **Incident investigation:** Investigated simulated SSH brute-force activity, reviewed successful authentication events, correlated Suricata alerts, assessed severity, and documented findings.

## Example Investigation Findings
During the final controlled lab investigation:
- Splunk showed 12 failed SSH authentication events associated with the Kali test system (`192.168.65.131`).
- The reviewed successful SSH authentication event came from `192.168.65.1`, not the Kali test system.
- Suricata recorded an informational DHCP hostname alert from Kali to the VMware DHCP service (`192.168.65.254`).
- No successful SSH authentication from Kali or confirmed compromise was established in the reviewed events.

The activity was classified as **Medium** for the purposes of the exercise because repeated authentication failures warranted investigation, while the available evidence did not establish successful unauthorized access.

## Repository Contents
- `documentation/lab-architecture.md` — lab components, data flow, and project scope.
- `documentation/incident-report.md` — final investigation report.
- `documentation/detection-engineering.md` — summary of detections and analyst considerations.
- `splunk-queries/` — representative SPL searches used in the lab.
- `screenshots/` — add screenshots captured from your own lab.

## Skills Demonstrated
- SIEM log ingestion and monitoring
- SPL search and analysis
- Windows and Linux authentication event investigation
- Field extraction and event correlation
- Detection engineering and alert validation
- IDS alert triage and false-positive assessment
- Packet analysis with Wireshark
- Incident severity assessment and report writing

## Screenshots
Add your own screenshots to the `screenshots/` folder, especially:
- `soc-dashboard.png`
- `splunk-detections.png`
- `suricata-alerts.png`
- `wireshark-ssh-traffic.png`

Only upload screenshots from your own lab. Redact passwords, tokens, public IPs, and other sensitive information first.

## Important Notes
This repository documents a personal learning project. The IP addresses shown are private lab-network addresses. No production systems were tested.
