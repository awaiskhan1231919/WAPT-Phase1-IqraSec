<div align="center">

# 🛡️ WAPT Internship — Phase 1
### Web Application Penetration Testing · IqraSec Academy

![Status](https://img.shields.io/badge/Status-Phase%201%20Completed-brightgreen?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Web%20App%20Security-red?style=for-the-badge)
![Internship](https://img.shields.io/badge/Internship-IqraSec%20Academy-blue?style=for-the-badge)

![TryHackMe](https://img.shields.io/badge/TryHackMe-Rooms%20Completed-red?style=flat-square)
![PortSwigger](https://img.shields.io/badge/PortSwigger-Labs%20Solved-orange?style=flat-square)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-Repeater-black?style=flat-square)
![OWASP](https://img.shields.io/badge/OWASP-Top%2010-003B57?style=flat-square)

</div>

---

## 📖 About this Repository

This repository documents **Phase 1** of my Web Application Penetration Testing (WAPT) internship at
**IqraSec Academy**. It covers the foundational skills required before real-world assessments: HTTP
fundamentals, reconnaissance & enumeration, manual testing with Burp Suite, and hands-on exploitation of
two common web vulnerability classes.

Every task below was completed on **TryHackMe** and **PortSwigger Web Security Academy** — both
purpose-built, legally authorized training environments. Each folder contains a full write-up (objective,
concept, methodology, evidence, and key learnings) along with the original screenshots captured during
testing.

> 📅 **Phase 1 window:** 1 – 3 December 2026
> ➡️ **Next:** Phase 2 (3 – 14 December 2026) — applying these fundamentals to a real-world-style WAPT project.

---

## 🗂️ Repository Structure

```text
WAPT-Phase1-IqraSec/
│
├── 01-web-fundamentals/
│   ├── README.md                  → HTTP, URLs, methods, status codes, headers, cookies
│   └── screenshots/
│
├── 02-recon-enumeration/
│   ├── README.md                  → Active & passive recon, content discovery, Gobuster
│   └── screenshots/
│
├── 03-burp-suite/
│   ├── README.md                  → Burp Suite Repeater: capture, modify, replay
│   └── screenshots/
│
├── 04-common-web-vulnerabilities/
│   ├── idor-broken-access-control/
│   │   ├── README.md              → IDOR exploitation walkthrough
│   │   └── screenshots/
│   └── sql-injection/
│       ├── README.md              → SQLi authentication bypass walkthrough
│       └── screenshots/
│
└── README.md                      → you are here
```

---

## 📋 Tasks Overview

| # | Task | Topics Covered | Tools Used | Status |
|---|------|-----------------|------------|:------:|
| 1 | [Web Fundamentals](./01-web-fundamentals) | HTTP requests/responses, methods, status codes, headers, cookies, security headers | Browser DevTools, curl | ✅ |
| 2 | [Recon & Enumeration](./02-recon-enumeration) | Active & passive recon, DNS, OSINT, content discovery | whois, nslookup, dig, Shodan, Gobuster | ✅ |
| 3 | [Burp Suite](./03-burp-suite) | Intercepting proxy, Repeater, request tampering | Burp Suite (Proxy & Repeater) | ✅ |
| 4a | [IDOR / Broken Access Control](./04-common-web-vulnerabilities/idor-broken-access-control) | Insecure Direct Object Reference, OWASP A01:2021 | Burp Suite, Browser | ✅ |
| 4b | [SQL Injection](./04-common-web-vulnerabilities/sql-injection) | Authentication bypass via SQLi, OWASP A03:2021 | PortSwigger Academy, Browser | ✅ |

---

## 🧰 Tools & Technologies

| Category | Tools |
|---|---|
| **Interception / Manual Testing** | Burp Suite (Proxy, Repeater, Inspector) |
| **Reconnaissance** | whois, nslookup, dig, traceroute, ping, telnet, netcat |
| **OSINT / Content Discovery** | DNSDumpster, Shodan.io, Gobuster, Google Dorking, Wayback Machine |
| **Vulnerability Practice Platforms** | TryHackMe, PortSwigger Web Security Academy |
| **Core Protocol Knowledge** | HTTP/HTTPS, DNS, TCP/IP |

---

## 🎯 Skills Demonstrated

- Reading and manually crafting raw HTTP requests/responses
- Structuring a reconnaissance workflow from passive → active → content discovery
- Using Burp Suite Repeater to intercept, tamper with, and replay requests
- Identifying and exploiting **Broken Access Control (IDOR)**
- Identifying and exploiting **SQL Injection** to bypass authentication
- Writing clear, structured penetration-testing documentation (objective, methodology, impact, remediation)

---

## ⚠️ Disclaimer

All testing in this repository was performed exclusively against **intentionally vulnerable, legally
authorized lab environments** (TryHackMe rooms and PortSwigger Web Security Academy labs) as part of a
supervised academic internship. None of the techniques documented here were used against any system
without explicit permission. This repository is for **educational purposes only**.

---

## 👤 Author

**Awais Khan**
WAPT Intern @ IqraSec Academy
