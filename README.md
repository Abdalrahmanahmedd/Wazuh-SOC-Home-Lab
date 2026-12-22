# Wazuh SOC Home Lab | SIEM & XDR Implementation

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Platform](https://img.shields.io/badge/Platform-VirtualBox-orange)
![OS](https://img.shields.io/badge/Endpoint-Windows_10-blue)
![Focus](https://img.shields.io/badge/Focus-Blue_Team%20%7C%20SOC-green)
![Status](https://img.shields.io/badge/Project-In_Progress-yellow)

## Project Overview

This repository documents the development of a hands-on Security Operations Center (SOC) home lab using **Wazuh SIEM/XDR**.

The purpose of this project is to build a practical security monitoring environment where I can explore how SOC operations work, from endpoint monitoring and log collection to security event detection, alert investigation, and automation.

Rather than focusing only on theoretical concepts, this project emphasizes practical implementation, configuration, testing, and documenting the entire process.

The lab is being developed incrementally, with each phase introducing new capabilities and security monitoring scenarios.

## Project Objectives

- Deploy and configure a centralized Wazuh SIEM/XDR environment.
- Integrate Windows endpoints with the Wazuh server.
- Implement Sysmon for enhanced Windows telemetry collection.
- Configure File Integrity Monitoring (FIM).
- Develop and customize Wazuh detection rules.
- Build security dashboards and visualize endpoint activity.
- Simulate security events and investigate generated alerts.
- Explore automation opportunities using the Wazuh API.
- Develop practical SOC investigation and detection engineering skills.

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
| Automation | Python / Wazuh API (planned) |

### Architecture Overview

```text
                  Windows 11 Host
                        |
                   VirtualBox
                        |
              ---------------------
              |                   |
         Ubuntu Server       Windows 10 Pro
         Wazuh Server        Wazuh Agent
         Wazuh Indexer       Microsoft Sysmon
         Wazuh Dashboard          |
              |                   |
              |<---- Events ------|
              |
       Centralized Monitoring
              |
       Detection & Analysis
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
- Retrieved and secured the generated credentials.
- Enabled Wazuh archives.
- Configured Filebeat to process archived events.
- Created an archive index pattern and verified collected events.

Documentation: [Part 01 – Wazuh Server Deployment and Configuration](Documentation/SOC_Home_Lab_Part_01_Wazuh_Server_Deployment_and_Configuration.pdf)

### Phase 02 – Agent Deployment and Sysmon Integration

**Status:** Completed

- Deployed a Windows 10 endpoint.
- Installed and registered the Wazuh Windows agent.
- Connected the endpoint to the centralized Wazuh server.
- Installed Microsoft Sysmon.
- Integrated Sysmon event collection with the Wazuh agent.
- Configured an external Sysmon configuration to improve endpoint telemetry.

Documentation: [Part 02 – Agent Deployment and Sysmon Integration](Documentation/SOC_Home_Lab_Part_02_Agent_Deployment_and_Sysmon_Integration.pdf)

### Phase 03 – Wazuh Dashboard Creation and Customization

**Status:** Completed

- Explored the Wazuh Dashboard and its monitoring capabilities.
- Worked with Wazuh alert and archive data.
- Created a customized dashboard.
- Developed visualizations for monitoring Windows security activity.
- Built queries to identify important Windows security events.

Documentation: [Part 03 – Wazuh Dashboard Creation and Customization](Documentation/SOC_Home_Lab_Part_03_Wazuh_Dashboard_Creation_and_Customization.pdf)

### Phase 04 – File Integrity Monitoring and Custom Detection Rules

**Status:** In Progress

Planned implementation:

- Configure File Integrity Monitoring (FIM).
- Monitor selected Windows directories.
- Detect file creation, modification, and deletion.
- Generate and analyze FIM alerts.
- Develop custom Wazuh detection rules.
- Test detection logic using controlled security scenarios.

Documentation: Coming soon.

### Future Phases

Additional capabilities will be introduced as the lab develops:

- Controlled attack simulations.
- Windows security event investigations.
- Custom detection engineering.
- Alert triage and incident investigation.
- Wazuh API integration.
- Python-based security automation.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Wazuh | SIEM/XDR and endpoint monitoring |
| Ubuntu Server | Wazuh server infrastructure |
| Windows 10 | Monitored endpoint |
| Windows 11 | Host operating system |
| VirtualBox | Virtual machine management |
| Microsoft Sysmon | Detailed Windows telemetry |
| OpenSearch | Security data indexing and visualization |
| PowerShell | Windows administration and testing |
| Python | Future security automation |

## Repository Structure

```text
Wazuh-SOC-Home-Lab/
│
├── README.md
│
├── Documentation/
│   ├── Part_01_Wazuh_Server_Deployment.pdf
│   ├── Part_02_Agent_Deployment_and_Sysmon.pdf
│   ├── Part_03_Dashboard_Creation.pdf
│   └── Part_04_FIM_and_Custom_Rules.pdf
│
├── Screenshots/
│   ├── Architecture/
│   ├── Wazuh-Server/
│   ├── Agents/
│   ├── Sysmon/
│   └── Dashboards/
│
├── Custom-Rules/
├── Attack-Simulations/
├── Investigations/
└── Automation/
```

## Learning Outcomes

Through this project, I aim to strengthen my practical understanding of:

- SIEM deployment and administration.
- Endpoint telemetry and centralized log management.
- Windows security event analysis.
- File integrity monitoring.
- Detection engineering and rule development.
- SOC alert triage and investigation.
- Security monitoring and visualization.
- Security automation and API integration.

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
