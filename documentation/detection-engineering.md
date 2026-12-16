# Detection Engineering Summary

## Scheduled Detections
The lab included two enabled private scheduled Splunk alerts:

### 1. SSH Brute Force Detection
- Data source: `/var/log/auth.log`
- Behavior: repeated Linux SSH failed-password events
- Detection logic: extract source IP and count failures; trigger when the configured threshold is met
- Schedule: every five minutes
- Trigger condition: search returns results

Representative SPL is in `../splunk-queries/ssh-brute-force.spl`.

### 2. Linux Privilege Group Change Detection
- Data source: `/var/log/auth.log`
- Behavior: a user is added to the `sudo` group
- Detection logic: extract username and group from the authentication log and identify additions to `sudo`
- Schedule: every five minutes
- Trigger condition: search returns results

Representative SPL is in `../splunk-queries/linux-privilege-group-change.spl`.

## Additional Monitoring Searches
The project also included searches for:
- Windows failed logons (Event ID 4625)
- Suricata network alerts
- Combined Windows and Linux authentication failures
- Authentication activity summarized over time

## Analyst Considerations
- A failed-login threshold is a triage signal, not proof of compromise.
- A Suricata signature must be interpreted in context; informational alerts and false positives are possible.
- Validate the source, destination, event details, and surrounding activity before assigning severity.
- Preserve the distinction between attempted access and confirmed successful access.
