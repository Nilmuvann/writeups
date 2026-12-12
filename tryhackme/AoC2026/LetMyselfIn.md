# Let Myself In (TryHackMe)

**Type:** Intro room on SQL injection and authentication bypass
**Tools:** Browser, curl
**Status:** Completed

> No flags or passwords in this writeup. The exact payload form and the name of the vulnerable field were not recorded, so they are marked as **assumed**.

## Goal

Bypass a web app's login form using SQL injection and read the flag shown after authenticating.

## What happened

The login form (username + password) built its SQL query by concatenating user input, roughly:

```sql
SELECT * FROM users WHERE username = '$user' AND password = '$pass';
```

A single quote in the username field changes the meaning of the query instead of being treated as data. The fix in the exploit is to close the quote, add an always-true condition, and comment out the password check.

**Assumed payload** in the username field (password left as anything):

```sql
' OR 1=1-- -
```

The query becomes:

```sql
SELECT * FROM users WHERE username = '' OR 1=1-- -' AND password = '...';
```

`1=1` is always true, `-- -` comments out the password check, so the database returns every row. The app logs in as the first returned user (often the admin), and the flag was visible on the page inside.

## Detection and response

**Detect:** app/WAF logs showing SQL metacharacters or keywords (`'`, `--`, `OR 1=1`, `UNION`) in login fields; database errors (HTTP 500, SQL messages) triggered by form input; a successful login without a valid password, or an admin login from an unusual source.

**Prevent:**

- Parameterized queries / prepared statements. The single most important control: input is never part of the SQL.
- Verify a password hash separately and require exactly one matching row, never "the first row returned".
- Least-privilege database account and server-side input validation.
- WAF as a secondary layer; MFA to limit the impact of a bypassed login.

## Lessons learned

- Authentication is only as strong as the query that checks it. A login SQLi is both a web bug and an identity (IAM) failure.
- `' OR 1=1` on its own often is not enough. What makes it work is closing the quote and commenting out the rest of the query (`-- -`, `#`).
- An app that logs in "the first row returned" hands the attacker an admin session for free.
- Prepared statements make this whole class of bug go away. Filtering quotes is a weaker, bypassable patch.
