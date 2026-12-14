# Chapter 1: Initial Detection

[← Back to README](../README.md) · [Next: Threat Assessment →](02-threat-assessment.md)

---

The incident began with a Microsoft Defender alert in Windows Security.

```
Virus & threat protection status
Threats found. Start the recommended actions.

Trojan:Win32/Bearfoos.B!ml
(Active)

Action options:  (•) Quarantine   ( ) Remove   ( ) Allow on device
```

I had just run an **unofficial Office installer**. The first question was whether the detection was a real threat.

## Reading the name

Defender detection names follow a pattern: `Type:Platform/Family.Variant!Suffix`.

| Part | Here | Meaning |
|---|---|---|
| Type | `Trojan` | Malicious program pretending to be something else |
| Platform | `Win32` | Windows executable |
| Family | `Bearfoos` | A generic family name Microsoft uses for behaviour-based detections, commonly associated with **info-stealers** |
| Suffix | `!ml` | Flagged by Defender's **machine-learning** model, not an exact signature match |

The `!ml` suffix means it *could* be a false positive. Developer tools, freshly compiled programs and even legitimate updaters have been flagged as Bearfoos before. **Where the file came from matters more than the name.**

The checklist I worked through:

1. Open **Windows Security → Protection history** and look at the **file path**.
2. Crack, keygen, cheat, mod, unofficial installer, or a surprise download? **Assume it's real.**
3. A signed installer from a vendor you trust? A false positive is more likely.
4. Still unsure? Upload the file to **VirusTotal**. Lots of hits from major engines means it's real.

And the immediate advice: **leave Quarantine selected**, and **don't choose "Allow on device"**.

## A second error

A few minutes later, the installer itself threw this:

```
Setup
Unable to execute file:
C:\Users\<user>\AppData\Local\Temp\is-XXXXXXXXXX.tmp\MJ548\0000_Setup.exe

CreateProcess failed; code 225.
Operation did not complete successfully because the file contains
a virus or potentially unwanted software.
```

My first reaction was to look for a way to allow the installation. In hindsight, that is the wrong question to ask about a trojan alert.

## Why this second error mattered

This second error should have raised the severity, because it changed the picture:

- **`is-XXXX.tmp`** is the temp folder used by Inno Setup, a common installer framework.
- The installer wasn't installing Office. It was trying to launch **an embedded second-stage `.exe`** from a temp folder.
- **Code 225** is Windows' `ERROR_VIRUS_INFECTED`: Defender refused to let the file run.

A legitimate installer doesn't usually hide a second executable in a temp folder and run it. Repackaged "installers" for unofficial software do this all the time.

You *can* allow a file (Protection history → **Allow on device**, or a temporary folder exclusion), but only when the source is verified, and never for anything from a crack, keygen, torrent or "free full version" site. The real questions were what the software was and where it came from.

I ran the installer again anyway. Afterwards no new software appeared, which confirmed that the package was not a genuine Office installer.

---

## Review questions

1. The program was Microsoft Office, but it wasn't downloaded from Microsoft. What should that tell you about the "installer"?
2. I ran it and **no Office appeared**. Good news or bad news?
3. Defender's quick scan then said **"No current threats"**. Does that mean the PC is clean?

<details>
<summary><b>Answers</b></summary>

1. Microsoft doesn't ship Office as a third-party `.exe` that unpacks a hidden `0000_Setup.exe`. That's the signature of a **repackaged installer**, one of the most common ways info-stealers spread.
2. **Ambiguous at best.** Fake installers often run their payload silently and never install the advertised program. "Nothing installed" is consistent with "the malware ran and left."
3. **No.** A quick scan only checks common locations. An info-stealer can run once, grab browser passwords and cookies, and exit, leaving little to find. The right moves are a full scan, a **Microsoft Defender Offline scan**, and changing passwords from another device if there's any chance the file ran.

</details>

---

[← Back to README](../README.md) · [Next: Threat Assessment →](02-threat-assessment.md)
