# Who's Home? (TryHackMe)

**Type:** Blue Team / Windows event log investigation
**Tools:** Event Viewer (Security log)
**Status:** Completed

> No flags or passwords in this writeup.

## Goal

Investigate the Windows Security log on the host "ElfOS", work out who logged in, and find a user account that should not exist.

## Investigation

1. Identified the OS of the target host.
2. Opened **Event Viewer → Windows Logs → Security**.
3. Filtered successful logons (**4624**) and read the account's full name from the event details.
4. Reviewed the local accounts on ElfOS and compared them against what looked legitimate.

### Finding

One local account, **betti**, stood out:

- its **creation date** didn't match the other accounts
- it had **no description or notes**, unlike the legitimate accounts
- it ended up **locked out**, which points to repeated failed logons

Not confirmed in the room: who created the account (4720), the logon source IPs, and whether it was added to a privileged group (4732). These are the next things to check in a real investigation.

## Event ID cheat sheet

| ID   | Meaning                          |
|------|----------------------------------|
| 4624 | Successful logon                 |
| 4625 | Failed logon                     |
| 4720 | User account created             |
| 4732 | Member added to local group      |
| 4738 | User account changed             |
| 4740 | Account locked out               |

Logon types in 4624/4625: `2` interactive, `3` network (e.g. SMB), `10` RDP.

## Detection and response

**Detect**
- Alert on 4720 when there is no matching IAM ticket, or when it happens off-hours or comes from an unusual creator.
- Brute force: many 4625 events on one account in a short window. Password spraying: one source hitting many accounts.
- A burst of 4625 followed by 4624 on the same account means the attacker probably got in, so treat it as high priority.
- Run regular access reviews, where every account needs an owner and a description.

**Respond**
- **Disable** the account rather than deleting it, so the SID and evidence survive. Blocking password resets alone isn't enough.
- Export the Security log (.evtx) before it rolls over.
- Use 4720 to find out who created the account, then check whether that creator's account is compromised too.

**Prevent**
- Account lockout policy and MFA.
- Restrict who can create local accounts, and use LAPS for local admin passwords.
- Forward Security logs to a SIEM, with Account Logon, Account Management and Logon/Logoff auditing enabled.

## Lessons learned

- **4625 is the early signal** for password guessing. 4740 is the consequence, and 4624 right after a 4625 burst means success.
- An account is suspicious because of its **context** (creation date, missing description, creator, logon source), not its name.
- A rogue local account gives an attacker **persistence**, so it matters even without a privilege escalation.
- **Disable, don't delete**, so the evidence is still there for analysis.
- Event Viewer XML filters are enough for a quick triage on a single host without any scripting.
