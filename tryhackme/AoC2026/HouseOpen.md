# Open House (TryHackMe)

**Type:** Intro room on OSINT
**Tools:** Sherlock, WhatsMyName, exiftool
**Status:** Completed

> No flags or passwords in this writeup. Target-specific details (usernames, file names) weren't recorded, so they're left out.

## Goal

Learn what OSINT is and build a picture of a target from public sources only: find a username across many sites, pull metadata from a file, and link the pieces together.

## Walkthrough

1. **OSINT basics:** passive recon from public data, without touching the target's infrastructure. The difference from plain googling is method: collect systematically, verify, correlate.
2. **Username enumeration:** ran Sherlock and WhatsMyName against the target's handle. Each returns a list of sites where an account with that name exists. Coverage differs, so running both is worth it.
3. **Verify hits:** a matching username is not the same person. Confirmed accounts by matching photos, bios and cross-links between profiles.
4. **Metadata:** downloaded a file from a public profile and read it with exiftool: author, software, creation dates, camera model, sometimes GPS coordinates.
5. **Correlate:** username → accounts → file → metadata → new leads for the next search.

## Commands

```bash
# exiftool: all metadata, grouped by source
exiftool image.jpg
exiftool -a -G1 document.pdf

# Only the fields that usually matter
exiftool -Author -Creator -GPSPosition -CreateDate image.jpg

# Strip metadata before publishing
exiftool -all= image.jpg
```

## Detection and response

OSINT is passive, so the target usually never sees it (ATT&CK T1593 Search Open Websites, T1589 Gather Victim Identity Information). Defence is about shrinking what's out there and spotting what comes next.

**Detect**
- Follow-on activity is the signal: targeted phishing at people with public profiles, lookalike domain registrations, scraping of employee pages.
- Run OSINT on yourself: the same tools on executives' handles, plus breach and typosquat monitoring.

**Reduce exposure**
- Strip metadata as part of the publishing process (DLP rule or `exiftool -all=`), disable geotagging on company devices.
- Neutral Author/Company fields in Office templates.
- Social media guidance: separate personal and work handles, minimal personal detail in bios.

## Lessons learned

- A reused username is the thread that ties identities together across sites.
- File metadata can leak more than the content: real names, devices, locations, working hours.
- Tool output is a list of hypotheses. Every hit needs cross-verification before it counts.
- Individually harmless facts become a profile once correlated. That profile is what targeted phishing is built on.
- The cheapest defence is boring: strip metadata and don't reuse handles.
