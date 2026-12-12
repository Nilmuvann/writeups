# Behind Every Door (TryHackMe)

**Type:** Intro room on directory brute forcing
**Tools:** Gobuster, browser / curl
**Status:** Completed

> No flags or passwords in this writeup.

## Goal

Find hidden directories and files on a web server with a dictionary attack, then use what is exposed to get admin access.

## Recon

Gobuster takes each word from a wordlist, requests it as a URL path and reports anything that is not a `404`.

```bash
# Hidden directories and files
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt

# Same, plus files with the .env extension
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt -x env
```

| Flag | Meaning |
|------|---------|
| `dir` | Directory/file enumeration mode |
| `-u` | Target URL |
| `-w` | Wordlist of names to try |
| `-x` | Also try each name with these extensions |

The second scan found an environment config file in the web root (assumed to be `config.env`).

## Foothold

The `.env` file was served as plain text and contained admin credentials (redacted). Logging in with them gave admin access and the flag. No privilege escalation step: the misconfiguration handed over the admin account directly.

```bash
curl http://TARGET_IP/config.env
```

## Detection and response

**Detect:** bursts of hundreds of requests from one IP, mostly `404`; default `gobuster/x.x` User-Agent (weak signal, easy to change); any request to `/.env`, `/.git/`, `*.bak`, especially with a `200`; an admin login from an IP that was just enumerating directories.

**Prevent:** no secrets in the web root (config outside it, secrets in a vault or environment variables); deny rules for dotfiles and backup/config extensions; rate limiting and WAF rules against enumeration (e.g. fail2ban); MFA and IP restriction on admin panels; rotate every secret from an exposed file.

## Lessons learned

- Hidden is not protected: an unlinked file is still reachable by anyone who guesses its name.
- `-x` matters. Without extensions Gobuster only finds bare names, and the juicy findings are files: `.env`, `.bak`, `.old`, `.zip`.
- The wordlist defines the scope. Anything not on the list stays invisible, so pick the list for the target.
- One exposed config file can skip the whole attack chain straight to admin.
