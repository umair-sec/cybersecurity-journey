# Blue (TryHackMe)

## Objective
Investigate the compromised Windows host in the TryHackMe **Blue** room and determine which process was used to gain a Meterpreter shell, correlating the evidence across Splunk, Sysmon and the Windows Security logs.

## Platform & date
- **Platform:** TryHackMe
- **Date:** December 2026 (LinkedIn post published about one week before 13 December 2026; the post does not state an exact completion date)

## What I did
This lab was very different from the SOC Level 1 path rooms I had done before — the room felt like a full mini-investigation.

1. Started with the **"Blue"** room on TryHackMe to investigate the compromised host and work out which process was used to get the Meterpreter shell.
2. Used **Splunk** with the `win7-64` host logs to correlate the incident.
3. Used **Sysmon Event ID 1 (process creation)** to identify the key processes involved.
4. Used **Windows Security Event IDs 4688 and 7045** to confirm how the shell was obtained.

## Key findings
- **Sysmon Event ID 1** helped identify key processes such as `splunkd.exe`, `splunk-powershell.exe`, and the **Meterpreter** process running from `C:\Users\Jon\Documents\`.
- **Windows Security logs (Event IDs 4688 and 7045)** helped confirm how the shell was obtained.
- The key skill in this room was correlating **Splunk + Sysmon + Windows Security logs** — different log sources each told part of the story, and together they showed exactly how the compromise happened.

## MITRE ATT&CK
Not stated in the original post.

## Lessons learned
- In a real investigation, one log source is rarely enough: process creation telemetry (Sysmon) and Windows Security events complement each other when reconstructing an intrusion.
- As someone training for a Junior SOC Analyst role, practising this kind of end-to-end correlation is exactly the skill I want to build.

---

*Original post: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7534405591344078848/)*
