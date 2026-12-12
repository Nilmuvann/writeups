# Next Door Neighbour (TryHackMe)

**Type:** Intro room on IDOR (Insecure Direct Object Reference)
**Tools:** Browser, CyberChef
**Status:** Completed

> No flags or passwords in this writeup. Assumptions: room link picked via search (likely `idor-aoc2026-n8fbmwsa5v`); the exact ID encoding was not recorded, Base64 is assumed as the most common case.

## Goal

Understand what an object reference is and what happens when the server trusts it without checking who is asking.

## Key concepts

- **Reference:** the value the server uses to pick a record, e.g. a user ID in the URL, a cookie or a request body.
- **IDOR:** changing that reference returns someone else's object because the server checks authentication (are you logged in?) but not authorization (is this record yours?). It sits under OWASP Top 10 A01, Broken Access Control.

## Walkthrough

1. Log in with your own account and note the ID in the address bar:

```text
http://TARGET_IP/profile?user_id=<ID>
```

2. Change `user_id` to another value. The page returns the neighbour's data: horizontal IDOR (user to another user).

3. Where the ID is an encoded string instead of a number, decode it, change the value and encode it back:

```bash
echo 'ZXhhbXBsZQ==' | base64 -d     # decode
echo -n 'example' | base64          # encode
```

In CyberChef: `From Base64`, `To Base64`, or `Magic` when the encoding is unknown.

4. Replay the request with the modified reference:

```bash
curl -b 'session=<COOKIE>' 'http://TARGET_IP/profile?user_id=<ID>'
```

## Detection and response

**Detect:** application logs in a SIEM showing one session requesting many different object IDs, especially sequential ones; alerts when the requested object's owner differs from the session user (log both together); DAST or pentests run with two test accounts.

**Prevent:** server-side ownership check on every object access (`WHERE id = ? AND owner_id = :session_user`); take "my" resources from the session (`/profile/me`) instead of a client-supplied ID; central authorization layer plus tests for cross-account access; UUIDs and rate limiting as extra layers, not the fix.

## Lessons learned

- Any ID the client sends is attacker-controlled input. Test every one by swapping in someone else's.
- Encoding is not encryption and not access control. Base64 reverses in one click.
- Unguessable IDs slow down enumeration but do not fix IDOR; only a server-side authorization check does.
- IDOR is an authorization problem, not a login problem, which makes it as much an IAM issue as a web one.
