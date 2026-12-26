# Elastic Security Operations Centre (SOC) Lab

## Overview

This repository documents a hands-on Security Operations Centre (SOC) lab built using the Elastic Stack.

The purpose of this project is to develop and demonstrate practical skills in Security Information and Event Management (SIEM), security monitoring, log analysis, detection engineering, threat hunting and incident investigation.

The lab uses a virtualized environment running Ubuntu, Docker, Elasticsearch and Kibana, with Windows endpoint telemetry planned as a key data source.

## Objectives

- Build and configure an Elastic SIEM environment.
- Collect and analyse security logs from Windows and Linux systems.
- Develop SOC dashboards and security visualisations.
- Create and test security detection rules.
- Investigate suspicious activity and authentication events.
- Practise threat hunting using KQL.
- Map detection scenarios to MITRE ATT&CK.
- Document security investigations and findings.

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu | Lab operating system |
| VMware | Virtualisation |
| Docker | Container management |
| Elasticsearch | Log storage and search |
| Kibana | SIEM dashboards and analysis |
| Elastic Agent | Endpoint data collection |
| Windows Event Logs | Endpoint security telemetry |
| Sysmon | Detailed Windows event monitoring |
| KQL | Security event investigation |

## Project Structure

```text
elastic-security-operations-centre/
│
├── 01-elastic-fundamentals/
├── 02-log-ingestion/
├── 03-soc-dashboards/
├── 04-detection-engineering/
├── 05-threat-hunting/
├── 06-incident-investigations/
├── screenshots/
├── sample-data/
└── README.md
```

## Planned Projects

### 1. Elastic Fundamentals
Installation, configuration, data views, Discover, KQL and Elasticsearch basics.

### 2. Log Ingestion
Collection and analysis of Windows and Linux event logs using Elastic Agent.

### 3. SOC Dashboards
Security monitoring dashboards covering authentication activity, endpoint events and security trends.

### 4. Detection Engineering
Development and testing of detection rules for suspicious activity, failed logins and potential security incidents.

### 5. Threat Hunting
Proactive investigation using KQL, event correlation and MITRE ATT&CK techniques.

### 6. Incident Investigations
Practical security investigations, timelines, findings and incident reports.

## Learning Outcomes

This lab aims to demonstrate practical experience with:

- SIEM operations and administration
- Security event monitoring and analysis
- Log management and investigation
- Detection engineering
- Threat hunting
- Incident response
- MITRE ATT&CK framework

## Disclaimer

This repository is intended for educational and portfolio purposes. All demonstrations use synthetic, sample or authorised lab data. No confidential organisational or production security data is included.

## Project Status

**Status:** In development.

Projects, screenshots, queries and investigation documentation will be added as the lab progresses.
