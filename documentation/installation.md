# Installation and Setup

## Environment

- Ubuntu Linux VM
- Kali Linux VM
- Docker
- Splunk Enterprise

## Splunk Deployment

Splunk Enterprise was deployed using a Docker container.

The container exposed the following ports:

- 8000: Splunk Web
- 8088: HTTP Event Collector
- 9997: Splunk Forwarder receiving port

## Access

Splunk Web was accessed through:

http://localhost:8000

## Log Collection

A dedicated directory was created:

/opt/cybersecurity-logs

A log file named attack-events.log was used to collect relevant authentication events.

## Note

The exact final Docker configuration and complete setup commands should be added after verification against the original working environment.
