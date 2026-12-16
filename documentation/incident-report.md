# SOC Incident Investigation Report

**Incident:** Suspected SSH Brute-Force Activity  
**Severity:** Medium (exercise assessment)  
**Disposition:** Investigated — no confirmed compromise in reviewed evidence  
**Environment:** Splunk Enterprise, Windows, Ubuntu Linux, Kali Linux, Suricata

## 1. Incident Summary
Splunk searches identified repeated failed SSH authentication events associated with the Kali Linux test system. The investigation reviewed Linux authentication logs, successful SSH authentication events, and Suricata network alerts.

## 2. Evidence Reviewed
- 12 failed SSH authentication events associated with `192.168.65.131` (Kali test VM).
- 6 failed SSH authentication events associated with `192.168.65.135` (Ubuntu endpoint address).
- A reviewed successful SSH login for user `roshan` originated from `192.168.65.1`.
- No successful SSH authentication from `192.168.65.131` was identified in the reviewed results.
- Suricata recorded 72 informational alerts named `ET INFO Possible Kali Linux hostname in DHCP Request Packet`, from `192.168.65.131` to `192.168.65.254`.

## 3. Analysis
The repeated failed SSH attempts from the Kali test system were consistent with the controlled authentication testing performed in the lab. The successful login event reviewed originated from the VMware NAT gateway address, not the Kali test VM.

The Suricata DHCP alert indicated that the Kali hostname was present in a DHCP request. It was informational and did not, by itself, demonstrate malicious activity or successful exploitation.

The available evidence did not establish successful unauthorized access or a confirmed system compromise.

## 4. Severity Assessment
**Medium (for this exercise).** Repeated authentication failures warranted investigation and continued monitoring. The evidence reviewed did not establish a successful compromise.

## 5. Recommended Response
- Continue monitoring SSH authentication failures and successful logins.
- Review successful authentication events that follow repeated failures.
- Restrict SSH access to trusted systems and use strong authentication.
- Escalate if additional evidence indicates successful unauthorized access or system compromise.

## 6. Tools Used
- Splunk Enterprise and SPL
- Splunk Universal Forwarder
- Windows Security Event Logs
- Ubuntu `/var/log/auth.log`
- Suricata EVE JSON alerts
- Wireshark
- VMware Workstation Pro

## 7. Final Disposition
Investigation completed. Suspicious authentication activity was identified and reviewed. No confirmed compromise was established in the available lab evidence. Continued monitoring was recommended.

## Evidence Caveat
Counts and conclusions above reflect the searches and results captured during this lab exercise. The report does not claim that every possible event or attack path was exhaustively investigated.
