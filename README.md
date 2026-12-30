# SOCShield — Detection Lab

A hands-on cybersecurity home lab designed to simulate an enterprise Active Directory environment and develop practical Security Operations Center (SOC) detection and investigation capabilities.

The project combines Windows Server 2022, Windows 11, Kali Linux, Splunk Cloud, Sysmon, and Windows security telemetry to develop and validate eight security detection use cases.

> **Project status:** The lab implementation and detection testing were completed during the Splunk Cloud trial. The trial has since expired, so live SIEM access and telemetry forwarding are currently unavailable. Detection queries, documentation, and validation evidence are preserved in this repository.

## Project Overview

SOCShield — Detection Lab simulates an enterprise environment in which security events are generated, collected, analysed, and investigated.

The project focuses on:

- Active Directory authentication monitoring.
- Endpoint process and registry activity.
- Windows Defender configuration monitoring.
- Network reconnaissance detection.
- SPL-based detection engineering.
- Controlled security testing and investigation.

## Lab Architecture

![SOCShield Detection Lab Architecture](Documentation/Architecture.png)

### Environment

| Component | Operating System | IP Address | Purpose |
|---|---|---|---|
| DC01 | Windows Server 2022 | 192.168.56.10 | Active Directory and DNS |
| CLIENT01 | Windows 11 | 192.168.56.20 | Endpoint monitoring |
| KALI01 | Kali Linux | 192.168.56.30 | Security testing |
| Splunk Cloud | Cloud Platform | Cloud-hosted | Central SIEM |

**Active Directory Domain:** `soclab.local`

**Host-only Network:** `192.168.56.0/24`

### Technology Stack

- Oracle VirtualBox
- Windows Server 2022
- Windows 11
- Kali Linux
- Active Directory Domain Services
- Splunk Cloud
- Splunk Universal Forwarder
- Sysmon
- Windows Defender
- Splunk Search Processing Language (SPL)

## Detection Use Cases

Eight detection use cases were developed and tested.

| Detection ID | Detection Use Case | Category |
|---|---|---|
| DET-AD-001 | Multiple Failed Authentication Attempts | Active Directory |
| DET-ENDPOINT-001 | Suspicious PowerShell Encoded Command | Endpoint |
| DET-NET-001 | Suspicious Inbound Port Scanning | Network |
| DET-ENDPOINT-002 | Windows Registry Run Key Modification | Endpoint |
| DET-AD-002 | Password Spraying Across Multiple Accounts | Active Directory |
| DET-AD-003 | Successful Login Following Multiple Failed Attempts | Active Directory |
| DET-AD-004 | Suspicious Account Creation and Privilege Changes | Active Directory |
| DET-ENDPOINT-003 | Windows Defender Exclusion Modification | Endpoint |

Individual SPL queries are available in the [`Detection-Rules`](Detection-Rules/) directory.

## Detection Engineering and Validation

The project used controlled testing activities to generate security events and evaluate the corresponding detection logic.

### Data Sources

- **Windows Security Event Logs:** Authentication failures, successful logons, account creation, account enablement, and privileged group membership changes.
- **Sysmon Operational Logs:** Process creation and registry modification activity.
- **Windows Defender Operational Logs:** Defender configuration and exclusion modifications.
- **Network Activity:** Controlled port-scanning activity.

### Validation Notes

The eight detection searches and associated controlled test activities were documented.

- DET-AD-003: Detection search and controlled test validated. Final Log Event output verification remains outstanding.
- DET-AD-004: Detection search and controlled test validated. Some email field mappings and final Log Event output verification remain outstanding.
- DET-ENDPOINT-003: Detection, email alert delivery, and Log Event generation tested.

Detailed testing results and limitations are documented in the investigation report.

## Repository Structure

```text
SOCShield-Detection-Lab/
│
├── README.md
│
├── Documentation/
│   ├── Architecture.md
│   ├── Architecture.png
│   ├── Installation-Guide.md
│   ├── Configuration-Guide.md
│   ├── Detection-Use-Case.md
│   ├── Investigation-Report.md
│   └── Technical-Development-Journal.md
│
├── Detection-Rules/
│   ├── DET-AD-001-...
│   ├── DET-AD-002-...
│   ├── DET-AD-003-...
│   ├── DET-AD-004-...
│   ├── DET-ENDPOINT-001-...
│   ├── DET-ENDPOINT-002-...
│   ├── DET-ENDPOINT-003-...
│   └── DET-NET-001-...
│
├── Reports/
├── Screenshots/
└── Scripts/
```

## Documentation

| Document | Description |
|---|---|
| [Architecture](Documentation/Architecture.md) | Lab infrastructure and network architecture |
| [Installation Guide](Documentation/Installation-Guide.md) | Virtual machine and operating system installation |
| [Configuration Guide](Documentation/Configuration-Guide.md) | Security telemetry and monitoring configuration |
| [Detection Use Cases](Documentation/Detection-Use-Case.md) | Detection logic and SPL queries |
| [Investigation Report](Documentation/Investigation-Report.md) | Testing, investigation results, and validation evidence |
| [Technical Development Journal](Documentation/Technical-Development-Journal.md) | Chronological development and troubleshooting record |

## Current Project Status

The lab infrastructure and detection engineering activities were implemented during the Splunk Cloud trial.

The trial has expired, and the live SIEM service is currently unavailable. This repository is intended to preserve the completed implementation, detection logic, technical documentation, and supporting evidence.

## Future Improvements

Potential extensions include:

- Improving detection correlation and reducing false positives.
- Completing outstanding alert field mappings.
- Developing security monitoring dashboards.
- Improving investigation workflows.
- Expanding detection coverage.
- Improving lab portability and reproducibility.

## Disclaimer

This project was developed in an isolated home lab for educational and cybersecurity skill-development purposes.

All security testing activities were conducted within the controlled lab environment.

The detection queries and documentation are provided for learning, research, and defensive security use.
