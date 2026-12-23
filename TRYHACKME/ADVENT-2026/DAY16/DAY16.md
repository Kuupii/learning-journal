# TRYHACKME ADVENT 2026
# Day 16 – Footprints in the Snow

**Date:** 23/12/2026
**Room:** Footprints in the Snow
**Topic:** Log Analysis

## Overview

- Understand what SSH is and how remote authentication works
- Learn how attackers perform password brute-force attacks against SSH services
- Recognise brute-force activity inside authentication logs
- Understand how to defend SSH servers against password attacks

## Practical Walkthrough

- What UID number do you see after running the id command on the compromised host?: 1002

![alt text](image.png)


- Which tool do attackers regularly use for brute-force attacks?: hydra

- Was the server actually under a brute-force attack? (Answer Format: Yea/Nay): Yea
- Which IP address was used for the brute-force attack?: 192.168.130.54
- Which users were targeted by the brute-force attack? List them in alphabetical order.: it-admin, it-backup, it-support
- Which of the user accounts actually exists on the system?: it-support
- When was the active user's password first cracked during the brute-force attack? (Answer Format: YYYY-MM-DD HH:MM:SS): 2026-07-28 10:27:29


![alt text](image-1.png)

```/var/log/auth.log.1```



## Tools and Commands

- /var/log/auth.log.1

## Reflection

- looking through a log file...
