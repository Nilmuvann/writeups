# Gone Phishing (TryHackMe)

**Type:** Informational room on social engineering / phishing
**Tools:** None (reading + one hands-on task)
**Status:** Completed

> No flags or passwords in this writeup.

## Goal

Learn to spot a phishing email from its red flags before clicking anything, and know how to verify a suspicious request.

## What the room covered

Five red flags:

1. **Real sender vs display name:** the display name can say "CEO" or "Your Bank"; the address in `From` (and `Return-Path`) is what counts.
2. **Lookalike domains:** typos, swapped characters or extra words that imitate a real domain.
3. **Masked links:** the link text says one thing, the `href` points somewhere else. Hover before you click.
4. **Urgency and pressure:** "within 24 hours", "your account will be locked". Designed to stop you thinking.
5. **Generic greetings:** "Dear customer" instead of your name.

Plus **second-channel verification**: confirm an odd request by calling or messaging the sender through a channel you already know, never by replying to the email.

**Wereville mailbox task:** classify each email as phishing or legitimate (passed).

## Detection and response

**Detect / block at the gateway**
- SPF, DKIM and DMARC on your own domain, aiming for `p=reject`. This stops exact-domain spoofing, not lookalikes.
- Lookalike domain monitoring: alert on newly registered domains similar to yours, register common typos defensively, request takedowns.
- Link rewriting with time-of-click checks, and attachment sandboxing before delivery.

**At the user**
- "External sender" banner, especially useful when the display name mimics a colleague.
- One-click "Report phishing" button; SOC pulls the same message from every mailbox.
- Callback verification as a process: bank detail changes, urgent payments and MFA resets only after a call to a known number.

**Limit the damage**
- Phishing-resistant MFA (FIDO2/passkeys), so a stolen password alone is not enough.

## Lessons learned

- The display name is decoration; the real address and domain are the evidence.
- One red flag rarely proves anything. Phishing usually stacks several: unfamiliar domain + urgency + generic greeting.
- Legitimate companies send urgent emails too, so the reliable test is second-channel verification.
- DMARC protects your exact domain, not `examp1e.com`. Lookalikes need monitoring and user awareness.
- Social engineering bypasses technology, so technical controls and user reporting have to work together.
