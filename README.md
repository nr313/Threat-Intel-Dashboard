# THREATINTEL — AI-Powered Threat Intelligence Dashboard

A browser-based threat intelligence dashboard that uses Claude AI to investigate IPs, domains, URLs, file hashes, and email addresses — returning a full threat intelligence report with verdict, score, findings, and recommended actions.

## Features

- **5 IOC types** — IP Address, Domain, URL, File Hash (MD5/SHA256), Email Address
- **Threat scoring** — 0–100 threat score with verdict (Malicious / Suspicious / Clean / Unknown)
- **Intelligence findings** — Severity-ranked findings with specific threat context
- **Threat categorization** — Tags like C2 Server, Tor Exit Node, Phishing, Ransomware, Spam Source
- **Contextual metadata** — ASN, country, ISP, registrar, first/last seen, file type, and more
- **Actionable recommendations** — Specific steps based on the threat verdict
- **Search history** — Quick re-investigation of recent IOCs with color-coded verdicts
- **Zero dependencies** — Single HTML file, runs in any browser

## IOC Types Supported

| Type | Examples |
|------|---------|
| IP Address | Known C2 servers, Tor exit nodes, scanner IPs |
| Domain | Phishing domains, malware distribution sites, typosquats |
| URL | Phishing links, malware download URLs, C2 endpoints |
| File Hash | MD5/SHA256 hashes of suspicious executables or documents |
| Email Address | Phishing senders, BEC actors, spam sources |

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/threat-intel-dashboard.git
cd threat-intel-dashboard
```

### 2. Get an Anthropic API key
Sign up at [console.anthropic.com](https://console.anthropic.com) and create a free API key.

### 3. Open in browser
```bash
open threat-intel.html
```
Or just double-click the file — no server required.

### 4. Investigate an IOC
1. Enter your API key
2. Select the IOC type
3. Enter the indicator (or click a quick example)
4. Press **Enter** or click **Investigate**

## Example Output

For a known Tor exit node IP `185.220.101.47`:

```
Verdict:       MALICIOUS
Threat Score:  94/100

Summary: 185.220.101.47 is a known Tor exit node associated with anonymous
         attack traffic. This IP has been observed in multiple brute force
         campaigns and credential stuffing attacks globally.

Info:
  ASN          AS204976 — Censys
  Country      Germany
  ISP          Frantech Solutions
  First Seen   2019-03-12
  Categories   Tor Exit Node, Brute Force Source, Credential Stuffing

Findings:
  [CRITICAL] Known Tor Exit Node — Identified in Tor relay database
  [HIGH]     SSH Brute Force Activity — Observed targeting port 22
  [HIGH]     Credential Stuffing — Linked to login attack campaigns
  [MEDIUM]   Anonymization Service — Used to mask attacker identity

Recommendations:
  → Block this IP at the perimeter firewall immediately
  → Review auth logs for any successful logins from this IP
  → Enable geo-blocking for Tor exit node ranges
  → Alert SOC team for investigation
```

## How It Works

1. User selects IOC type and enters the indicator
2. The app sends the IOC to Claude AI via the Anthropic API
3. Claude analyzes it against known threat intelligence patterns
4. Results are rendered as a structured threat intelligence report

## Real-World Context

SOC analysts use threat intelligence platforms like VirusTotal, AbuseIPDB, Shodan, and IBM X-Force every day to investigate suspicious indicators. This tool replicates that workflow using AI — making it a strong portfolio piece for SOC analyst and threat intelligence roles.

## Technologies

- Vanilla HTML / CSS / JavaScript (zero dependencies)
- [Anthropic Claude API](https://docs.anthropic.com) — `claude-sonnet-4-20250514`
- Azeret Mono + Inter fonts (Google Fonts)

## Learning Concepts

This project demonstrates practical knowledge of:
- Threat intelligence analysis and IOC investigation
- IP reputation and geolocation analysis
- Domain and URL threat assessment
- File hash analysis and malware identification
- Email threat intelligence
- Tor exit node and C2 infrastructure identification
- SOC analyst workflows and threat hunting
- OSINT (Open Source Intelligence) techniques

## License

MIT
