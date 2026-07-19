# Network Traffic Analysis: Investigating DNS Service Disruption

## 🎯 Project Objective
The objective of this project is to analyze raw network traffic captured via `tcpdump` to diagnose an active network connectivity issue. By examining protocol interactions (UDP and ICMP) and analyzing specific packet flags, this lab simulates a real-world incident response workflow to identify potential root causes—such as a Denial of Service (DoS) attack or network misconfiguration.

---

## 🔍 The Incident Scenario & Captured Logs
Internal users reported experiencing intermittent connectivity issues and were unable to access the external web domain `yummyrecipesforme.com`. 

A packet capture was initiated on an affected local workstation (`192.51.100.15`). The resulting `tcpdump` log revealed a repetitive pattern of connection failures:

```text
13:24:32.192571 IP 192.51.100.15.52444 > 203.0.113.2.domain: 35084+ A? yummyrecipesforme.com. (24)
13:24:36.098564 IP 203.0.113.2 > 192.51.100.15: ICMP 203.0.113.2 udp port 53 unreachable length 254
```
 Technical Analysis & Diagnostics
1. The Outbound Request (UDP / Port 53)
Traffic Flow: The local client asset (192.51.100.15) initiated an outbound connection targeting the external DNS server (203.0.113.2).
Protocol & Port: The request utilized the User Datagram Protocol (UDP). The destination is explicitly mapped to the domain shorthand, which indicates standard Port 53, the designated gateway for Domain Name System traffic.
Packet Flags (+ A?):
The A? flag denotes a standard DNS query looking for the IPv4 address mapping for the domain name.
The + symbol represents a "Recursion Desired" flag. This means the client machine requested the target DNS server to completely resolve the query through the internet hierarchy on its behalf.
2. The Inbound Error (ICMP)
The Response: Exactly 3.9 seconds later, the client machine received an incoming packet from the target DNS server's IP address.
Protocol & Diagnostic: The return packet shifted to the Internet Control Message Protocol (ICMP), which networks use to communicate operational errors.
The Error Message: The payload delivered a udp port 53 unreachable notification. This explicitly indicates that while the remote server is physically online, the specific software process managing DNS queries on Port 53 is down.
 Root Cause Assessment & Remediation Playbook
Suspected Root Causes
Denial of Service (DoS) Attack: The external DNS infrastructure may be experiencing severe resource exhaustion from a malicious volumetric flood attack, causing the Port 53 daemon to crash or drop new requests.
Firewall Misconfiguration: An intermediate network security control or an access control list (ACL) rule was modified, accidentally blocking or filtering outbound UDP traffic targeting Port 53.
Recommended Next Steps
Isolate the Scope: Query internal SIEM dashboards to determine if this error is isolated to a single client workstation or if it is affecting the entire network segment.
Implement Temporary Failover: Update local DHCP or network configuration templates to provision a secondary public DNS resolver (such as Google's 8.8.8.8 or Cloudflare's 1.1.1.1) to instantly restore name resolution functionality for internal users while the primary server is investigated.
Audit Firewall Rules: Review recent change logs on edge firewalls to ensure no outbound rules are improperly restricting standard Domain Name Resolution traffic.
