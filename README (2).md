# 🔐 FUTURE_CS_03 — API Security Risk Analysis

<div align="center">

![Security](https://img.shields.io/badge/Type-API%20Security-blue?style=for-the-badge)
![OWASP](https://img.shields.io/badge/Framework-OWASP%20Top%2010%202023-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Task](https://img.shields.io/badge/Task-Cybersecurity%2003-orange?style=for-the-badge)

**Author:** Anshul &nbsp;|&nbsp; **Organization:** Future Interns &nbsp;|&nbsp; **Date:** March 24, 2026

</div>

---

## 📋 Overview

This repository contains the results of a comprehensive **API Security Risk Analysis** performed on the **ReqRes.in** mock REST API as part of **Cybersecurity Task 03 (Future Interns 2026)**.

The objective was to identify insecure patterns aligned with the **OWASP API Security Top 10 (2023)** and document findings in a structured security report with evidence.

> **Disclaimer:** This assessment was conducted for educational purposes only on a publicly available mock API. No real systems were targeted, and no harmful actions were performed.

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `TASK03-REPORT.pdf` | Full API Security Risk Analysis Report (PDF) |
| `TASK03-REPORT.docx` | Full API Security Risk Analysis Report (Word) |
| `README.md` | This file — project overview and findings summary |

---

## 🎯 Target

| Property | Value |
|----------|-------|
| **Base URL** | `https://reqres.in/api` |
| **Type** | Public mock REST API |
| **Purpose** | Testing and learning |

---

## 🔍 Scope

The assessment was limited to publicly accessible endpoints of the ReqRes API.

**Tested areas:**

- 🔑 Authentication endpoints — `/api/login`, `/api/register`
- 👤 User endpoints — `/api/users`, `/api/users/{id}`
- 🧪 Edge cases — input validation, pagination, payload injection

> No denial-of-service or destructive testing was performed.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Postman** | API testing and request collection |
| **Burp Suite Community Edition** | HTTP interception and header analysis |

---

## 📐 Methodology

Testing followed the **OWASP API Security Top 10 (2023)** framework.

1. Endpoint discovery and manual testing
2. Authentication and authorization testing
3. Input validation and edge case testing
4. HTTP method and header analysis
5. Mapping findings to OWASP categories

All testing was conducted manually using crafted requests and observed responses.

---

## 🚨 Key Findings

| # | OWASP Category | Severity | Status |
|---|---------------|----------|--------|
| API1 | Broken Object Level Authorization (BOLA) | 🔴 HIGH | Observed |
| API2 | Broken Authentication | 🔴 HIGH | Observed |
| API3 | Broken Object Property Level Authorization (Mass Assignment) | 🔴 HIGH | Observed |
| API5 | Broken Function Level Authorization | 🔴 HIGH | Observed |
| API6 | Unrestricted Access to Sensitive Business Flows | 🔴 HIGH | Observed |
| API8 | Security Misconfiguration | 🔴 HIGH | Observed |
| API9 | Improper Inventory Management | 🟡 MEDIUM | Observed |
| API10 | Unsafe Consumption of APIs | 🔵 INFO | Partial |

> **Note:** ReqRes.in is a mock API. Findings represent insecure patterns and are not exploitable in a real-world context.

---

## 🔑 Critical Highlights

### 🔓 Zero Authentication Enforcement
Any caller who knows a valid email address can obtain a bearer token without supplying the correct password — the password field is functionally ignored on both `/api/login` and `/api/register`.

### 📂 Open User Enumeration (BOLA)
All 12 user records are accessible without any authentication header by simply incrementing the user ID in the URL path (`/api/users/1` through `/api/users/12`).

### ⚠️ Mass Assignment via PUT
A PUT request to `/api/users/{id}` with `"role": "admin"` and `"is_admin": true` in the body returns 200 OK with those values reflected — no field filtering is applied.

### 🔍 Infrastructure Disclosure
Every response leaks the full infrastructure stack via headers: `X-Powered-By`, `Server: cloudflare`, Heroku NEL endpoints, and internal request IDs — all accessible without authentication.

### 👻 Undocumented Endpoints
The API manifest (`GET /api`) doesn't list `/api/login` or `/api/register`, yet both are fully active — a classic improper inventory management issue.

---

## 📊 Summary Stats

```
Total OWASP Categories Assessed : 10
Fully Observed Findings          :  7
Partial Findings                 :  1
Not Applicable                   :  2
High Severity                    :  6
Medium Severity                  :  1
Informational                    :  1
```

---

## 🛡️ Top Recommendations

1. **Enforce authentication** on all user data endpoints — return `401 Unauthorized` to unauthenticated callers
2. **Validate passwords** against stored hashed credentials on every authentication attempt
3. **Implement short-lived JWT tokens** with expiry, scope, and cryptographic signing
4. **Use field allowlists** on all write endpoints to prevent mass assignment
5. **Remove infrastructure-revealing headers** (`X-Powered-By`, etc.) from all responses
6. **Document all active endpoints** in the API manifest and enforce HTTP verb restrictions
7. **Add input validation** and sanitisation for all user-supplied fields

---

## 🏷️ Tags

`#APISecurity` `#OWASP` `#OWASPTop10` `#CyberSecurity` `#Postman` `#BurpSuite` `#APITesting` `#PenetrationTesting` `#FutureInterns` `#InfoSec` `#REST`

---

<div align="center">

Made with 🔐 by **Anshul** — Future Interns Cybersecurity Track 2026

</div>
