# CyberDefenders Web Investigation: SQL Injection (completed – 9/9)

## Overview / Objective
Completed the CyberDefenders Web Investigation lab, solving all 9 questions (9/9).

Working through a CyberDefenders Web Investigation challenge: analyzing HTTP requests, SQL injection payloads and attack timelines in Wireshark.

## Platform & date
| Platform | Challenge | Date |
|---|---|---|
| CyberDefenders | Web Investigation | 25 November 2026 (started, in progress); completed 9/9 (reported in LinkedIn post, December 2026) |

## What I did / key steps
- Analyzing HTTP requests in Wireshark
- Identifying SQL injection payloads
- Building the attack timeline
- Investigating a web attack scenario involving SQL injection
- Tracing the attacker's actions through HTTP requests and server responses
- Identifying how the attacker interacted with the vulnerable web application

![SOC analyst home lab: laptop, Wireshark, snacks and a suspicious SQL injection attack](images/2026-11-25-sqli-home-lab.jpg)

## Lessons learned
The setup might look chaotic, but the investigation is serious. Learning cybersecurity one packet at a time.

This lab reinforced how important log analysis, packet inspection, and understanding web application attacks are for SOC and DFIR work. Even small details in HTTP traffic can reveal the full story of an intrusion.

> "SOC Analyst Home Lab Reality vs Expectations 😅 Who says cybersecurity investigations need a fancy SOC setup? Just a laptop, Wireshark, some snacks, and a suspicious SQL injection attack to investigate."

Hashtags: #CyberSecurity #SOCAnalyst #Wireshark #CyberDefenders #BlueTeam #DFIR #LearningInPublic


## Completion post (22 December 2026)

From analyzing packets to uncovering a malicious PHP script.

I've been challenging myself to become more independent in cybersecurity investigations, relying on my own reasoning, hypotheses, and evidence.

Today, I completed the CyberDefenders Web Investigation Challenge — 9/9.

Working with a PCAP file in Wireshark, I investigated an attack against a web application and reconstructed key stages of the incident.

What I uncovered:

- SQL injection and database enumeration
- Exposure of sensitive database information
- Hidden directory discovery
- Suspicious authentication attempts
- A malicious PHP script uploaded by the attacker

The most interesting part? While investigating network connections, I noticed a suspicious HTTP GET request. By examining its path, HTTP headers, and Referer, I was able to identify the malicious script and complete the investigation.

My biggest takeaway: A successful HTTP response doesn't necessarily mean a successful action. Understanding the context behind each request and response is what makes the difference.

This challenge strengthened my analytical thinking, attention to detail, and confidence in conducting independent investigations with limited guidance.

Another step forward on my journey toward becoming a SOC Analyst.

**Tools:** Wireshark & CyberChef

Achievement: https://cyberdefenders.org/blueteam-ctf-challenges/achievements/umairafzalpakis/web-investigation/ (shared in the post as https://lnkd.in/e7SqN6wQ)

Hashtags: #CyberSecurity #SOCAnalyst #CyberDefenders #BlueTeam #NetworkForensics #Wireshark

---
🔗 [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7531439803725160448/)

🔗 [Completion LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7540928991768236032/)
