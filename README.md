 
# Room Name — OFFENSIVE SECURITY INTRO

- **Platform:** TryHackMe
- **Category / Path:** Offensive security (introduction)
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
______________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________
# Room Name — Defensive security (introduction)

- **Platform:** TryHackMe
- **Category/Path**: Defensive security (introduction) 
- **Difficulty:** Easy 
- **Date Completed**:13/12/2026
- **Room Link**: https://tryhackme.com/room/defensivesecurityintroexp?utm_campaign=social_share&utm_medium=social&utm_content=room&utm_source=copy&share_date=2026-12-13&sharerId=6b1e4d27a5fbef54d045433d


**Incident Handling & Mitigation**
**Action Taken:** Analyzed server logs to identify the source IP addresses of the three attacks, tracked the most recent intrusion, and enabled necessary firewall and security configurations to mitigate the threat.
