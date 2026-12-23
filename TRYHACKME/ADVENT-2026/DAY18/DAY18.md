# TRYHACKME ADVENT 2026
# Day 18 – Homemade

**Date:** 23/12/2026
**Room:** Homemade
**Topic:** Living off the Land

## Overview

- Understand what Living Off the Land (LOTL) is and why attackers abuse trusted Windows tools (LOLBins) instead of custom malware.
- Learn why LOTL attacks evade traditional antivirus and blend into normal admin activity.
- Analyze Sysmon logs to reconstruct a fileless attack chain from execution to download to persistence.

## Practical Walkthrough

- What is the name of the project that catalogs known Windows LOLBins and their documented abuse techniques?: LOLBAS
- Which process is the parent of powershell.exe in the Sysmon log?: explorer.exe
- After decoding the Base64 command, what URL does the script attempt to download from?: 

![alt text](image.png)

- Which PowerShell command did the attacker use to run the downloaded script directly in memory?: iex

- What certutil flag combination is being abused here to download a file instead of caching a certificate?: -urlcache -split -f
- Where is the file written to disk as a result of the command?: C:\windows\stage2.exe

![alt text](image-1.png)

- What native Windows utility is used to establish persistence in this stage?: schtasks.exe
- What user context does the scheduled task run as?: system


## Tools and Commands
- -urlcache -split -f or fully: certutil.exe -urlcache -split -f <URL> <output_file> is an attack used to not cache certificates and get malicious files from the internet

## Reflection
- Honestly confusing still but basically exploiting windows and such...?
