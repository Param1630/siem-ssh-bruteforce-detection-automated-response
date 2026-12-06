# Project Architecture

## Overview

The lab demonstrates an SSH brute-force detection and response workflow using Splunk Enterprise.

## Components

- Kali Linux: Used to generate SSH authentication test attempts.
- Ubuntu Linux: Provides authentication logs for monitoring.
- Bash: Used for collecting relevant authentication events.
- Splunk Enterprise: Ingests, searches, analyzes and visualizes security events.
- iptables: Used to demonstrate source IP containment.

## Data Flow

1. SSH authentication attempts generate authentication events.
2. Relevant events are collected into the dedicated attack log.
3. Splunk ingests the log data.
4. SPL searches identify failed authentication activity.
5. Alerts notify the analyst of suspicious activity.
6. The analyst investigates and applies an iptables blocking rule.

## Network Environment

Attacker VM: 192.168.42.131

Ubuntu VM: 192.168.42.134

These addresses represent the lab environment used during testing.
