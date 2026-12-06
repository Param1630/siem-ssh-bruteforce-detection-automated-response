# SSH Brute-Force Attack Simulation

## Objective

Generate repeated SSH authentication failures in a controlled virtual lab to test SIEM detection and monitoring.

## Environment

Attacker: Kali Linux

Target: Ubuntu Linux

## Simulation

SSH authentication attempts were generated against the Ubuntu system using test credentials and usernames.

## Expected Security Events

- Failed password attempts
- Invalid user attempts
- SSH authentication failures
- Source IP information

## Investigation

The resulting authentication events were collected and searched in Splunk.

## Safety

All testing was conducted in an isolated, authorized lab environment.
