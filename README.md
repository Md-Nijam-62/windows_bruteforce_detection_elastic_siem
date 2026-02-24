# Windows Brute Force Detection using Elastic SIEM

## Objective

Detect multiple failed Windows logon attempts (Event ID 4625) using a threshold-based detection rule in Elastic Security to simulate brute-force attack detection in a SOC environment.


## Environment

- Windows Server (AD + Elastic Stack)
- Windows 10 (Domain Joined Client)
- Winlogbeat installed on client


## Log Source

Windows Security Event Log  
Event ID 4625 — Failed Logon



## Detection Logic

Threshold rule configured in Elastic Security:

- Query: event.code: 4625
- Condition: 5 failed login attempts
- Time Window: 5 minutes
- Grouped by: user.name



## Alert Evidence

![Logs](screenshots/02-discover-4625-logs.png)

![Alert](screenshots/11_Custom_Rule_4625_Alert.png)




## Skills Demonstrated

- Windows Event Log analysis
- Winlogbeat configuration
- Elastic Security rule creation
- Threshold-based detection engineering
- Active Directory log investigation
- SOC alert validation workflow



