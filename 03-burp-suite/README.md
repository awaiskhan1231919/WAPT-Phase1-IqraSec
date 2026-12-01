# 🧨 Task 3 — Burp Suite: Repeater

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square)
![Tool](https://img.shields.io/badge/Tool-Burp%20Suite-black?style=flat-square)

Room completed: **Burp Suite: Repeater**

---

## 🎯 Objective

Learn Burp Suite's **Repeater** tool — one of the most-used features in manual web application testing.
Repeater lets a tester capture an HTTP request, send it to a dedicated workspace, then modify and resend
that exact request as many times as needed to observe how the server's response changes, without
repeating the original action in the browser.

---

## 📘 Concept / Understanding

Burp Suite works as an intercepting proxy sitting between the browser and the server. Any request
captured in the **Proxy** tab can be sent to **Repeater** (`Ctrl+R` / right-click → *Send to Repeater*)
for manual, repeated testing.

| Feature | What it does |
|---|---|
| **Why Repeater is needed** | Many vulnerabilities (IDOR, SQLi, parameter tampering, broken access control) require sending the same request many times with small changes — slow and error-prone directly from the browser |
| **Basic usage** | Edit the request line, headers, parameters, or body, then click **Send** to view the raw response instantly |
| **Message Analysis Toolbar** | Pretty-print, render, or search within the request/response; switch between raw and hex views |
| **Inspector** | Structured, collapsible panel breaking the request/response into Headers, Cookies, and Body — edit values without touching raw text |

The practical example and challenges required capturing a request, identifying a parameter controlling
server-side behaviour (an ID, a price, a role), modifying it in Repeater, and observing the response to
confirm the server trusted client-supplied data without proper validation.

---

## 🧪 Practical Work

- ✅ Completed **Burp Suite: Repeater** (9 tasks): introduction, what Repeater is, basic usage, Message
  Analysis Toolbar, Inspector, a guided practical example, the main **Challenge**, and the
  **Extra-Mile Challenge**.
- Captured live requests via the Proxy tab and forwarded them to Repeater.
- Modified request parameters/headers in Repeater and compared responses (status code, body, length)
  without repeating the browser action.
- Used the Inspector panel to quickly locate and edit specific header/body values.

## 🧰 Tools Used
`Burp Suite (Proxy & Repeater)` · Browser configured with Burp's proxy

---

## 🖼️ Evidence

**Burp Suite: Repeater — 100% completed (Challenge + Extra-Mile Challenge)**
![Burp Suite Repeater](./screenshots/Room1_Repeater.png)

---

## ✅ Result

Room completed with **100% completion**, including both the Challenge and Extra-Mile Challenge. Able to
capture a request in Burp, send it to Repeater, and iteratively modify/resend it to probe how a target
handles tampered input.

## 💡 Key Learnings

- Repeater turns manual testing from a one-shot browser action into a controlled, repeatable experiment —
  the core workflow behind testing IDOR, SQL injection, and access-control issues.
- The Inspector panel speeds up testing by structuring the request instead of forcing raw text edits.
- A `200 OK` response can still hide an error — always compare the **body/length**, not just the status
  line.

---
[⬅ Back to main README](../README.md)
