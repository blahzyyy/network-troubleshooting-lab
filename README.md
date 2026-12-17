# Network Troubleshooting Home Lab

## Overview
Completed a hands-on Windows 11 networking lab to practice the diagnostic workflow of a Tier 1 IT support technician. The lab covered TCP/IP configuration, local and external connectivity, DNS resolution, route analysis, active connections, DHCP renewal, and a simulated DNS incident.

**Completed:** December 2026  
**Environment:** Windows 11, Administrator Command Prompt, home Wi-Fi network, VirtualBox host-only adapter

## Diagnostic workflow and results

| Task | Command | Findings |
| --- | --- | --- |
| IP configuration | `ipconfig /all` | Inspected adapter configuration, DHCP status, IP addressing and network settings; distinguished physical and virtual adapters. |
| Local connectivity | `ping <default-gateway>` | Practiced isolating local network connectivity from internet access. |
| Internet connectivity | `ping 8.8.8.8` | 4 packets sent, 4 received; 0% packet loss; average round-trip time 30 ms (17–40 ms). |
| DNS resolution | `nslookup google.com` | Received IPv4 and IPv6 answers, confirming successful name resolution at the time of testing. |
| Route analysis | `tracert google.com` | Observed the initial network hops and their response times; screenshot captured the trace in progress. |
| Active connections | `netstat -ano` | Identified listening ports, established connections and process IDs. |
| DHCP renewal | `ipconfig /renew` | Ran the renewal command; active Wi-Fi retained its IPv4 configuration. Disconnected adapters reported media disconnected. |
| DNS cache maintenance | `ipconfig /flushdns` | Windows reported that the DNS Resolver Cache was successfully flushed. |

## Simulated support incident

**Reported issue:** A user reports that websites are not loading and suspects a DNS problem.

**Troubleshooting approach:**
1. Inspect adapter settings and confirm an active network connection.
2. Test the default gateway to narrow down local network issues.
3. Ping an external IP address to test connectivity independently of DNS.
4. Query DNS using nslookup and inspect the results.
5. Flush the DNS cache as a routine troubleshooting action when appropriate.
6. Verify name resolution and website access before closing a real support ticket.

**Observed outcome:** External connectivity and DNS resolution were working in the captured tests; the cache flush succeeded. This was a simulated incident, not a demonstrated real outage or proof that the cache caused a problem.

## Skills demonstrated
- TCP/IP, IPv4/IPv6, DNS and DHCP fundamentals
- Windows command-line network diagnostics
- Packet loss and latency interpretation
- Route and connection analysis
- Tier 1 incident triage, verification and technical documentation

## Evidence and privacy
Actual command results are summarized above. Raw screenshots contain device identifiers, network addresses and connection details, so those are not published here. The available evidence does not separately establish the final post-flush DNS result or a completed traceroute.

## Outcome
This lab demonstrates a structured approach to isolating local network issues, internet connectivity issues and DNS problems. It complements my Active Directory, IT Service Desk and Windows Desktop Support labs.
