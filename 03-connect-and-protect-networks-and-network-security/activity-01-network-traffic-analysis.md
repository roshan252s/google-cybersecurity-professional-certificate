# Activity: Network Traffic Analysis

## Overview

This activity involved investigating a network connectivity issue in which users were unable to access `yummyrecipesforme.com`.

I analyzed network traffic from the course scenario using `tcpdump` output to examine DNS and ICMP communication, identify the network error, and understand why the website could not be reached.

## Activity Document

- [View Network Traffic Analysis Report (PDF)](activity-01-network-traffic-analysis.pdf)

## Investigation Details

The investigation focused on DNS requests sent from client devices to a DNS server.

**Incident Information:**

- **Affected Website:** `yummyrecipesforme.com`
- **Timestamp:** `13:24:32:192571`
- **Incident Discovery:** Customer support tickets reported that users were unable to access the website and were receiving destination port unreachable errors.
- **Tool Used:** `tcpdump`

## Key Findings and Analysis

The network traffic analysis revealed the following:

### DNS Communication

- Client devices sent DNS requests using **UDP** to destination port **53**, the standard port used for DNS queries.
- DNS communication was unsuccessful, preventing the resolution of `yummyrecipesforme.com` to its corresponding IP address.

### ICMP Error Message

- The captured traffic contained an ICMP error message: `UDP port 53 unreachable`.
- This indicated that the DNS request could not be delivered to a service accepting traffic on the expected destination port.

### Root Cause Assessment

The packet evidence confirmed that DNS communication over UDP port 53 was unsuccessful.

However, the available evidence did not establish whether the DNS service was unavailable or whether a firewall or another network control was blocking the traffic. Further investigation would be necessary to determine the definitive root cause.

## Security Significance

DNS is an essential network service that translates domain names into IP addresses, allowing users to access websites and other network resources.

When DNS communication fails, users may be unable to access legitimate services even if the applications themselves are functioning correctly.

This activity demonstrated how network traffic analysis can help identify communication failures, narrow down potential causes, and support troubleshooting of network availability issues.

## Skills Demonstrated

- Network traffic analysis using `tcpdump` output
- Understanding DNS communication
- Identifying UDP traffic and destination port 53
- Interpreting ICMP Destination Unreachable messages
- Investigating network connectivity issues
- Analyzing packet-level evidence
- Distinguishing observed findings from potential root causes

## Reflection

This activity helped me understand how DNS and ICMP work together during network communication and how their traffic can be analyzed when connectivity problems occur.

I also learned how to interpret network traffic evidence to identify communication failures without making unsupported assumptions about their underlying causes. It reinforced the importance of careful analysis when investigating network-related incidents.