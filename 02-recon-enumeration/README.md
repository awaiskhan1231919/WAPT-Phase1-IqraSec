# 🔍 Task 2 — Reconnaissance & Enumeration

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square)

Rooms completed: **Active Reconnaissance** · **Passive Reconnaissance** · **Content Discovery**

---

## 🎯 Objective

Learn the reconnaissance phase of a web application penetration test: gathering as much information as
possible about a target before any active exploitation begins — both **passive** recon (no direct
interaction with the target) and **active** recon (direct interaction), plus **content discovery** for
finding hidden files, directories, and subdomains not linked from the visible site.

---

## 📘 Concept / Understanding

### 🟢 Active Reconnaissance
Directly interacting with the target, which can be logged by it.

| Tool | Purpose |
|---|---|
| `ping` | Checks host availability, measures round-trip time (ICMP) |
| `traceroute` | Maps the network path/hops to the target |
| `telnet` | Opens a raw TCP connection to manually talk to a service |
| `netcat (nc)` | Networking Swiss-army-knife — connecting to and banner-grabbing open ports |
| Browser + DevTools | Viewing page source, headers, `robots.txt`, `sitemap.xml` |

### 🔵 Passive Reconnaissance
Gathering information **without** sending traffic directly to the target — much harder to detect.

| Tool | Purpose |
|---|---|
| `whois` | Domain registration data (registrar, name servers, dates) |
| `nslookup` / `dig` | DNS records (A, MX, TXT, NS, CNAME) |
| **DNSDumpster** | Visually maps DNS records and related subdomains/hosts |
| **Shodan.io** | Search engine for internet-connected devices — finds exposed services/banners without touching the host |

### 🟠 Content Discovery
Finding content that exists but isn't linked anywhere visible.

- **Manual discovery** — checking `robots.txt`, `sitemap.xml`, `/.well-known/`, and response headers
  (`Server`, `X-Powered-By`) to fingerprint the framework/stack.
- **OSINT** — Google dorking and web archives/repositories (Wayback Machine, GitHub) to find content that
  used to exist, was indexed, or was accidentally committed.
- **Automated discovery with Gobuster**:
  ```bash
  gobuster dir  -u http://target -w wordlist.txt      # directories/files
  gobuster vhost -u http://target -w wordlist.txt      # virtual hosts
  gobuster dns  -d target.com   -w wordlist.txt        # subdomains
  ```

---

## 🧪 Practical Work

- ✅ **Active Reconnaissance** (7 tasks) — browser, ping, traceroute, telnet, netcat, and a final
  "Putting It All Together" exercise.
- ✅ **Passive Reconnaissance** (7 tasks) — whois / nslookup / dig lookups, DNSDumpster, Shodan.io.
- ✅ **Content Discovery** (8 tasks) — manual file/header checks, OSINT, and Gobuster for directory,
  subdomain, and virtual-host enumeration.

## 🧰 Tools Used
`ping` · `traceroute` · `telnet` · `netcat` · `whois` · `nslookup` · `dig` · `DNSDumpster` · `Shodan.io` ·
`Gobuster` · Browser

---

## 🖼️ Evidence

**Active Reconnaissance — 100% completed**
![Active Reconnaissance](./screenshots/Room1_ActiveReconnaissance.png)

**Passive Reconnaissance — 100% completed**
![Passive Reconnaissance](./screenshots/Room2_PassiveReconnaissance.png)

**Content Discovery — 100% completed**
![Content Discovery](./screenshots/Room3_ContentDiscovery.png)

---

## ✅ Result

All three rooms completed with **100% completion**. Able to run a structured recon workflow: start
passive (whois/DNS/Shodan) → move to active (ping/traceroute/netcat) → map hidden attack surface with
content discovery (manual checks + Gobuster + OSINT) before any exploitation is attempted.

## 💡 Key Learnings

- Recon should move from passive → active to minimise footprint on the target for as long as possible.
- A large part of real-world attack surface (backup files, old endpoints, hidden panels, subdomains) is
  never linked anywhere and is only found through content discovery.
- Combining multiple sources (DNS, Shodan, Gobuster, OSINT) gives a far more complete picture than any
  single tool alone.

---
[⬅ Back to main README](../README.md)
