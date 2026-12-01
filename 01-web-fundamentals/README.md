# 🌐 Task 1 — Web Fundamentals

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square)

Rooms completed: **Web Application Basics** · **HTTP in Detail**

---

## 🎯 Objective

Build a solid foundation in how web applications communicate over HTTP — the structure of a URL, how
requests and responses are formed, common HTTP methods and status codes, the role of headers and
cookies, and how security headers protect a web application. This is the foundation everything in later
tasks (recon, Burp Suite, vulnerability testing) builds on.

---

## 📘 Concept / Understanding

### URLs & the Request/Response Cycle
A web application works on a client–server model. The browser (client) sends an HTTP **request** to a
server, and the server replies with an HTTP **response**. Every resource is identified by a URL, made up
of a scheme, host, optional port, path, and optional query parameters:

```
https://example.com:443/products?id=12
```

An HTTP request has three parts:

| Part | Description |
|---|---|
| **Request line** | Method, path, HTTP version |
| **Headers** | Metadata — `Host`, `User-Agent`, `Cookie`, `Content-Type` |
| **Body** *(optional)* | Data sent with `POST`/`PUT`, e.g. form fields or JSON |

### HTTP Methods

| Method | Purpose |
|---|---|
| `GET` | Requests a resource; should not change server state |
| `POST` | Submits data to the server (login forms, uploads) |
| `PUT` | Replaces a resource entirely |
| `DELETE` | Removes a resource |
| `HEAD` | Same as GET but returns headers only, no body |
| `OPTIONS` | Asks the server which methods are supported |

### HTTP Status Codes

| Range | Meaning | Example |
|---|---|---|
| `1xx` | Informational | 100 Continue |
| `2xx` | Success | 200 OK, 201 Created |
| `3xx` | Redirection | 301 Moved Permanently, 302 Found |
| `4xx` | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found |
| `5xx` | Server error | 500 Internal Server Error, 503 Service Unavailable |

### Security Headers
Headers such as `Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security`, and
`X-Content-Type-Options` instruct the browser to enforce extra protections (blocking inline scripts,
preventing clickjacking, forcing HTTPS, stopping MIME-sniffing). **Missing these headers is itself a
common finding** in a web application penetration test.

### Cookies
Cookies are how applications maintain a session, since HTTP itself is stateless. Key attributes:

- **`Secure`** — only sent over HTTPS
- **`HttpOnly`** — not readable by client-side JavaScript, reducing XSS impact
- **`SameSite`** — restricts cross-site sending, reducing CSRF risk
- **`Expires` / `Max-Age`** — controls cookie lifetime

---

## 🧪 Practical Work

- ✅ **Web Application Basics** (11 tasks) — URLs, HTTP messages, methods, headers, status codes, security
  headers, and a practical task sending a crafted HTTP request to retrieve a flag.
- ✅ **HTTP in Detail** (7 tasks) — HTTP(S), requests/responses, methods, status codes, headers, cookies,
  and a final "Making Requests" exercise.
- Used browser DevTools (Network tab) and `curl` to inspect and manually craft raw requests rather than
  relying only on the rendered page.

## 🧰 Tools Used
`Browser DevTools` · `curl` · TryHackMe AttackBox (Kali terminal)

---

## 🖼️ Evidence

**Web Application Basics — 100% completed**
![Web Application Basics](./screenshots/Room1_WebApplicationBasics.png)

**HTTP in Detail — 100% completed**
![HTTP in Detail](./screenshots/Room2_HTTPinDetail.png)

---

## ✅ Result

Both rooms completed with **100% completion**. Able to read and construct raw HTTP requests, identify
method/status/headers in an exchange, and explain the purpose of cookies and security headers.

## 💡 Key Learnings

- HTTP is stateless — sessions only exist through mechanisms like cookies or tokens added by the app.
- Every security test comes down to manipulating these basic building blocks (method, headers, body,
  status code), making this the real foundation for Burp Suite and vulnerability testing later.
- Missing/misconfigured security headers and cookie flags are reportable findings on their own.

---
[⬅ Back to main README](../README.md)
