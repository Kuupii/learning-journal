# TRYHACKME ADVENT 2026
# Day 10 – Let myself in

**Date:** 17/12/2026
**Room:** Let Myself In
**Topic:** Web - SQL Injection

## Overview

- Understand what an authentication bypass is and why login pages are prime targets
- Understand what SQL injection is and why it's dangerous
- Bypass a login using a basic SQL injection payload
- Understand how parameterised queries prevent SQL injection

## Practical Walkthrough

What type of vulnerability allows an attacker to manipulate SQL queries through user input?: SQL Injection
What is the flag displayed on the admin dashboard after successfully bypassing the login?: THM{SN34K3D_P45T_TH3_FR0NT_D00R}

```SELECT * FROM users WHERE username = '' OR 1=1``` Running this query in username. 

![alt text](image.png)
![alt text](image-1.png)


What type of SQL query defence treats user input as data rather than executable code?: Paramterised Queries
In SQL, what is the name for the -- sequence that tells the database to ignore the rest of a line?: Comment

## Tools and Commands

SQL

## Reflection

Basics of SQL Injection, to go in depth further sometime on