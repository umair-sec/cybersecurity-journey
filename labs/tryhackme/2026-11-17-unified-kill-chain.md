# Unified Kill Chain

## Overview / Objective
Understand the attacker's journey across the 18 phases of the Unified Kill Chain (UKC) and how individual events connect to the wider attack lifecycle.

## Platform & date
| Platform | Room | Completed |
|---|---|---|
| TryHackMe | [Unified Kill Chain](https://tryhackme.com/room/unifiedkillchain) | 17 November 2026 |

## What I did / key steps
The UKC breaks down 18 attack phases into three major goals:
- **In:** establishing an initial foothold in the target environment.
- **Through:** expanding access through discovery, privilege escalation, credential access and lateral movement.
- **Out:** achieving objectives through data collection, exfiltration or operational impact.

What I focused on learning:
- Weaponization vs. Command & Control
- Pivoting vs. Lateral Movement
- Credential Access vs. Privilege Escalation
- Collection vs. Exfiltration
- How attacker activities affect the CIA Triad

## Key concepts
Unified Kill Chain, In / Through / Out, attack lifecycle, CIA Triad

## Lessons learned
Detecting an attack is not just identifying suspicious activity; it is understanding how individual events connect to the broader attack lifecycle.

> Suspicious activity is not automatically proof of a successful compromise.

For example, failed administrator login attempts may indicate an attempt to gain elevated privileges, but they do not confirm that privilege escalation succeeded. SOC conclusions should be supported by evidence, not assumptions.

My goal is to move beyond memorizing terminology and develop the ability to interpret logs, correlate alerts and understand attacker behavior.

**Key takeaway:** Effective threat detection requires understanding not only what happened, but where it fits in the attack lifecycle and what the attacker might attempt next.

Hashtags: #Cybersecurity #SOCAnalyst #BlueTeam #TryHackMe #UnifiedKillChain #ThreatDetection #LearningInPublic

---
🔗 [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7528568880076599296/)
