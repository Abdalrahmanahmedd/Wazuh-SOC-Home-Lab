# Wazuh SOC Home Lab | SIEM & XDR Implementation

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Platform](https://img.shields.io/badge/Platform-VirtualBox-orange)
![Endpoints](https://img.shields.io/badge/Endpoints-Windows%20%7C%20Linux-blue)
![Focus](https://img.shields.io/badge/Focus-Blue_Team%20%7C%20SOC-green)
![Status](https://img.shields.io/badge/Project-In_Progress-yellow)

## Project Overview

This repository documents the development of a hands-on Security Operations Center (SOC) home lab using **Wazuh SIEM/XDR**.

The project focuses on building and operating a practical security monitoring environment, covering the complete workflow from SIEM deployment and endpoint integration to security event collection, monitoring, detection engineering, alert investigation, and automated incident response.

The lab supports both **Windows and Linux endpoint monitoring**, using Microsoft Sysmon on Windows and Sysmon for Linux to collect additional endpoint telemetry.

Beyond monitoring and detection, the project explores how security events can trigger automated responses. This includes implementing Wazuh Active Response to automatically block source IP addresses associated with detected SSH brute-force activity.

Rather than focusing only on theoretical concepts, this project emphasizes hands-on implementation, configuration, controlled testing, and technical documentation.

The lab is developed incrementally, with each phase introducing new security monitoring capabilities and practical SOC scenarios.

## Project Objectives

- Deploy and configure a centralized Wazuh SIEM/XDR environment.
- Integrate Windows and Linux endpoints with the Wazuh server.
- Implement Sysmon on Windows and Linux for enhanced endpoint telemetry.
- Configure File Integrity Monitoring (FIM) across Windows and Linux endpoints.
- Develop and test custom Wazuh detection rules.
- Build customized security dashboards and visualizations.
- Monitor security events across different operating systems.
- Investigate generated security alerts and endpoint activities.
- Simulate security-related activities in a controlled environment.
- Implement automated endpoint responses using Wazuh Active Response.
- Explore security automation using the Wazuh API and Python.

## Lab Architecture

The environment is hosted on a Windows 11 laptop using Oracle VirtualBox.

The lab uses a centralized Wazuh server to monitor different endpoint operating systems.

Due to available hardware resources, the Windows and Linux endpoint virtual machines are operated **one at a time**, while the Wazuh Server remains available for centralized monitoring.

### Infrastructure

| Component | Description |
|---|---|
| Host Machine | Windows 11 |
| Virtualization | Oracle VirtualBox |
| SIEM/XDR Platform | Wazuh 4.14 |
| Wazuh Server | Ubuntu Server |
| Windows Endpoint | Windows 10 Pro |
| Linux Endpoint | Ubuntu Server |
| Windows Endpoint Telemetry | Microsoft Sysmon |
| Linux Endpoint Telemetry | Sysmon for Linux |
| Windows Sysmon Configuration | Olaf Hartong's Sysmon Modular configuration |
| Linux Sysmon Configuration | Microsoft MSTIC-Sysmon collect-all.xml |
| Remote Connectivity | Tailscale |
| Data Visualization | Wazuh Dashboard / OpenSearch |
| Automated Response | Wazuh Active Response / firewall-drop |
| Automation | Python / Wazuh API (planned) |

### Architecture Overview

```text
                     Windows 11 Host
                          |
                       VirtualBox
                          |
                +-----------+-----------+
                |                       |
           Ubuntu Server           Endpoint VMs
           Wazuh Server                  |
           Wazuh Indexer          +------+------+
           Wazuh Dashboard        |             |
                |             Windows 10    Ubuntu Linux
                |             (Option 1)    (Option 2)
                |                 |             |
                |             Wazuh Agent   Wazuh Agent
                |             Windows Sysmon Linux Sysmon
                |                 |             |
                +-----------------+-------------+
                          |
                  Centralized Monitoring
                          |
                   Security Event Analysis
                          |
                   Detection Engineering
                          |
                    SOC Investigation
                          |
                  Automated Incident Response
                          |
                    Future Automation
```

**Resource Consideration:** Only one endpoint VM (Windows or Linux) runs at a time to maintain sufficient resources for the Wazuh Server.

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

**Windows FIM:**

- Configured File Integrity Monitoring (FIM) on the Windows endpoint.
- Added `C:\Company Data` as a real-time monitored directory.
- Modified a test file and verified the generated FIM event in the Wazuh Dashboard.

**Linux FIM:**

- Configured File Integrity Monitoring on the Linux endpoint.
- Added `/opt/company-data` as a real-time monitored directory.
- Created a test file named `payroll.txt`.
- Modified the test file and verified the generated FIM event in the Wazuh Dashboard.

**Custom Detection Rules:**

- Developed a custom Wazuh detection rule using XML.
- Implemented detection logic for Windows Guest account enablement.
- Used Windows Security Event ID 4722 as the detection indicator.
- Tested the custom rule and verified the generated alert in the Wazuh Alerts index.

**Documentation:** [Part 04 – File Integrity Monitoring and Custom Detection Rules](Documentation/SOC_Home_Lab_Part_04_File_Integrity_Monitoring_and_Custom_Detection_Rules.pdf)

**Custom Detection Rule:** [Windows Guest Account Enabled – Rule 100472](Custom-Rules/windows-guest-account-enabled.xml)

### Linux Endpoint Integration – Ubuntu and Sysmon for Linux

**Status:** Completed

Expanded the lab to support Linux endpoint monitoring alongside the existing Windows environment.

- Created a dedicated Ubuntu Server virtual machine for Linux endpoint monitoring.
- Allocated 2 GB RAM, 3 CPU cores, and 40 GB of virtual disk space.
- Configured OpenSSH for remote administration.
- Integrated Tailscale for remote connectivity.
- Prepared the Ubuntu environment and updated installed packages.
- Installed the Wazuh Linux agent for centralized endpoint monitoring.
- Installed Sysmon for Linux using Microsoft's official package repository.
- Configured Sysmon using the Microsoft MSTIC-Sysmon `collect-all.xml` configuration.
- Verified Sysmon event generation and collection through Wazuh Archives.

**Documentation:** [Linux Endpoint Deployment and Sysmon Integration](Documentation/SOC_Home_Lab_Linux_Endpoint_and_Sysmon_Integration.pdf)

### Part 05 – Wazuh Active Response and SSH Brute-Force Prevention

**Status:** Completed

Implemented Wazuh Active Response to move beyond passive security monitoring and enable automated responses to detected threats.

The objective was to detect repeated failed SSH authentication attempts and automatically block the source IP address responsible for the activity.

**Custom Detection Rule:**

- Created custom Wazuh rule `100101`.
- Configured detection for three failed SSH authentication attempts.
- Implemented event correlation using the same source IP address.
- Set a detection timeframe of 120 seconds.
- Assigned severity level 10.
- Mapped the detection to MITRE ATT&CK technique `T1110.001 – Password Guessing`.
- Tested the rule and verified the generated brute-force alert.

**Active Response Implementation:**

- Explored the built-in Wazuh Active Response scripts.
- Configured the `firewall-drop` command in `ossec.conf`.
- Associated Active Response with custom rule `100101`.
- Configured response execution on the local endpoint.
- Restarted the Wazuh Manager and verified the available Active Response commands.
- Generated controlled SSH brute-force activity from the Windows host.
- Verified automatic source IP blocking through connectivity testing.
- Inspected Linux iptables rules to identify the blocked source IP.
- Restored network connectivity by removing the corresponding blocking rules.

**Documentation:** [Part 05 – Wazuh Active Response and SSH Brute-Force Prevention](Documentation/SOC_Home_Lab_Wazuh_Active_Response_and_SSH_Brute_Force_Prevention.pdf)

## Custom Detection Rules

This section contains custom Wazuh detection rules developed and tested as part of the lab.

| Rule ID | Detection | Event / Source | Severity |
|---|---|---|---|
| 100472 | Windows Guest account enabled | Windows Event ID 4722 | 10 |
| 100101 | SSH brute-force detection | Rule 5760 correlation | 10 |

### Windows Guest Account Enabled – Rule 100472

**Detection objective:** Identify when the built-in Windows Guest account is enabled.

**Detection logic:**

- Monitor Windows Security Event ID 4722.
- Inspect the affected account using `win.eventdata.targetUserName`.
- Match the account name against `Guest`, ignoring capitalization.

**Validation:** Enabled the Guest account in the Windows endpoint and verified that Wazuh generated an alert matching custom rule ID `100472`.

**Rule file:** [windows-guest-account-enabled.xml](Custom-Rules/windows-guest-account-enabled.xml)

### SSH Brute-Force Detection – Rule 100101

**Detection objective:** Identify repeated failed SSH password authentication attempts originating from the same source IP address.

**Detection logic:**

- Use existing Wazuh rule `5760` as the matching event source.
- Correlate three matching events.
- Require the events to originate from the same source IP using `<same_source_ip />`.
- Apply a correlation timeframe of 120 seconds.
- Generate a severity level 10 alert.

**MITRE ATT&CK Mapping:** T1110.001 – Password Guessing.

**Validation:** Generated three failed SSH authentication attempts from the Windows host and verified that Wazuh successfully triggered custom rule `100101`.

**Active Response:** Associated the detection rule with the built-in `firewall-drop` script to automatically block the offending source IP address.

## Automated Incident Response

This section demonstrates how Wazuh can move beyond detecting suspicious activity to performing automated security actions.

### SSH Brute-Force Response Workflow

```text
Windows Host
     |
     | Failed SSH Authentication Attempts
     v
Linux Endpoint
     |
     | Authentication Events
     v
Wazuh Detection Engine
     |
     | Custom Rule 100101
     | 3 attempts / 120 seconds
     v
Wazuh Active Response
     |
     | firewall-drop
     v
Linux Firewall (iptables)
     |
     | Block Source IP
     v
Network Connectivity Interrupted
```

**Response mechanism:** Wazuh Active Response using `firewall-drop`.

**Trigger:** Custom detection rule `100101`.

**Execution location:** Local endpoint.

**Testing:** Verified the blocking behavior through continuous ping monitoring, SSH connectivity testing, Wazuh Discover events, and Linux firewall inspection.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Wazuh | SIEM/XDR and endpoint monitoring |
| Ubuntu Server | Wazuh server infrastructure and Linux endpoint |
| Windows 10 | Monitored Windows endpoint |
| Windows 11 | Host operating system |
| Oracle VirtualBox | Virtual machine management |
| Microsoft Sysmon | Detailed Windows endpoint telemetry |
| Sysmon for Linux | Detailed Linux endpoint telemetry |
| OpenSearch | Security data indexing and visualization |
| Tailscale | Private network connectivity and remote administration |
| OpenSSH | Remote Linux administration |
| PowerShell | Windows administration and testing |
| Bash | Linux administration and testing |
| iptables | Linux firewall and IP blocking |
| XML | Sysmon configuration and custom detection rule development |
| Wazuh Active Response | Automated security response |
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
│   ├── SOC_Home_Lab_Part_04_File_Integrity_Monitoring_and_Custom_Detection_Rules.pdf
│   ├── SOC_Home_Lab_Linux_Endpoint_and_Sysmon_Integration.pdf
│   └── SOC_Home_Lab_Wazuh_Active_Response_and_SSH_Brute_Force_Prevention.pdf
│
├── Screenshots/
│   ├── Architecture/
│   ├── Wazuh-Server/
│   ├── Agents/
│   ├── Sysmon/
│   ├── Dashboards/
│   └── Active-Response/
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
- Linux endpoint integration and monitoring.
- Sysmon telemetry collection on Windows and Linux.
- Centralized security event and log management.
- Cross-platform File Integrity Monitoring configuration and testing.
- Custom detection rule development and validation.
- Windows security event analysis.
- Security dashboards and data visualization.
- Detection engineering fundamentals.
- SSH authentication monitoring and brute-force detection.
- Event correlation using source IP addresses and time windows.
- Wazuh Active Response configuration and testing.
- Automated IP blocking using Linux firewall rules.
- Linux endpoint administration and monitoring.
- Cross-platform security monitoring.

## Future Development

The lab will continue to evolve with additional SOC capabilities, including:

- Controlled attack simulations.
- Advanced Windows and Linux security event investigations.
- Additional custom detection rules.
- Alert triage and incident investigation workflows.
- Wazuh API integration.
- Python-based security automation.
- Automated alert enrichment and investigation.
- Further Active Response scenarios across Windows and Linux endpoints.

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
