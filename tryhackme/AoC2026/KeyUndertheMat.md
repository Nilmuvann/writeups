# Key Under the Mat (TryHackMe)

**Type:** Informational room on password attacks
**Tools:** None (reading + one hands-on task)
**Status:** Completed

> No flags or passwords in this writeup.

## Goal

Understand how attackers obtain and guess passwords, and why a weak or reused password is the "key under the mat".

## What the room covered

- **Credential stuffing:** username/password pairs leaked from one service are replayed automatically against other services. It works because people reuse passwords.
- **Keyboard walk patterns:** passwords built from adjacent keys (rows, columns, diagonals). They look random but are in every serious wordlist.
- **"Stalker notebook" task:** guessing passwords from a person's social media posts (solved 3/3). Pets, names, birthdays, favorite teams and hometowns are the usual ingredients.

## Detection and response

**Detect**
- Credential stuffing: failed logons across **many different accounts** from the same IPs/ASNs, unusual user agents, sudden spikes in login volume.
- A successful logon after a run of failures, or from a new country/device, is high priority.
- Check user passwords against known breach corpora.

**Prevent**
- MFA, ideally phishing-resistant (FIDO2/passkeys). The single strongest control against stuffing.
- Password blocklists at set time: breached passwords, keyboard walks, company name (NIST SP 800-63B).
- Rate limiting, lockout thresholds, bot protection on login pages.
- Password managers and a unique password per service; awareness of what people post publicly.

## Lessons learned

- Credential stuffing is not brute force: the attacker uses real leaked passwords, so a strong password reused twice is only as safe as the weaker site.
- Keyboard walks feel random to humans but not to wordlists.
- Public posts are a ready-made wordlist for targeted guessing.
- For practice later (not used in the room): CUPP for profile-based wordlists, CeWL for wordlists scraped from a website.
