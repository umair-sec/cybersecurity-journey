# TryHackMe – Advent of Cyber 2026 – Day 5: Open House

**Platform:** TryHackMe  
**Date:** December 2026  
**Room:** Advent of Cyber 2026 – Day 5  
**Topic:** IDOR Vulnerabilities

## Overview

Completed Day 5 of Advent of Cyber 2026, titled "Open House".

This room focused on Insecure Direct Object Reference (IDOR) vulnerabilities — a common web application flaw where users can access resources belonging to other users by modifying identifiers in requests.

## What I Learned

- How IDOR vulnerabilities arise when access control checks are missing on the server side
- How modifying identifiers in requests can expose other users' resources
- Why proper authorisation checks are essential for every request

## Key Takeaway

A single missing authorisation check can expose sensitive data, which is why IDOR remains one of the most commonly found vulnerabilities in web applications.

## Reflection

This was a practical reminder that web security is not only about complex exploits — sometimes a simple change to a request is enough to access data that should never have been exposed.

Day 5 completed. On to Day 6.

## Source

Based on my LinkedIn post: https://www.linkedin.com/feed/update/urn:li:activity:7541969347041296384/
