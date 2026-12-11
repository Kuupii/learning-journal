# TRYHACKME ADVENT 2026
# Day 6 – hLLM Alone 

**Date:** 11/12/2026
**Room:** hLLM Alone
**Topic:** AI - LLM Fundamentals

## Overview

- Explain how a large language model generates text
- Define the concept of next-token prediction
- Use an LLM for security research and email analysis

## Practical Walkthrough

- What does an LLM predict at each step to generate its output?: token
- What do we call it when an LLM produces something that sounds correct but is actually wrong?: hallucination
- Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it?: one token at a time

- Follow the steps in the LLM for Email Analysis section.
What suspicious URL did AIDE highlight in the email?: https://tbfc-holiday-2026.thm/confirm
- The AIDE confirmed the sender email is suspicious.
What attack has been used to make the sender look trusted?: typosquatting
- Follow the steps in the LLM for Security Research section and dig deeper.
What flag did you get after learning how to secure the lighthouse sensor?
Answer Format: THM{___________________}: THM{lighthouse_secured!}

## Tools and Commands

- LLM

## Reflection

- Prompt Engineering Guidance