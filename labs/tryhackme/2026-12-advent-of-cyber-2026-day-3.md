# Advent of Cyber 2026 — Day 3: Splunk Basics (TryHackMe)

## Objective
Complete Day 3 of TryHackMe **Advent of Cyber 2026**: use **Splunk** to investigate a phishing scenario and identify the sender and the malicious attachment.

## Platform & date
- **Platform:** TryHackMe (Advent of Cyber 2026)
- **Date:** December 2026 (LinkedIn post published 17 hours before it was checked on 13 December 2026; the post does not state an exact completion date)

## What I did
Day 3 was about Splunk basics, and the scenario was a phishing investigation. I used Splunk to:

1. Identify the email sender, IP, and malicious attachment
2. Find the MD5 hash of the attachment
3. Determine the username that opened the attachment
4. Discover the password that was entered
5. Identify the attacker's email

I used search commands like `stats count by`, `head`, and `sort` to analyse the data.

## Key findings
- **Splunk basics:** as someone training to become a Junior SOC Analyst, Splunk is one of the most important tools in a SOC. Today I practised searching logs, filtering data, and finding patterns — exactly the skills I need.
- The investigation identified the sender, IP and malicious attachment, the attachment's MD5 hash, the username that opened it, the password that was entered, and the attacker's email (the specific values are not listed in the original post).

## MITRE ATT&CK
Not stated in the original post.

## Lessons learned
- This room connected directly to what I want to do professionally: investigate, analyse, and protect.
- Small daily steps in Advent of Cyber are building real SOC skills, one day at a time.

---

*Original post: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7537673715644354560/)*
