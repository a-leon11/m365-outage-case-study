# Malware or Outage? Diagnosing Microsoft 365 Error 0-2015 (2250)

### A troubleshooting case study: a real trojan, a misattributed install failure, and a Microsoft 365 service outage

This is a documented incident from my own Windows laptop. After removing a trojan that
came with an unofficial Office installer, every official Microsoft 365 installer failed
with error `0-2015 (2250)`. I assumed the malware had damaged the system and spent several
hours investigating the PC. The actual cause was a Microsoft 365 service outage on the same
day.

The case study records every alert, hypothesis, PowerShell command and result, including
the wrong turns. Each chapter ends with review questions, so it can be read as a
troubleshooting exercise.

If you are here because of **Microsoft 365 error `0-2015 (2250)`**, go to the
[toolkit](#toolkit).

---

## Summary

| | |
|---|---|
| **Symptom 1** | Microsoft Defender flagged `Trojan:Win32/Bearfoos.B!ml` from an unofficial Office installer bundled with an activator. The detection had been set to *allowed*. |
| **Response** | Threat removed, system swept for persistence (startup folders, app data and temp folders, installed apps, running processes). Nothing persistent found. |
| **Symptom 2** | Every official Office installer (web and Microsoft Store) failed with `0-2015 (2250)`. |
| **Initial hypothesis** | Damage left by the trojan or activator: hosts file, firewall rules, proxy, routes, TLS settings. |
| **Evidence** | Installer logs showed an HTTP timeout (`0x80072ee2`) to one Microsoft server, `mrodevicemgr.officeapps.live.com`. The failure reproduced on a second network and in Chrome. Every local cause was ruled out. |
| **Workaround** | The **Office Deployment Tool** reads the build list from the Office CDN instead of the failing service, and installed Microsoft 365 successfully. |
| **Root cause** | A worldwide Microsoft 365 connectivity outage that day (incident **EX1550543**). The trojan and the install failure were unrelated. |
| **Main lesson** | Check the provider's service status and read the installer logs before investigating the local machine. |

---

## Chapters

| # | Chapter | Covers |
|---|---|---|
| 1 | [Initial Detection](chapters/01-initial-detection.md) | Reading a Defender detection name, and what an embedded second-stage installer indicates |
| 2 | [Threat Assessment](chapters/02-threat-assessment.md) | Identifying the source, and why an *allowed* detection means treating the PC as compromised |
| 3 | [Remediation and System Sweep](chapters/03-remediation-and-sweep.md) | Checking persistence locations, and verifying a suspicious process before killing it |
| 4 | [Installation Failure](chapters/04-installation-failure.md) | Error `0-2015 (2250)` and the standard fixes that did not work |
| 5 | [Log Analysis](chapters/05-log-analysis.md) | Finding and decoding the Click-to-Run logs that name the failing server |
| 6 | [Network Diagnostics](chapters/06-network-diagnostics.md) | DNS, TCP, IPv4 vs IPv6, proxy, firewall, routes, TLS and a PowerShell 5.1 pitfall |
| 7 | [Workaround: Office Deployment Tool](chapters/07-office-deployment-tool.md) | Installing through a different service path |
| 8 | [Root Cause and Lessons Learned](chapters/08-root-cause.md) | The outage, confirmation bias, and the order I should have worked in |

---

## Lessons learned

1. **`!ml` in a Defender detection name means a machine-learning detection.** It can be a false positive, but a detection on an unofficial installer rarely is.
2. **Do not choose "Allow on device" for a file you cannot verify.** It turns a blocked threat into one that may have run.
3. **If a threat may have run, change passwords from a different device.** Info-stealers collect saved passwords and session cookies.
4. **A random-named `.exe` in `%TEMP%` is not automatically malware.** The Microsoft Store runs installers under random names. Check the digital signature first.
5. **Correlation is not causation.** A security incident followed by a failure looked like one problem. It was two.
6. **Generic error codes hide specific ones.** `0-2015 (2250)` said nothing; the log showed `HttpTransportError 0x80072ee2` against one host.
7. **Office writes detailed logs to `%TEMP%`.** Read them before trying fixes.
8. **Change one variable at a time:** network, IP version, raw TCP vs a real HTTPS request, PowerShell vs a browser.
9. **Windows PowerShell 5.1 does not use TLS 1.2 by default,** so a test can report a failure that is not real.
10. **Check the provider's status page first.** It would have resolved the install problem in minutes.

---

## Toolkit

| File | What it does |
|---|---|
| [`scripts/Get-C2RLogErrors.ps1`](scripts/Get-C2RLogErrors.ps1) | Reads the Office installer logs in `%TEMP%` and reports which server or step failed and why. **Read-only.** |
| [`scripts/Test-OfficeConnectivity.ps1`](scripts/Test-OfficeConnectivity.ps1) | Tests the Office endpoints (DNS, TCP over IPv4 and IPv6, a real HTTPS request) and common local causes: hosts file, WinHTTP proxy, firewall block rules, routes, TLS overrides. **Read-only.** |
| [`scripts/session-commands.ps1`](scripts/session-commands.ps1) | Every PowerShell command from the investigation, in order, with comments and results. |
| [`odt/configuration.xml`](odt/configuration.xml) | The Office Deployment Tool configuration that installed Microsoft 365. |

**Recommended order for `0-2015 (2250)`:**

1. Check [Microsoft 365 Status](https://status.cloud.microsoft) or Downdetector.
2. Run `powershell -ExecutionPolicy Bypass -File .\scripts\Get-C2RLogErrors.ps1`.
3. If it reports a network timeout to `mrodevicemgr.officeapps.live.com`, wait for the service to recover or install with the Office Deployment Tool ([Chapter 7](chapters/07-office-deployment-tool.md)).

---

## Privacy

Usernames, computer names, machine and session IDs, identifying IP addresses, accounts,
school, ISP and personal applications are removed or replaced with placeholders such as
`<user>` and `DESKTOP-XXXXXXX`. The name of the unofficial release is left out on purpose.

## Disclaimer

This covers one machine on one day. Your failure may have a different cause, and the logs
will show which. Read any script before running it. Both diagnostic scripts only read
settings and change nothing.

## License

[MIT](LICENSE)
