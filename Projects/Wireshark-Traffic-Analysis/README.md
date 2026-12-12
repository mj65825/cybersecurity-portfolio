# Wireshark Traffic Analysis

| | |
|---|---|
| **Type** | SIEM lab |
| **Year** | 2026 |
| **Tool** | Wireshark |
| **Focus** | What traffic metadata reveals, even when the traffic is encrypted |

A SIEM lab where I analyzed real network traffic with Wireshark.

## What I did

I tracked different kinds of activity in captured traffic: a Teams call, web browsing, DNS requests, and secure HTTPS sessions. I identified specific events, including TLS handshakes for secure sessions, ARP traffic showing devices communicating on the network, and the DNS lookups behind a Teams call.

## Takeaways

- Everyday actions like browsing or video calls leave clear patterns in network traffic.
- Even with encryption, metadata such as IP addresses and timing still gives useful insight.
- Packet analysis is key to understanding how systems communicate and where risks can exist.

## Skills demonstrated

Packet analysis, reading TLS, DNS and ARP traffic, interpreting metadata, and investigating network activity the way a SIEM analyst would.

## Tools

Wireshark, SIEM lab environment

(Screenshots are left out of this repo because they show a home network's addresses.)

---

Part of my [cybersecurity portfolio](https://github.com/mj65825/cybersecurity-portfolio). More at [mj65825.github.io](https://mj65825.github.io).
