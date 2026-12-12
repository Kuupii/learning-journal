# TRYHACKME ADVENT 2026
# Day 8 – Behind Every Door 

**Date:** 12/12/2026
**Room:** Behind Every Door
**Topic:** Web Directory Brute Forcing

## Overview

- Explain what a "hidden" web page or folder actually is
- Understand what directory brute-forcing means
- Use a real brute-forcing tool to discover hidden pages on a website
- Find an exposed configuration file and use it to log into an admin panel

## Practical Walkthrough

Basically, websites have hidden directories that may be enumerated and guessed, with or without tools. There is dictionary based attacked vs a pure brute force attack, obviously a brute force attack requires more time and resources. Gobuster is a wellknown tool.



- What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly?: Directory Brute-Forcing

- What is the path of the hidden admin panel that Gobuster discovered?

```$ gobuster dir -u http://10.48.164.191 -w /usr/share/wordlists/dirb/common.txt```

- directory mode
- url -u http://10.48.164.191
- wordlist -w /usr/share/wordlists/dirb/common.txt

![alt text](image.png)

200: Found and can Open
301: Found but redirects
403: Found, locked, and can't open for now. 

Moving to /admin since that's the only lead.

![alt text](image-1.png)

Greeted with a username and password requirement. 

Now we look for 'exposed' files. 

```gobuster dir -u http://10.48.164.191 -w /usr/share/wordlists/dirb/common.txt -x env```

- -x env: finding every name file on the list with .env extension

![alt text](image-2.png)

![alt text](image-3.png)

APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=Gazette2026!

Using these credentials to login...

![alt text](image-4.png)

Flag: THM{WEBSITE_HACKED001}

What is the path of the hidden admin panel that Gobuster discovered?: /admin
What is the admin password disclosed in the config.env file?: Gazette2026!
What is the flag value after logging in to the admin panel's dashboard?: THM{WEBSITE_HACKED001} 

## Tools and Commands

- Gobuster
    - modes: dir
    - -u url: website to check
    - -w wordlist: names to try
    - -x env: looks for .env extensions, any file names


## Reflection

Revision on how to use Gobuster, and main takeaway for me is to remember -x (extension) especially env is a tool that can be used 