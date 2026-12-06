# SIEM Lab: SSH Brute-Force Detection & Automated Response

A hands-on Security Information and Event Management (SIEM) project using Splunk Enterprise to monitor Linux authentication logs, detect SSH brute-force activity, investigate security alerts and demonstrate IP containment using iptables.

## Project Overview

This project simulates a practical SOC monitoring scenario in which repeated SSH authentication failures are generated from a Kali Linux machine against an Ubuntu system.

Authentication events are collected and analyzed using Splunk. Detection searches, alert configuration and dashboards are used to identify suspicious login activity and support incident investigation.

## Objectives

- Collect and monitor Linux authentication logs.
- Simulate SSH brute-force login attempts in a controlled lab.
- Identify suspicious source IP addresses using Splunk SPL.
- Configure alerts for repeated failed SSH login attempts.
- Visualize authentication failures using Splunk dashboards.
- Demonstrate IP containment using Linux iptables.

## Lab Environment

| Component | Technology |
|---|---|
| SIEM Platform | Splunk Enterprise |
| Deployment | Docker |
| Monitored System | Ubuntu Linux |
| Attack Simulation | Kali Linux |
| Log Source | auth.log / attack-events.log |
| Log Collection | Bash |
| Detection | Splunk SPL |
| Firewall | iptables |

## Project Architecture

Kali Linux (Attack Simulation) → Ubuntu Authentication Logs → Log Collection → Splunk Enterprise → Detection and Alerting → Investigation and IP Containment

## Implementation

### 1. Splunk Deployment

Deployed Splunk Enterprise using Docker and accessed the Splunk Web interface.

### 2. Log Collection

Collected Linux authentication events and maintained attack-related records in a dedicated `attack-events.log` file.

### 3. SSH Brute-Force Simulation

Generated repeated SSH authentication failures from the Kali Linux environment to produce test security events.

### 4. Detection and Investigation

Used Splunk Search Processing Language (SPL) to analyze failed authentication events and identify suspicious source IP addresses.

### 5. Alert Configuration

Created an SSH brute-force detection alert and investigated triggered alert results.

### 6. Dashboard and Reporting

Designed a Splunk dashboard to display top SSH failed login source IPs and their corresponding failure counts. Exported the dashboard results into PDF format.

### 7. Incident Response

Demonstrated IP containment by applying an iptables DROP rule against the identified source IP.

## Observed Results

During the documented test, the dashboard displayed:

| Source IP | Failed Attempts |
|---|---:|
| 192.168.42.131 | 22 |
| 127.0.0.1 | 19 |

Total events displayed: 37.

These are observed test results from the lab environment.

## Screenshots and Evidence

See the [`screenshots/`](screenshots/) directory for:

- Splunk SIEM dashboard
- SSH brute-force alert configuration
- Triggered alerts
- iptables containment rule
- Dashboard PDF report
- Failed SSH authentication logs

## Skills Demonstrated

- SIEM deployment and administration
- Linux authentication log analysis
- SSH brute-force detection
- Splunk SPL
- Security alert configuration
- Security event investigation
- Dashboard development and reporting
- Linux firewall management
- Bash scripting
- Docker

## Tools and Technologies

Splunk Enterprise | Ubuntu | Kali Linux | Docker | Bash | iptables | SPL

## Disclaimer

This project was developed for educational purposes in a controlled lab environment. Attack simulations were performed for authorized testing only.
