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
- Who is the Employee of the Month?:
Vihari - found in the mail.
![alt text](image2.png)
- Who is the new intern?: 
Buzz, Notice Board
![alt text](image3.png)
- What is the flag you receive after disabling the imposter's account?: 
There are many accounts in Local Users and Groups...
> Administrator is a default account
> Buzz is the intern
> McSkidy Admin is myself
> svc_backup is the a backup service
> vihari is Employee of the month
That leaves Betti and Holly. Betti is suspicious as she is named betti_user and has no description. So I choose to disable Betti's account. 
![alt text](image4.png)

THM{b3tt1_d4ngs_l0ck3d_0ut}

## Tools and Commands

- User Accounts and Groups

## Reflection

Revision on local user accounts and groups, learnt to identify suspicious accounts