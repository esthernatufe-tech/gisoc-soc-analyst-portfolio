# 06 DFIR: Digital Forensics and Incident Response
Team 5 investigations from the GiSOC program. All scenarios are training exercises.

**My role:** I wrote the findings sections across all four reports: the evidence analysis, reasoning, file paths, commands and supporting screenshots for each question. Teammates are credited on each report's cover page.

| Report | Evidence | Key findings | Tools |
|---|---|---|---|
| Tasks 1-2 | Memory dump and Windows 10 disk image | PowerShell mounting a WebDAV share and running a DLL via rundll32 (T1218.011, StrelaStealer); hidden documents and Tor use on a workstation | Volatility, FTK Imager, Registry Explorer |
| Task 3 | Linux laptop image | Log4Shell research, Base64-encoded Powercat reverse shell, captures from a victim machine | Autopsy, PowerShell |
| Tasks 4-5 | Disk image, memory, web logs | Macro document from a fake giveaway; DVWA server compromised with attacker accounts added | oledump, Apache log analysis |
| Final 1-2 | Windows triage collections | WinRAR CVE-2023-38831 breach with log clearing and persistence; trojanized SysInternals installing a fake service | KAPE, event logs |

Evidence images and malware samples are not included.
