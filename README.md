# Wazuh SOC Home Lab | SIEM & XDR Implementation

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Platform](https://img.shields.io/badge/Platform-VirtualBox-orange)
![OS](https://img.shields.io/badge/Endpoint-Windows_10-blue)
![Focus](https://img.shields.io/badge/Focus-Blue_Team%20%7C%20SOC-green)
![Status](https://img.shields.io/badge/Project-In_Progress-yellow)

## Project Overview

This repository documents the development of a hands-on Security Operations Center (SOC) home lab using **Wazuh SIEM/XDR**.

The project focuses on building and operating a practical security monitoring environment, covering the complete workflow from SIEM deployment and endpoint integration to security event collection, monitoring, detection engineering, and alert investigation.

Rather than focusing only on theoretical concepts, this project emphasizes hands-on implementation, configuration, controlled testing, and technical documentation.

The lab is developed incrementally, with each phase introducing new security monitoring capabilities and practical SOC scenarios.

## Project Objectives

- Deploy and configure a centralized Wazuh SIEM/XDR environment.
- Integrate Windows endpoints with the Wazuh server.
- Implement Sysmon for enhanced Windows endpoint telemetry.
- Configure File Integrity Monitoring (FIM).
- Develop and test custom Wazuh detection rules.
- Build customized security dashboards and visualizations.
- Monitor Windows security events and investigate generated alerts.
- Simulate security-related activities in a controlled environment.
- Explore security automation using the Wazuh API and Python.

## Lab Architecture

The environment is hosted on a Windows 11 laptop using Oracle VirtualBox.

### Infrastructure

| Component | Description |
|---|---|
| Host Machine | Windows 11 |
| Virtualization | Oracle VirtualBox |
| SIEM/XDR Platform | Wazuh 4.14 |
| Wazuh Server | Ubuntu Server |
| Endpoint | Windows 10 Pro |
| Endpoint Telemetry | Microsoft Sysmon |
| Sysmon Configuration | Olaf Hartong's Sysmon Modular configuration |
| Data Visualization | Wazuh Dashboard / OpenSearch |
| Automation | Python / Wazuh API (planned) |

### Architecture Overview

```text
                    Windows 11 Host
                          |
                     VirtualBox
                          |
              -------------------------
              |                       |
         Ubuntu Server           Windows 10 Pro
         Wazuh Server            Wazuh Agent
         Wazuh Indexer           Microsoft Sysmon
         Wazuh Dashboard              |
              |                       |
              |<------ Events --------|
              |
       Centralized Monitoring
              |
       Security Event Analysis
              |
       Detection Engineering
              |
       SOC Investigation
              |
       Future Automation
```

## Implementation Roadmap

The project is divided into documented implementation phases.

### Phase 01 – Wazuh Server Deployment and Configuration

**Status:** Completed

- Prepared the Ubuntu Server virtual machine.
- Installed the Wazuh all-in-one deployment.
- Accessed the Wazuh Dashboard.
- Retrieved and secured generated credentials.
- Enabled Wazuh archives.
- Configured Filebeat to process archived events.
- Created an archive index pattern and verified collected events.

**Documentation:** [Part 01 – Wazuh Server Deployment and Configuration](Documentation/SOC_Home_Lab_Part_01_Wazuh_Server_Deployment_and_Configuration.pdf)

### Phase 02 – Agent Deployment and Sysmon Integration

**Status:** Completed

- Deployed a Windows 10 endpoint.
- Installed and registered the Wazuh Windows agent.
- Connected the endpoint to the centralized Wazuh server.
- Installed Microsoft Sysmon.
- Integrated Sysmon event collection with the Wazuh agent.
- Configured Olaf Hartong's Sysmon configuration to improve endpoint telemetry.

**Documentation:** [Part 02 – Agent Deployment and Sysmon Integration](Documentation/SOC_Home_Lab_Part_02_Agent_Deployment_and_Sysmon_Integration.pdf)

### Phase 03 – Wazuh Dashboard Creation and Customization

**Status:** Completed

- Explored Wazuh Dashboard monitoring capabilities.
- Worked with Wazuh alert and archive data.
- Created a customized security dashboard.
- Developed visualizations for monitoring Windows security activity.
- Built queries to identify important Windows security events.

**Documentation:** [Part 03 – Wazuh Dashboard Creation and Customization](Documentation/SOC_Home_Lab_Part_03_Wazuh_Dashboard_Creation_and_Customization.pdf)

### Phase 04 – File Integrity Monitoring and Custom Detection Rules

**Status:** Completed

- Configured File Integrity Monitoring (FIM) on the Windows endpoint.
- Monitored a dedicated directory for real-time file changes.
- Tested file modification detection and verified generated FIM events.
- Developed a custom Wazuh detection rule using XML.
- Implemented detection logic for Windows Guest account enablement.
- Used Windows Security Event ID 4722 as the detection indicator.
- Tested the custom rule and verified the generated alert in the Wazuh Alerts index.

**Documentation:** [Part 04 – File Integrity Monitoring and Custom Detection Rules](Documentation/SOC_Home_Lab_Part_04_File_Integrity_Monitoring_and_Custom_Detection_Rules.pdf)

**Custom Detection Rule:** [Windows Guest Account Enabled – Rule 100472](Custom-Rules/windows-guest-account-enabled.xml)

## Custom Detection Rules

This section contains custom Wazuh detection rules developed and tested as part of the lab.

| Rule ID | Detection | Event ID | Severity |
|---|---|---|---|
| 100472 | Windows Guest account enabled | 4722 | 10 |

### Windows Guest Account Enabled

**Detection objective:** Identify when the built-in Windows Guest account is enabled.

**Detection logic:**
- Monitor Windows Security Event ID 4722.
- Inspect the affected account using `win.eventdata.targetUserName`.
- Match the account name against `Guest`, ignoring capitalization.

**Validation:** Enabled the Guest account in the Windows endpoint and verified that Wazuh generated an alert matching custom rule ID `100472`.

**Rule file:** [windows-guest-account-enabled.xml](Custom-Rules/windows-guest-account-enabled.xml)

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Wazuh | SIEM/XDR and endpoint monitoring |
| Ubuntu Server | Wazuh server infrastructure |
| Windows 10 | Monitored endpoint |
| Windows 11 | Host operating system |
| Oracle VirtualBox | Virtual machine management |
| Microsoft Sysmon | Detailed Windows endpoint telemetry |
| OpenSearch | Security data indexing and visualization |
| PowerShell | Windows administration and testing |
| XML | Custom detection rule development |
| Python | Planned security automation |
| Wazuh API | Planned security automation and integration |

## Repository Structure

```text
Wazuh-SOC-Home-Lab/
│
├── README.md
│
├── Documentation/
│   ├── SOC_Home_Lab_Part_01_Wazuh_Server_Deployment_and_Configuration.pdf
│   ├── SOC_Home_Lab_Part_02_Agent_Deployment_and_Sysmon_Integration.pdf
│   ├── Part_03_Wazuh_Dashboard_Creation_and_Customization.pdf
│   └── SOC_Home_Lab_Part_04_File_Integrity_Monitoring_and_Custom_Detection_Rules.pdf
│
├── Screenshots/
│   ├── Architecture/
│   ├── Wazuh-Server/
│   ├── Agents/
│   ├── Sysmon/
│   └── Dashboards/
│
├── Custom-Rules/
│   ├── README.md
│   └── windows-guest-account-enabled.xml
│
├── Attack-Simulations/
│
├── Investigations/
│
└── Automation/
```

## Practical Skills Demonstrated

Through this project, I have gained hands-on experience with:

- SIEM deployment and administration.
- Windows endpoint integration and monitoring.
- Sysmon telemetry collection.
- Centralized security event and log management.
- File Integrity Monitoring configuration and testing.
- Custom detection rule development and validation.
- Windows security event analysis.
- Security dashboards and data visualization.
- Detection engineering fundamentals.

## Future Development

The lab will continue to evolve with additional SOC capabilities, including:

- Controlled attack simulations.
- Advanced Windows security event investigations.
- Additional custom detection rules.
- Alert triage and incident investigation workflows.
- Wazuh API integration.
- Python-based security automation.

## Disclaimer

This project is developed strictly for educational and professional development purposes.

All security testing and attack simulations are performed within an isolated, controlled virtual lab environment.

## Feedback and Collaboration

I welcome feedback, suggestions, and technical discussions from SOC analysts, cybersecurity professionals, and fellow learners.

If you have recommendations for improving the lab, detection logic, or investigation methodology, feel free to open an issue or start a discussion.

---

**Author:** Abdelrahman Ahmed

**Focus:** SOC Analysis | Blue Team | SIEM | Detection Engineering

**LinkedIn:** [Abdelrahman Ahmed](https://www.linkedin.com/in/abdalrahmanahmed54/)

**GitHub:** [Abdalrahmanahmedd](https://github.com/Abdalrahmanahmedd)

*Building practical cybersecurity skills, one detection at a time.*
