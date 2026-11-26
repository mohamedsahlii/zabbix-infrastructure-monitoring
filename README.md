# Zabbix Infrastructure Monitoring – Debian 12

## Project Overview

This project implements a centralized infrastructure monitoring solution using **Zabbix 7.0 LTS** on Debian 12.

The objective is to monitor Linux servers, collect system metrics, detect service failures, and identify infrastructure availability issues.

## Architecture

| Component | Hostname | IP Address | Role |
|---|---|---|---|
| Zabbix Server | srv | 192.168.100.3 | Central monitoring server |
| Linux Client 1 | vm1 | 192.168.100.4 | Monitored Debian host |
| Linux Client 2 | vm2 | 192.168.100.5 | Monitored Debian host |

## Technologies

- Debian 12
- Zabbix 7.0 LTS
- Zabbix Agent 2
- VirtualBox
- Linux Administration
- SSH
- UFW Firewall

## Implementation

- Installed and configured Zabbix Server.
- Connected two Debian Linux hosts using Zabbix Agent 2.
- Configured agent communication and host registration.
- Monitored system availability and performance.
- Verified monitoring data through the Zabbix dashboard.

## Failure Simulation & Testing

**Test 1 – Apache2 Service Failure**

Stopped Apache2 on VM1 to simulate a web service failure and observed the monitoring status.

**Test 2 – Zabbix Agent Failure**

Stopped Zabbix Agent 2 on VM2 to simulate monitoring communication loss.

**Test 3 – Firewall Configuration**

Configured UFW rules to control SSH, HTTP, and monitoring-related access.

## Skills Demonstrated

- Linux System Administration
- Infrastructure Monitoring
- Zabbix Configuration
- Network Troubleshooting
- Service Monitoring
- Firewall Administration

## Project Screenshots

### Zabbix Dashboard
![Dashboard](screenshots/01-dashboard.png)

### Monitored Hosts
![Hosts List](screenshots/02-hosts-list.png)


### Problems and Alerts
![Problems](screenshots/04-problems.png)

### CPU Monitoring Graphs
![CPU Graphs](screenshots/05-cpu-graphs.png)



## Author

**Mohamed Sahli**

Applied Bachelor's Student – Computer Networks and Information Systems (RSI)

ISET Bizerte, Tunisia

[LinkedIn](https://www.linkedin.com/in/sahlii-mohamed-3aa578451/) | [GitHub](https://github.com/mohamedsahlii)

---

*Academic and practical laboratory project.*
