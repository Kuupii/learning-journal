# TRYHACKME ADVENT 2026
# Day 9 – Next Door Neighbour 

**Date:** 17/12/2026
**Room:** Next Door Neighbour
**Topic:** Web - IDOR

## Overview

- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything

## Practical Walkthrough

IDOR is Insecure Direct Object Reference. Basically, webpages can end in 1,2,3,4,5, and this can be edited and exploited. 

- What is the name of the parameter in the address bar that decides which account is displayed?: user_id
- What flag is stored in the head of security's account notes?: THM{n3v3r_ch3ck3d_th3_t1ck3t}

![alt text](image.png)
![alt text](image-1.png)

Also, relevant example: 

"Instead of user_id=54, the site sends user_id=NTQ=, which certainly looks like it means something."
NTQ= is base64....pretty straightforward that hiding is in this manner is ineffective. 


## Tools and Commands

IDOR

## Reflection

Whenever there's numbers, that can be a possible exploit
