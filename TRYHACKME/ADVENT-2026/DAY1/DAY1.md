# TRYHACKME ADVENT 2026
# Day 1 – [Room Name]

**Date:** 06/12/2026  
**Room:** Who's Home?
**Topic:** User Accounts - Windows

## Overview

By the end of this room, you will be able to:

- Understand what an operating system does and why it keeps track of user accounts.
- Tell the difference between standard user and administrator accounts, and explain how groups and built-in accounts fit in.
- Use Local Users and Groups and Event Viewer to review accounts, account creations and logins.
- Spot a suspicious account and disable it.

## What I Learned


## Practical Walkthrough

### Step 1 – Theory

- User accounts define who you are and what access you have, with it's own files
- Accounts don't disappear when people leave, at least not completely
- STANDARD vs ADMIN users
- GUEST vs ADMINISTRATOR accounts
- Local Users and Groups shows every account on the machine
- Event Viewer
- Which group gives an account full control of a Windows machine?: Administrators
- Which tool shows a record of events on a Windows machine?: Event Viewer
- What Event ID shows a successful login?: 4624

### Step 2 – Finding the Account that "Shouldn't be There"

- Opened up a site running ElfOS (for the scenario) which shows me a desktop interface I interact with: ![alt text](image.png)
- 

## Tools and Commands

- User Accounts and Groups

## Reflection

What did I find interesting or difficult?
How could I apply this knowledge in the real world?