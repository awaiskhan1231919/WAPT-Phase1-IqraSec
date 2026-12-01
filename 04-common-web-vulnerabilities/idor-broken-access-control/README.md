# 🔓 Task 4a — Broken Access Control: IDOR

![Status](https://img.shields.io/badge/Status-Solved-brightgreen?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square)
![OWASP](https://img.shields.io/badge/OWASP-A01%3A2021%20Broken%20Access%20Control-003B57?style=flat-square)

**Lab:** TryHackMe — *IDOR: Santa's Little IDOR* (Advent of Cyber 2025)

---

## 🎯 Objective

Understand and practically exploit an **Insecure Direct Object Reference (IDOR)** vulnerability, by
manipulating an object reference (an ID in a URL or request parameter) to access data or resources
belonging to another user/order without proper authorisation checks.

---

## 📘 Vulnerability / Concept

IDOR falls under **Broken Access Control** (OWASP Top 10 — **A01:2021**). It occurs when an application
exposes a direct reference to an internal object — a database row ID, filename, or order number — in a
URL, form field, or API parameter, and then uses that value to fetch data **without verifying the
currently logged-in user is actually authorised to access that specific object**.

```
/order?id=1001   →   change to   →   /order?id=1002
```

Because the reference is predictable/sequential, an attacker can change the value to one belonging to
someone else and retrieve or modify data that should have been restricted.

> The flaw is **not** in authentication (the user is genuinely logged in) but in **authorisation** — the
> server trusts the client-supplied identifier instead of re-checking ownership/permissions on every
> request, server-side.

---

## 🧪 Testing Approach

1. Logged into the *Santa's Little IDOR* web application as a normal/legitimate user.
2. Identified a request/URL parameter directly referencing a specific object (an order, gift, or item ID
   tied to the logged-in account) — reviewed on the **"IDOR on the Shelf"** task.
3. Modified that identifier (incrementing/decrementing, or substituting another plausible value) to see if
   the application would return data belonging to a different account.
4. Confirmed the vulnerability: the server returned another user's/order's data in response to the
   tampered identifier, with no additional authorisation check or access-denied response.

---

## 🖼️ Evidence / Screenshots

**TryHackMe "IDOR: Santa's Little IDOR" — 100% completed**
![IDOR Santa's Little IDOR](./screenshots/IDOR_SantasLittleIDOR.png)

---

## 💥 Impact

An attacker could view, modify, or delete other users' private data (another customer's order details,
personal information, account resources) simply by changing an ID — no special privileges required.
Impact ranges from information disclosure/privacy breach up to full account takeover or unauthorized
modification of another user's data, and can usually be automated across a whole range of IDs,
multiplying the number of affected users.

## 🛠️ Remediation

- Perform **server-side authorisation checks** on every request that accesses an object — verify it
  belongs to (or is permitted for) the currently authenticated user before returning/modifying it.
- Prefer **indirect references** (random, non-sequential UUIDs, or per-user mapping tables) instead of
  predictable sequential IDs.
- Implement centralised access-control middleware/policy enforcement rather than ad-hoc per-route checks;
  deny access by default.
- Log and monitor repeated/sequential access attempts to different object IDs — a strong indicator of IDOR
  enumeration.

## 💡 What I Learned

- IDOR is simple to test for but very common in real applications, because developers often assume a user
  "shouldn't know" another user's ID instead of re-checking ownership server-side.
- Authentication (who you are) and authorisation (what you're allowed to do) are separate controls — a
  flaw in the second can completely undermine the first.
- Any identifier in a URL or JSON body should always be tested by substitution during a web app pentest.

---
[⬅ Back to main README](../../README.md)
