# Detection and Incident Response

## Detection

A Splunk alert named SSH Brute Force Detection was configured to identify repeated failed SSH authentication attempts.

## Investigation

Splunk Search and Reporting was used to inspect authentication events and identify source IP addresses associated with failed logins.

## Dashboard

A dashboard was created to display the Top SSH Failed IPs and their corresponding failure counts.

## Incident Containment

An iptables DROP rule was applied to block the identified source IP address.

Example:

sudo iptables -I INPUT 1 -s 192.168.42.131 -j DROP

The applied firewall rule was verified using:

sudo iptables -L INPUT -n --line-numbers

## Response Limitation

The documented implementation demonstrates firewall-based IP containment. Automatic execution of the firewall rule from Splunk is not claimed without verified integration evidence.
