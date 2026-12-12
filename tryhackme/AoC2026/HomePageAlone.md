# Home (Page) Alone (TryHackMe)

**Type:** Intro room on web basics
**Tools:** Browser (view source, DevTools), curl
**Status:** Completed

> No flags or passwords in this writeup.

## Goal

Learn how a web page is built and delivered: HTML, CSS, JavaScript, HTTP vs HTTPS, HTTP methods and status codes.

## Key concepts

- **HTML / CSS / JS:** structure, style, client-side logic. All of it is sent to the browser, so comments, hidden fields and JS logic are readable by anyone.
- **HTTP vs HTTPS:** HTTP is plaintext. HTTPS is HTTP inside TLS: encryption, integrity and server authentication via certificate.
- **Methods:** `GET` reads (parameters in the URL, so they end up in logs and history), `POST` sends data in the body, `DELETE` removes a resource.
- **Status codes:** `2xx` success, `3xx` redirect, `4xx` client error (`401` unauthenticated, `403` forbidden, `404` not found), `5xx` server error.

## Tip
In the browser: `Ctrl+U` for page source, `F12` → Network for requests, methods and status codes.

## Detection and response

**Detect:** web server / WAF logs in a SIEM; bursts of `404` from one IP (directory enumeration), spikes of `401`/`403`, unexpected `PUT`/`DELETE`/`TRACE` from unauthenticated clients, secrets in query strings, plaintext HTTP to systems that should be HTTPS-only.

**Prevent:** HTTPS everywhere (80→443 redirect, HSTS); allowlist HTTP methods and require authN/authZ for state-changing ones; strip comments and secrets from front-end code; validate on the server, never only in JS; rate limiting and uniform error pages.

## Lessons learned

- Anything the browser receives is public. Client-side checks are UX, not security.
- Never put sensitive data in a GET request: URLs are logged everywhere.
- Status codes leak information: `403` vs `404` tells an attacker a resource exists.
- `curl -v` and the DevTools Network tab are the first tools for understanding any web target.
