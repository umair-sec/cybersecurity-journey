# Detecting Web Attacks

## Overview / Objective
Learn how the same web attack can be investigated from multiple perspectives: web server logs, packet captures and defensive controls such as a Web Application Firewall (WAF).

## Platform & date
| Platform | Room | Completed |
|---|---|---|
| TryHackMe | [Detecting Web Attacks](https://tryhackme.com/room/detectingwebattacks) | 24 November 2026 |

## What I did / key steps
During the TryBankMe investigation I worked through an attack chain that included:
- FFUF-based directory/content fuzzing
- Discovery of a valid login page
- Hydra-based brute-force activity
- SQLmap-driven SQL injection activity
- URL-decoding an SQLi payload with CyberChef
- Correlating log evidence with packet-level evidence in Wireshark

The access logs helped identify patterns such as requested paths, methods, status codes, response sizes and User-Agents. The PCAP went deeper: using Wireshark and Follow HTTP Stream I could reconstruct the full HTTP conversation and inspect the request and server response together, which made brute-force requests and SQL injection activity easier to follow into the returned data.

The room concluded with Web Application Firewalls (WAFs):
- Blocking known malicious patterns and User-Agents
- IP reputation and threat-intelligence based controls
- Custom firewall rules
- Rate limiting
- CAPTCHA / challenge-response mechanisms

## Key concepts
Web attack detection, access logs, PCAP analysis, Wireshark, CyberChef, WAF

## Lessons learned
- **Packet Details** = dissect one packet; **Follow HTTP Stream** = reconstruct the full HTTP conversation.
- Troubleshooting note: the AttackBox GUI showed `access.log` and `traffic.pcap` under `/home/ubuntu/Desktop`, but one root terminal showed the same directory as empty. Opening a terminal from the Ubuntu desktop session exposed the expected files. I couldn't prove the exact cause, so the lesson was not to guess: verify the session/environment context before assuming the same path always represents the same runtime view.

**Key takeaway:** web attack detection becomes much stronger when you correlate Logs => Network Traffic => Request/Response Evidence => Defensive Controls.

Hashtags: #CyberSecurity #SOCAnalyst #TryHackMe #Wireshark #WebSecurity #BlueTeam #SIEM #ThreatDetection #IncidentResponse #CyberSecurityLearning

---
🔗 [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7530962125528383488/)
