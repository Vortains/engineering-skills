---
name: cybersecurity-anti-fraud
description: Reference skill for OWASP application/API security, ASVS verification, WSTG testing, threat modeling (Threat Dragon), Cloudflare Turnstile bot protection, and MaxMind minFraud risk scoring. Use when hardening apps/APIs, conducting security reviews, modeling threats, or integrating anti-bot and anti-fraud checks.
---

# Cybersecurity & Anti-Fraud

Reference guide synthesizing patterns from:
- `OWASP/CheatSheetSeries`
- `OWASP/API-Security`
- `OWASP/wstg`
- `OWASP/ASVS`
- `OWASP/threat-dragon`
- `cloudflare/turnstile-demo-workers`
- `maxmind/minfraud-api-node`

## 1. Secure Coding & Hardening (`OWASP/CheatSheetSeries`, `OWASP/ASVS`)
- **Input & Output**: Validate all inputs with strict allowlists/schemas; use parameterized queries (never string concatenation); encode outputs contextually to prevent XSS.
- **Secrets & Crypto**: Never commit secrets; use `Argon2id` (or `bcrypt`) for password hashing; use `crypto.timingSafeEqual` for secret/HMAC comparisons.
- **Headers & Cookies**: Enforce `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, and `HttpOnly; Secure; SameSite` cookies.

## 2. API Security (`OWASP/API-Security`)
- **BOLA / BFLA**: Enforce object-level ownership (`WHERE id = $1 AND owner_id = $2`) and function-level role checks on every endpoint—never trust client-supplied IDs or roles.
- **Mass Assignment**: Explicitly pick/allowlist DTO fields before persisting; reject unknown properties.
- **Rate Limiting & SSRF**: Apply per-IP/user/tenant rate limits on auth and expensive endpoints; block private IP ranges (`10.0.0.0/8`, `169.254.169.254`, `127.0.0.0/8`) on outbound URL fetches.

## 3. Threat Modeling & Security Testing (`OWASP/threat-dragon`, `OWASP/wstg`)
- **STRIDE Threat Modeling**: Map Data Flow Diagrams (processes, data stores, external entities, trust boundaries) and enumerate Spoofing, Tampering, Repudiation, Information Disclosure, DoS, and Elevation of Privilege risks.
- **Verification**: Use WSTG checklists for auth, session, access control, input validation, and business logic abuse testing before release.

## 4. Bot & Abuse Protection (`cloudflare/turnstile-demo-workers`)
- **Server-Side Verification**: Never trust client-side Turnstile completion alone; always POST `cf-turnstile-response` + `secret` + `remoteip` to Cloudflare's `siteverify` endpoint from your backend/Worker.
- **Idempotency**: Turnstile tokens are single-use and expire quickly; reject replayed or missing tokens on signup, login, and checkout.

## 5. Transaction & Account Fraud (`maxmind/minfraud-api-node`)
- **Signal Enrichment**: Send IP address, user-agent, email domain/hash, billing/shipping address, and device/session context to minFraud Insights/Factors.
- **Risk Tiering**: Map `riskScore` and disposition (`accept`, `manual_review`, `reject`) to step-up verification (e.g., 3DS, OTP) rather than blind hard-blocks on borderline scores.
