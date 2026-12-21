# TRYHACKME ADVENT 2026
# Day 13 – Neighbourhood Watch 

**Date:** 21/12/2026
**Room:** Neighbourhood Watch
**Topic:** SOC Fundamentals

## Overview

- Explain what a Security Operations Centre (SOC) does
- Describe how a Security Information and Event Management (SIEM) system collects logs from across a network and turns them into alerts
- Recognise host and network log sources
- Describe the difference between an event, a log, an alert and an incident
- Identify the source and destination in a simple network record
- Weigh an alert against its supporting context
- Decide when suspicious activity should be escalated, and write a clear hand-off

## Practical Walkthrough

```
Time:         08:02
Source:       SCHOOL-LAPTOP-03
Destination:  school.wareville.local
Action:       Allowed
```

- Which device started the normal connection?: SCHOOL-LAPTOP-03
- Where was the connection going?: school.wareville.local

- What is the platform that collects logs from across the network and applies detection rules to them?: SIEM
- Logs that come from a device itself, such as a laptop or server, are which kind of log source?: host
- What does a SIEM apply to the collected logs to decide what needs a person's attention?: Detection Rules
- What do we call a stored record of one or more events?: Log

```
Time:         08:05
Source:       MCSKIDY-SOC
Destination:  HOUSE-GENERATOR
Alert:        Generator controller accessed

Daily generator status check: 08:05
```

- Before any detection rule matches it, what do we call the single generator controller access at 08:05?: Event
- In the main lesson, find the 08:05 generator alert. Which document does McSkidy check to see whether the access was planned? Enter the document name only.: Maintenance Schedule
- Does an alert alone confirm that an incident has happened? Enter yes or no.: No

- Which destination was not approved for GRID-TRAIN-01?: 10.10.24.19
- In the Wareville Watch timeline, find the 08:14 grid-controller row. Enter the two words shown in its Result cell, in lowercase.: Heartbeat Stopped
- In Wareville Watch, after you pin the two timeline entries, which action should McSkidy choose for the alert? Enter the action exactly as it appears on the decision screen.: Escalate

- In the main TryHackMe lesson, find the paragraph beginning ‘That gap is the difference’. In its final sentence, what word comes immediately after ‘strong’? Enter that one word.: Lead
- In Task 5, read the paragraph beginning “A good hand-off keeps two things apart”. Does the evidence support naming who caused the grid activity? Enter yes or no.: No
- Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen?: THM{EV1DENCE_B4_CL41MS}

## Tools and Commands

- SOC Analysis

## Reflection

- An introduction into investigative work from an SOC pov
