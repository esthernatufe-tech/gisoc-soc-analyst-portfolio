# 01 Phishing Email Analysis
Investigation of a spear-phishing email impersonating a freight vendor against NorthGate Supply Co. (fictional).

**My role (Team 4):** defined the scope and objectives; analysed domain and IP infrastructure (DNS propagation, MX/SPF/DMARC, AbuseIPDB); designed the methodology workflow and incident timeline graphics for the stakeholder presentation.

**Key findings:** the lookalike sender domain (`frieght` vs `freight`) and reply-to domain had no DNS records; SPF and DMARC both failed; both IPs fell in RFC 5737 documentation ranges, so public abuse data was illustrative, not proof of a campaign.

**Tools:** MXToolbox, DNS Checker, AbuseIPDB, VirusTotal, SpamAssassin, CyberChef, Browserling.

| File | Type |
|---|---|
| Natufe-Esther_Phishing-Email-Analysis_Personal-Report.pdf | Individual |
| Team-4_Phishing-Email-Analysis.pdf | Team |
