# TRYHACKME ADVENT 2026
# Day 14 – Who Turned Out The Lights?

**Date:** 23/12/2026
**Room:** Who Turned Out The Lights?
**Topic:** Network Traffic Analysis

## Overview

- Explain what a packet is and what a packet capture actually contains
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to only the traffic that matters
- Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them for us
- Spot an attacker's signature repeated across many packets

## Practical Walkthrough

- What do we call a single "envelope" of data sent across a network?: packet
- What piece of information acts like the "from" and "to" address on that envelope?: ip address
- What is the name for a saved recording of network traffic? (Four-letter term): pcap

- Which display filter shows only web (website) traffic?: HTTP
- In the packet list, which column tells us which computer a packet was sent to?: destination
- Using Follow HTTP Stream on the training file, what single word appears in the page title?: welcome
- The staff login page rejects one request and accepts the next. What credentials does the accepted request use to log in?: townhall:gingerbread

![alt text](image.png)

![alt text](image-1.png)

- What User-Agent is the attacker using on their requests?:GET-BANDITS/1.0

![alt text](image-2.png)

- What page did the attacker request to cut the power?: /admin/blackout

![alt text](image-3.png)

- What credentials did the attacker use to log into the Wareville Power Grid admin page?: gridops:black0ut

See above: base64 conversion from ```Z3JpZG9wczpibGFjazB1dA==```

![alt text](image-4.png)

- Following the streams, what flag did you find?: THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}

![alt text](image-5.png)


## Tools and Commands

- http.request.uri == "/login" : filter for logins with http requests

## Reflection

- Wireshark usage and http following streams...need to revise more :D
