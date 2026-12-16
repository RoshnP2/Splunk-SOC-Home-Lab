# SOC Lab Architecture

## Purpose
The lab was designed to collect endpoint and network security telemetry in one SIEM, then use that data to practice alert investigation and incident reporting.

## Components

| Component | Role |
|---|---|
| Splunk Enterprise on Ubuntu | Central SIEM; searches, dashboards, and scheduled alerts |
| Windows 11 host | Windows event-log source; Universal Forwarder |
| Ubuntu Linux endpoint | Linux authentication-log source; Universal Forwarder; Suricata |
| Kali Linux VM | Controlled source for simulated SSH testing and network activity |
| Wireshark on Windows | Packet capture and protocol inspection |
| VMware Workstation Pro | Isolated virtual lab environment |

## Data Flow

1. Windows Universal Forwarder collects Windows Application, Security, and System events.
2. Ubuntu Universal Forwarder monitors `/var/log/auth.log` and Suricata's `/var/log/suricata/eve.json`.
3. Forwarders send telemetry to Splunk Enterprise over the lab network.
4. Splunk searches, dashboards, and scheduled alerts analyze the collected events.
5. Wireshark is used separately to inspect packet-level network activity.

## Lab Network
The lab used a VMware NAT network in the `192.168.65.0/24` range. The principal lab systems were:
- Splunk SIEM: `192.168.65.133`
- Ubuntu endpoint: `192.168.65.135`
- Kali test VM: `192.168.65.131`
- VMware NAT gateway: `192.168.65.1`
- VMware DHCP service: `192.168.65.254`

These are private addresses used only to describe this lab setup. Do not expose Splunk Web or receiving ports to the public internet.

## Monitoring Use Cases
- Windows failed logons (Event ID 4625)
- Linux failed SSH authentication
- Linux sudo and privilege-group changes
- Suricata IDS alerts
- Cross-source authentication-failure summaries

## Scope and Limitations
This was a controlled educational environment. The final investigation conclusions apply only to the events reviewed in the lab and should not be generalized beyond that evidence.
