---
title: "Twenty Years of Attack and Defense — English overview"
---


# Twenty Years of Attack and Defense

### 2007 to Now — Penetration Testing, Defense, and Competition

This is the English overview of a book being written in Chinese, in public, in drafts. The chapters themselves are in Chinese; links below go to them.

简体中文：[完整目录与正文](../README.md)

## What the book is

I got into security in 2007 and started working in 2010. My first job was a network administrator at an IDC on the edge of the city — two bus rides away. Night shifts were the worst: the phone would ring because a customer's site had been injected, or the machine was running a PHP DDoS script and the uplink was saturated. No port mirroring, no traffic graphs; you stood in front of the rack and pulled cables one by one to see which one made the traffic drop. By the time you finished, it was morning.

Twenty years later, the tools have changed and the rules have grown. But put that same box from 2010 on a network today and it will still get compromised; the difference is the people answering will have an EDR, a WAF, cloud audit logs and a wall of dashboards.

This is not a memoir — it is a technical map: where each part of the craft came from, what it looks like now, and how it ended up on the CTF and red-team competition floor. The order matters: practice came first, the arena came later.

## Who it is for

- Someone starting out who hasn't yet worked out the difference between "penetration test" and "intrusion".
- Someone who has only seen one corner of this and wants the whole map.
- Someone who is strong on CTF but has never been let loose on a real network.

I am not a big name in this field. I have just been at it longer, taken more detours, and am willing to write them down. If it saves someone a few detours, it was worth it.

## Rules the book is written by

- **Order:** explain it first, then the craft, then the cases — Science, Method, Practice.
- **Every chapter opens with a story** — a case I worked, or one reconstructed from typical cases, and the text says which. Then the breakdown, then a one-page checklist.
- **A "mechanics and maths" section in every chapter:** why it holds, and where it breaks. No formulas for their own sake.
- **Every chapter ends with "What changes in the AI era":** where a model can take over, and what a person still has to hold.
- Cases are anonymized; everything is from authorized assessments, public ranges and public competitions.

## Contents

### Part 1 — Science: nine slices (from 2007 on)

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 01 | 2007: what security looked like | forums as the classroom, the craft of that era, three layers that changed and one that did not, attack graphs | draft |
| 02 | Penetration testing: a craft with authorization | the authorization letter and the legal line, NIST SP 800-115 / PTES / OWASP WSTG, CVSS v4.0 / EPSS / KEV, retesting, the rule of three | draft |
| 03 | How vulnerabilities are actually found | black box, code review, fuzzing, patch diffing, and models; vulnerability lifetime; what a bug is worth | draft |
| 04 | Internal networks and AD: why the domain controller ends it | credentials and Kerberos tickets, lateral paths, identity is permission | to write |
| 05 | Enterprise security and red-blue exercises: a day on the defense side | boundaries, endpoint, identity, data, monitoring; MTTD / MTTR; alert base rates | to write |
| 06 | Cloud and containers: after the boundary disappears | IAM, metadata, object storage, K8s, RBAC, where the old lessons fail | to write |
| 07 | Email and people: the easiest way in | SPF / DKIM / DMARC, spoofing, BEC, social engineering, out-of-band verification | to write |
| 08 | How CTF happened | from puzzles to competitions, Jeopardy / AWD / KOTH, what comes back to real work and what doesn't | to write |
| 09 | AI enters both sides | the model in attack and in defense, the model as attack surface, what a benchmark does and doesn't measure | to write |

### Part 2 — Method: 15 lectures by technical area

Web exploitation · WAF offense and defense · code review (PHP / Java / Go; taint analysis, CodeQL, Semgrep) · vulnerability research (fuzzing, patch diffing, 1day / Nday, CVE reproduction) · binary exploitation (stack, heap, ROP, sandbox) · reverse engineering (static/dynamic, unpacking, mobile, firmware, symbolic execution) · crypto (number theory, block modes, elliptic curves, lattices, protocol bugs) · misc and forensics (traffic, steganography, memory, disk) · internal networking (entry, jump hosts, credentials, Kerberos, lateral movement, domain) · social engineering and email forgery · enterprise security and red-blue exercises (EDR / NDR / honeypots / SOC) · container security (Docker / K8s, escapes, RBAC) · cloud security (credentials, IAM, metadata, object storage, audit) · the evolution of the toolchain · AI-era offense and defense (LLM assistance, prompt injection, agent risk, model evaluation)

### Part 3 — Practice: 12 real engagements + 12 CTF problems

Real engagements (01–12, all anonymized or from public ranges and public incidents): early SQL injection takeovers · the upload-to-shell years · WAF bypass years · the first 0day from code review · patch-diffing Ndays · domain compromise from one host to the DC · a forged email that passes SPF · red team at a national exercise: boundary breach and internal dwell · cloud credential leak · container escape · mass 1day supply-chain hits · an AI incident: prompt injection and agent overreach

CTF and competitions (13–24): blind SQL injection · deserialization and SSTI · upload, inclusion and SSRF · stack and ROP · heap and UAF · sandbox escape · reversing and anti-debugging · virtual machines and symbolic execution · RSA and number theory · block ciphers, elliptic curves and lattices · traffic and steganography · AWD

## Read the chapters (Chinese)

- [01 2007: what security looked like](../part1-science/01-days-before-ctf.md)
- [02 Penetration testing: a craft with authorization](../part1-science/02-pentest-as-a-craft.md)
- [03 How vulnerabilities are actually found](../part1-science/03-how-vulnerabilities-are-found.md)
- [Part 1 index (with per-chapter outline)](../part1-science/README.md)

## Status

Part 1: 3 of 9 chapters drafted. Parts 2 and 3: outlined only.

The Chinese text is the source. There is no full English edition yet — this page is the overview, and a translation may come later.

Corrections are welcome: open an issue on GitHub.

## Licence

CC BY-NC-SA 4.0. Attribution, non-commercial, share-alike. Please credit the author and link back; for commercial use, contact the author.