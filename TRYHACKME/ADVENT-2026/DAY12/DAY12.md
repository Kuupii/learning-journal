# TRYHACKME ADVENT 2026
# Day 12 – Last Cookie Standing 

**Date:** 21/12/2026
**Room:** Last Cookie Standing
**Topic:** Web - Race Conditions

## Overview

- Explain how race conditions occur when concurrent requests access and modify the same backend state.
- Identify the sensitive web request responsible for issuing an investigation token.
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.

## Practical Walkthrough

Race conditions where multiple requests interact with the same resource before the system finsihes updating its state...

- What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time?: Race Condition
- What makes a race condition possible when several requests reach the same resource before the backend updates its state?: Timing
- How many investigation tokens should one report generate?: One
- What HTTP method is used to issue the token?: POST
- Is the AI classifier the root cause of this vulnerability (yea/nay)?: Nay
- What flag is revealed after you generate multiple investigation tokens for the same report?: THM{one_token_too_many}

![alt text](image-1.png)

![alt text](image.png)

![alt text](image-2.png)

## Tools and Commands

- Python Scripting

## Reflection

- Not quite sure about the python script itself but I do know that it exploited the race condition vulnerability creating more than one token request
