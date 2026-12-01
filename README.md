# Active Directory Attack and Defense Lab

A practical cybersecurity lab focused on Active Directory security, identity-based attack simulation, threat detection, investigation, and enterprise Windows environment hardening.

## Project Overview

Active Directory (AD) is a critical identity and access management component in many enterprise Windows environments. Misconfigurations, weak authentication controls, excessive privileges, and identity-based attacks can expose organizations to significant security risks.

This project aims to build a controlled Windows Active Directory environment to simulate common attack techniques, investigate security events, develop detection strategies, and implement defensive controls.

The lab follows an attack-and-defense approach, connecting adversary techniques with practical detection and mitigation strategies.

**Project Status:** Planned

## Project Objectives

- Deploy a Windows Active Directory lab environment.
- Understand domain authentication and authorization.
- Simulate common Active Directory attack techniques safely.
- Investigate authentication and privilege-related events.
- Detect suspicious account and group modifications.
- Identify Active Directory misconfigurations.
- Develop detection rules and monitoring strategies.
- Implement Group Policy and identity security hardening.
- Map attack techniques to MITRE ATT&CK.

## Technology Stack

| Technology | Purpose |
|---|---|
| Windows Server | Domain Controller |
| Windows 10/11 | Domain-joined endpoints |
| Active Directory Domain Services | Identity and domain management |
| Group Policy | Security configuration and enforcement |
| PowerShell | Administration and security auditing |
| Sysmon | Endpoint telemetry |
| Wazuh | Security monitoring and alerting |
| BloodHound Community Edition | Active Directory relationship analysis |
| MITRE ATT&CK | Adversary technique mapping |
| Wireshark | Network traffic investigation |

## Planned Lab Architecture

```text
           Active Directory Lab
                   |
          +--------+--------+
          |                 |
          v                 v
    Windows Server      Windows Client
    Domain Controller   Domain Joined
          |                 |
          +--------+--------+
                   |
                   v
           Security Telemetry
                   |
                   v
             Sysmon / Logs
                   |
                   v
             Wazuh Manager
                   |
                   v
          Detection & Investigation
                   |
                   v
          MITRE ATT&CK Mapping
                   |
                   v
          Defensive Hardening
```

## Planned Attack Scenarios

All attack simulations will be performed only in the isolated lab.

| Scenario | Description | Defensive Focus |
|---|---|---|
| Password Spraying | Simulate repeated authentication attempts | Account monitoring and lockout policies |
| Kerberoasting | Study service ticket abuse | Service account security and event monitoring |
| AS-REP Roasting | Examine accounts without Kerberos pre-authentication | Authentication policy hardening |
| Privilege Escalation | Investigate excessive permissions | Least privilege |
| Account Creation Abuse | Simulate unauthorized account creation | Account auditing |
| Group Membership Modification | Detect suspicious privileged group changes | Privileged access monitoring |
| DCSync Abuse | Study replication privilege abuse | Directory replication permissions |
| Golden Ticket Concepts | Understand Kerberos ticket forgery risks | Domain controller protection |

## Detection and Monitoring

The project will investigate relevant Windows Security and Sysmon events.

| Event ID | Security Significance |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4672 | Special privileges assigned |
| 4688 | Process creation |
| 4720 | User account created |
| 4728 | Member added to a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 4768 | Kerberos authentication ticket requested |
| 4769 | Kerberos service ticket requested |
| 4771 | Kerberos pre-authentication failed |
| 4740 | User account locked out |
| 7045 | New service installed |

## Defensive Security Controls

- Enforce strong password policies.
- Apply least-privilege access controls.
- Audit privileged account activity.
- Monitor suspicious authentication patterns.
- Secure service accounts.
- Apply Group Policy security baselines.
- Restrict unnecessary administrative privileges.
- Monitor domain controller activity.
- Implement appropriate account lockout policies.
- Review Active Directory permissions regularly.

## MITRE ATT&CK Mapping

Planned technique coverage includes:

| Technique | ID |
|---|---|
| Brute Force | T1110 |
| Account Discovery | T1087 |
| Domain Account Discovery | T1087.002 |
| Kerberoasting | T1558.003 |
| DCSync | T1003.006 |
| Valid Accounts | T1078 |
| Account Manipulation | T1098 |

## Repository Structure

```text
active-directory-attack-defense/
│
├── README.md
├── architecture/
│   └── lab-architecture.md
├── deployment/
│   └── setup-guide.md
├── attack-scenarios/
│   ├── authentication/
│   ├── kerberos/
│   └── privilege-abuse/
├── detections/
│   ├── wazuh/
│   ├── sigma/
│   └── sysmon/
├── hardening/
│   ├── group-policy/
│   └── security-baselines/
├── investigations/
├── screenshots/
└── reports/
```

## Testing and Validation

Each scenario will document:

- Attack simulation procedure.
- Expected Windows event logs.
- Relevant Sysmon telemetry.
- Detection logic and alert output.
- MITRE ATT&CK mapping.
- Investigation findings.
- Recommended mitigation.
- Validation results.

## Security and Safety

- All attack simulations will occur in an isolated lab.
- No unauthorized domain or production environment will be tested.
- No real organizational credentials or sensitive data will be used.
- Test accounts and synthetic data will be used.
- Domain controller snapshots and recovery procedures will be maintained.

## Expected Outcomes

- A functional Active Directory security lab.
- Practical understanding of Windows domain attacks.
- Detection rules for identity-based threats.
- Improved Windows security monitoring skills.
- Documented attack investigation workflows.
- Practical Active Directory hardening recommendations.

## Author

**Cyber Threat Intelligence Analyst**

Focus Areas:
- Cyber Threat Intelligence
- Security Operations
- Active Directory Security
- Incident Response
- Threat Hunting
- Detection Engineering
- Digital Forensics

## Disclaimer

This repository is an independent cybersecurity research and learning project intended for authorized testing and educational purposes only.
