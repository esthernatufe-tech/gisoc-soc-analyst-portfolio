# 03 Log and Packet Analysis

**My role (Team 5, Harborline Logistics):** log ingestion and field extraction in Splunk; correlation of failed and successful SSH logins; post-exploitation timeline (sudo/useradd); built the four-panel threat dashboard and a daily brute-force alert restricted to the corporate email domain; drafted methodology and findings in the group report.

**Key findings:** an external IP made 187 failed attempts before a successful login to `svc_backup`, followed by credential-file reads, a backdoor account and a payload download within 10 minutes; an internal host also brute-forced a database server.

**Individual analyses:** a manual review of 1,000 mixed Windows, Sysmon, firewall, IDS and web log events (no brute-force campaign, plus a data-quality finding), and a packet-level SMB incident analysis of a file-service server.

**Tools:** Splunk, Wireshark, Excel PivotTables.

| File | Type |
|---|---|
| Natufe-Esther_Log-and-Packet-Analysis_Personal-Report.pdf | Individual |
| Natufe-Esther_Security-Log-Investigation_Manual-Analysis.pdf | Individual |
| Natufe-Esther_Log-Analysis-Workbook.xlsx | Individual |
| Natufe-Esther_Network-Traffic-Analysis_November-File-Service-Incident.pdf | Individual |
| Team-5_Wireshark-PCAP-Analysis-Report.pdf | Team |
