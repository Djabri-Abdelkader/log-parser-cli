# 🔍 Log Parser & Threat Indicator CLI

![Status](https://img.shields.io/badge/status-in_progress-yellow)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![APIs](https://img.shields.io/badge/threat_intel-AbuseIPDB%20%7C%20VirusTotal%20%7C%20OTX-orange)

## 📌 Description

A Python command-line tool that ingests raw security logs from multiple sources — Windows Event XML, Linux syslog, and Zeek `conn.log` — extracts Indicators of Compromise (IOCs), enriches them against free threat intelligence APIs (AbuseIPDB, VirusTotal free tier, AlienVault OTX), and produces a structured, human-readable threat report. Built for detection engineers and analysts who need to rapidly triage log evidence without a full SIEM. Designed to be composable: pipe it into other tools or use its JSON output programmatically.

---

## 🏗️ Architecture

<!-- REPLACE with your draw.io export PNG -->
```
[architecture.png goes here — export from draw.io and commit to /docs/]
```
> **Draw.io file:** [`/docs/architecture.drawio`](./docs/architecture.drawio)

**Data flow:**
```
Raw logs → Parser → IOC Extractor → Threat Intel Enricher → Report Generator → Output
```

---

## 🧰 Tech Stack

| Layer | Tool | Purpose |
|---|---|---|
| Language | `Python 3.10+` | Core implementation |
| CLI | `argparse` / `click` | Command-line interface |
| Log Parsing | `xml.etree`, `re` | Windows XML + syslog + Zeek |
| IOC Extraction | Custom regex engine | IPs, domains, hashes, URLs |
| Threat Intel | `AbuseIPDB`, `VirusTotal`, `OTX` | IOC enrichment |
| Output | `rich` (terminal) + `JSON` | Structured report |

---

## ⚙️ Installation

```bash
# 1. Clone
git clone https://github.com/USERNAME/log-parser-cli.git
cd log-parser-cli

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set API keys
cp .env.example .env
# Edit .env with your AbuseIPDB / VT / OTX keys (all free tier)
```

---

## 🚀 Usage Examples

### Parse a Windows Event log file
```bash
python logparser.py parse --source windows --file security.evtx
```

### Parse Zeek conn.log and enrich IPs
```bash
python logparser.py parse --source zeek --file conn.log --enrich
```

### Parse syslog and output JSON report
```bash
python logparser.py parse --source syslog --file /var/log/auth.log --output json > report.json
```

### Sample Output (terminal)
```
═══════════════════════════════════════════
  THREAT REPORT — 2025-01-15 14:32:01
═══════════════════════════════════════════
  IOCs Found: 3 IPs, 1 domain, 0 hashes

  [HIGH]  185.220.101.45
          AbuseIPDB Score: 98/100
          Country: RU | ISP: Tor Exit Node
          Seen in: 847 reports

  [MED]   malicious-domain.xyz
          VT Detections: 12/72 engines
          Category: C2, Phishing

  [LOW]   10.0.0.55
          Private IP — no enrichment
═══════════════════════════════════════════
```

---

## 📖 What I Learned

<!-- ADD entries as you progress — one bullet per discovery, dated -->

### Parsing
- [ ] *[DATE]* — Windows Event XML structure and how event IDs map to security actions
- [ ] *[DATE]* — Why Zeek's conn.log is more useful than raw pcap for threat hunting

### IOC Extraction
- [ ] *[DATE]* — Regex patterns that catch IPs without matching version numbers (1.2.3.4 vs false positives)
- [ ] *[DATE]* — How to extract domains from User-Agent strings in Zeek HTTP logs

### Threat Intel APIs
- [ ] *[DATE]* — AbuseIPDB rate limits on free tier and how to cache responses
- [ ] *[DATE]* — OTX pulse structure and how to query indicators

### Python Engineering
- [ ] *[DATE]* — Why `argparse` vs `click` for CLI tools — tradeoffs
- [ ] *[DATE]* — How to structure a Python project for `pip install` publishability

---

## 📋 Project Progress

> Tracked via [GitHub Issues](https://github.com/USERNAME/log-parser-cli/issues)

| Milestone | Status |
|---|---|
| Project structure + CLI skeleton | ⬜ |
| Windows Event XML parser | ⬜ |
| Syslog parser | ⬜ |
| Zeek conn.log parser | ⬜ |
| IOC regex extractor | ⬜ |
| AbuseIPDB enrichment | ⬜ |
| VirusTotal enrichment | ⬜ |
| OTX enrichment | ⬜ |
| Rich terminal report output | ⬜ |
| JSON output mode | ⬜ |
| Published to PyPI / installable | ⬜ |

---

## 📁 Repo Structure

```
log-parser-cli/
├── logparser/
│   ├── __init__.py
│   ├── cli.py                   # Entry point
│   ├── parsers/
│   │   ├── windows.py           # Windows Event XML
│   │   ├── syslog.py            # Linux syslog / auth.log
│   │   └── zeek.py              # Zeek conn.log / http.log
│   ├── extractors/
│   │   └── ioc.py               # IP, domain, hash, URL extraction
│   ├── enrichers/
│   │   ├── abuseipdb.py
│   │   ├── virustotal.py
│   │   └── otx.py
│   └── reporters/
│       ├── terminal.py          # Rich output
│       └── json_report.py
├── tests/
│   └── sample_logs/             # Test fixtures (real log samples)
├── docs/
│   ├── architecture.drawio
│   └── architecture.png
├── .env.example
├── requirements.txt
└── README.md
```

---

## 🔗 Related Projects

- [Home SOC Lab](https://github.com/Djabri-Abdelkader/home-soc-lab) — source of the logs this tool parses
- [SOC Triage Agent](https://github.com/Djabri-Abdelkader/soc-triage-agent) — uses this tool's output as input