# 💉 Task 4b — SQL Injection: Login Bypass

![Status](https://img.shields.io/badge/Status-Solved-brightgreen?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-orange?style=flat-square)
![OWASP](https://img.shields.io/badge/OWASP-A03%3A2021%20Injection-003B57?style=flat-square)

**Lab:** PortSwigger Web Security Academy — *SQL injection vulnerability allowing login bypass*

---

## 🎯 Objective

Understand and exploit a **SQL Injection (SQLi)** vulnerability in a login form, with the goal of
bypassing authentication entirely and logging in as the `administrator` user without knowing their
password.

---

## 📘 Vulnerability / Concept

SQL injection occurs when user-supplied input is concatenated directly into a SQL query instead of being
treated strictly as data (e.g. through parameterised queries). A typical vulnerable login check builds a
query similar to:

```sql
SELECT * FROM users WHERE username = 'INPUT_USER' AND password = 'INPUT_PASS'
```

If the username field isn't sanitised, an attacker can inject SQL syntax that changes the query's logical
structure. A classic login-bypass payload:

```sql
administrator'--
```

The single quote closes the username string early, and `--` comments out the rest of the query (including
the password check). The query the database actually executes becomes:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = ''
```

Everything after `--` is a comment, so the password check is never evaluated — the application logs the
attacker in as administrator purely by trusting the username field.

---

## 🧪 Testing Approach

1. Opened the lab's login page and confirmed the input wasn't sanitised by submitting a single quote
   (`'`) to trigger a SQL syntax error.
2. In the **username** field, submitted the payload `administrator'--` (with a trailing space after the
   comment, as required by some database engines) and left the password field empty.
3. Submitted the login form and observed the application's response.
4. Verified success by navigating to the **My Account** page and confirming the session belonged to the
   `administrator` account, with no credentials for that account ever being used.

---

## 🖼️ Evidence / Screenshots

**PortSwigger lab "SQL injection vulnerability allowing login bypass" — Solved**
![SQLi Login Bypass](./screenshots/PortSwigger_SQLi_LoginBypass.png)

*The account page confirms the session username is `administrator`, proving authentication was bypassed.*

---

## 💥 Impact

Complete authentication bypass with no valid credentials required, giving full administrator-level access
to the application. Depending on query context, the same flaw class can typically be extended to read,
modify, or delete arbitrary data from the underlying database, and in some configurations to execute
further database or OS-level commands — making SQL injection one of the most severe and highest-impact web
vulnerabilities.

## 🛠️ Remediation

- Use **parameterised queries / prepared statements** for all database access so user input is always
  treated as data, never executable SQL syntax.
- Use an ORM with safe query-building methods instead of manually concatenating SQL strings.
- Apply least privilege to the database account used by the application.
- Validate and sanitise input as defence-in-depth, though never as the *only* protection.
- Disable detailed database error messages in production.

## 💡 What I Learned

- A single unsanitised input field can defeat an entire authentication mechanism — no "complex" attack
  needed, just one quote character and a comment sequence in the right place.
- Comment sequences (`--`, `#`) are key to neutralising the rest of a query the developer didn't intend to
  let the attacker control.
- Input validation alone is not sufficient defence; the fix must be at the query-construction level
  (parameterised queries) — confirming why this is rated critical severity in real pentests.

---
[⬅ Back to main README](../../README.md)
