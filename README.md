# OSINT & Security Research

A personal documentation of OSINT tools and attack techniques I've explored as part of my cybersecurity learning journey.

> ⚠️ Everything here is for **educational purposes only**. All tools were used ethically and legally on my own accounts and test environments.

---

## Tools Explored

---

### 1. Epieos
**Category:** Email OSINT / Digital Footprint Investigation

**What it is:**
Epieos is an OSINT tool that takes an email address as input and reveals publicly linked information — including connected Google accounts, profile photos, linked services, and overall digital footprint.

**What I used it for:**
- Investigating what information is publicly exposed from an email address
- Understanding how much personal data is visible without any authentication
- Practicing reconnaissance techniques used in the early phases of a pentest

**Key takeaway:**
A single email address can expose far more information than most people realize. This tool highlights the importance of using separate emails for different services and being mindful of digital footprint.

**Link:** https://epieos.com

---

### 2. Homoglyph Attacks
**Category:** Phishing / Social Engineering / Domain Spoofing

**What it is:**
A homoglyph attack exploits characters that look visually identical but are technically different — for example, the Latin letter "a" vs the Cyrillic "а". Attackers use this to register fake domains or usernames that appear legitimate at a glance.

**Example:**
```
google.com   ← legitimate
gοοgle.com   ← fake (Greek omicron instead of "o")
```

**How attackers use it:**
- Register lookalike domains for phishing campaigns
- Craft deceptive URLs in emails to trick users into clicking
- Bypass username filters on platforms

**Tools for detection:**
- **dnstwist** — generates homoglyph variations of a domain and checks if they're registered
- **homoglyph** Python library — programmatically generates lookalike character sets

**Key takeaway:**
Always verify URLs character by character before entering credentials. This attack is surprisingly effective because the human eye naturally fills in what it expects to see.

---

### 3. Have I Been Pwned (HIBP)
**Category:** Breach Intelligence / Credential Exposure

**What it is:**
Have I Been Pwned (haveibeenpwned.com) is a free service that checks whether an email address or phone number has appeared in any known public data breaches. It aggregates breach data from incidents like LinkedIn, Adobe, and hundreds of other compromised platforms.

**What it reveals:**
- Which data breaches an email appeared in
- What type of data was exposed (passwords, usernames, phone numbers, etc.)
- When the breach occurred

**What I used it for:**
- Checking exposure of my own accounts across known breaches
- Understanding credential stuffing risks
- Learning how breach data is aggregated and used in OSINT reconnaissance

**Key takeaway:**
Credential exposure is more common than people think. Checking regularly and using unique passwords per service significantly reduces risk.

**Link:** https://haveibeenpwned.com

---

## Purpose

This repo is part of my self-study path toward **CompTIA Security+** and beyond. I document tools as I explore them — both to solidify my own understanding and to share notes with others learning cybersecurity.

---

📍 Pokhara, Nepal | [@a-bhattarai](https://github.com/a-bhattarai)
