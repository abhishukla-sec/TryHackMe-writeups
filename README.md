 
# Room Name — OFFENSIVE SECURITY INTRO

- **Platform:** TryHackMe
- **Category / Path:** (e.g., Linux Fundamentals / Web Exploitation / Networking)
- **Difficulty:** Easy
- **Date Completed:** 13/12/2026
- **Room Link:** https://tryhackme.com/room/offensivesecurityintro

---

## 1. Overview & Objective
In this room I had to identify the leaked pages of a fakebank website which were leaked due to an unknown mistake and I had to transfer some money in my fake account by finding leaked admin pages to have permission to transfer money 

## 2. Reconnaissance & Enumeration
 Initial enumeration was done using a command line tool 'durb' which revealed the hidden pages and provided direct link to visit those pages 

command used
```bash
dirb http://fakebank.thm
```

**Key Findings:**
Finding 1: http://fakebank.thm/images
Finding 2: http://fakebank.thm/bank-transfer

---
## 3. Summary / Notes
This exercise demonstrates that how minor operational mistakes can leak sensitive information (like admin page , account information )  which highlights the importance of proper access controls and secure configurations 
It also helped me to learn that how attackers attack on any website and how they extract sensitive data ..
