# /home Alone (TryHackMe)

**Type:** Intro room on basic Linux commands
**Tools:** Linux shell
**Status:** Completed

> No flags or passwords in this writeup.

## Goal

Get comfortable in a Linux terminal: work out who and where you are, move around the filesystem, read basic system information, and find a flag hidden in a script that has to be run with `sh`.

## Walkthrough

1. Oriented myself with `whoami` and `pwd`.
2. Moved around the filesystem with `cd` and `ls`.
3. Checked running services with `systemctl`, disk usage with `df` and memory with `free`.
4. Found the script and ran it with `sh`, which revealed the flag.

No exploitation or privilege escalation: the room hands you a shell and everything runs as the given user. I didn't note the script's name or location, so they're left out here.

## Commands

```bash
# Who and where am I
whoami
pwd

# Filesystem navigation
ls -la
cd /path/to/dir
cd ..

# Services, disk, memory
systemctl list-units --type=service --state=running
df -h
free -h

# Run a script without the execute bit
sh script.sh
```

## Detection and response

In a real intrusion these commands are the **Discovery** phase after initial access (ATT&CK T1033, T1082, T1007, T1083), and running a script through a shell is T1059.004.

**Detect**
- A single `whoami` is noise. A **burst** of discovery commands from one session is the signal, especially from a service account (e.g. `www-data`) or an unusual SSH source.
- Log `execve` with auditd and ship it to a SIEM, so you can see who ran what and from which parent process.
- Alert on `sh`/`bash` running scripts from user-writable paths (`/tmp`, `/dev/shm`, `/home`).

**Prevent**
- Keep secrets out of scripts; use a secrets manager and scan repos (gitleaks, trufflehog).
- Restrict read access on scripts that hold anything sensitive (`chmod 700`).
- `noexec` on `/tmp` stops direct execution but **not** `sh script.sh`, so pair it with logging and AppArmor/SELinux.

## Lessons learned

- `whoami`, `pwd` and `ls` are the first things an attacker types after getting a shell. Same commands, different intent.
- `systemctl`, `df` and `free` tell you what the box is for and where to look next.
- `sh script.sh` runs a script even without `+x`, because the shell just reads the file. A missing execute bit is not a security control.
- Anything stored in a readable script, like the flag here, is readable by anyone with access to that file.
