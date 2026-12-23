# TRYHACKME ADVENT 2026
# Day 17 – Unwrap the Evidence

**Date:** 23/12/2026
**Room:** Unwrap the Evidence
**Topic:** Digital Forensics

## Overview

- Understand how a computer really identifies a file, and why a file can appear "broken"
- Repair a corrupted file by hand and open it
- Read the hidden information a file remembers about itself
- Uncover and extract data secretly hidden inside a file

## Practical Walkthrough

- When you first run the file command on the evidence (before repairing it), what does the system report the file type as?: data

![alt text](image.png)

- What type of file is the evidence?: jpeg
- What is the full magic byte signature (in hex) you restored to revive the evidence file?:
JFIF magic bytes are FF D8 FF

![alt text](image-1.png)

This is what I have in my file
I just changed the first 6 bytes to match like so.

![alt text](image-2.png)
And now I have this image!

- What did the bandits name this operation?: Operation-Blackout

- What is the original date and time the grid_dump photo was taken? (Format: YYYY:MM:DD HH:MM:SS): 2026:12:15 03:47:22
- Paste the GPS coordinates into a mapping service. Which city do they point to?: London

![alt text](image-4.png)
![alt text](image-3.png)


- What password did you find hidden inside the file?: bl4ck0out

First, I binwalk to look for files hidden inside...

![alt text](image-5.png)

Then now wondering what is the password???
I run strings on the file and get this...

![alt text](image-6.png)

So now I can unzip!

![alt text](image-7.png)

- According to the binwalk output, what type of file is hidden inside the image?: zip
- According to the recovered note, what is the IP address of the GET Bandits' control server?: 10.10.13.37

![alt text](image-8.png)

- According to the note, what must be disabled to restore the power?: grid lockout

## Tools and Commands
- xxd
- hexedit
- tip - jpeg is record as JFIF
- exiftool
- binwalk

## Reflection

Fun room, good to get used to xxd and hexedit, used in CTF before but got more clarity with this room.
Need to also remember that binwalk is for looking for files inside files...
