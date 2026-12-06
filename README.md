# Clue Hunting With VirusTotal

A plain-English look at checking suspicious files, hashes, links, domains, and IPs through VirusTotal—spotting useful clues fast and avoiding easy traps.

## Core Habits & What to Watch For
- **Protect sensitive data:** Paid users can download files uploaded to VirusTotal, so never upload anything that might contain private or sensitive information.
- **Check links & domains safely:** Paste suspicious links or domains into VirusTotal instead of opening shady URLs directly in your browser, and check where links lead or redirect.
- **Read tabs for context:**
  - **Detection & tags:** See vendor flags, names, and tags like macros or obfuscation.
  - **Details & history:** Check basic properties and submission dates to tell wide campaigns apart from targeted files.
  - **Relations:** See linked URLs, domains, IPs, or connected files (remember newer malware can behave differently across setups).
  - **Behavior:** Look at network calls, DNS lookups, file/registry edits, or spawned processes (older reports still help if C2 is offline).
  - **Community:** Read notes shared by other analysts.
- **Don't fall for scan traps:**
  - **Old results:** Attackers may scan a clean link first and swap in something bad later—hit **Reanalyse** for a fresh check.
  - **False alarms:** A few red flags don't always mean malware (like installers showing ads or rule-based adware labels on tools like WinRAR).

## Findings From the Lab
- **Creation date (`415ba65e21e8de9196462b10dd17ab81d75b3e315759ecced5ea8f5812000c1b`):** `2020-08-20`
- **Contacted URLs count:** `14`
- **Compilation timestamp (`6c745b8c701574b32cce2cdec63de7e669127cc0aa6afa654165ebd46c4252b4`):** `2022-07-17 22:57:46 UTC`
- **Sophos category for `google.com`:** `Search Engines`
- **File name for hash `349d13ca99ab03869548d75b99e5a1d0`:** `1word.doc`
- **Forcepoint ThreatSeeker category for `letsdefend.io`:** `information technology`
- **First Submission date for MD5 `b92021ca10aed3046fc3be5ac1c2a094`:** `2019-09-16`

## Disclaimer
Created for educational and hands-on security practice in a simulated environment.
```