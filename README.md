# Vulnerability Assessment Lab

Finding, prioritising, fixing and **proving the fix** for vulnerabilities in a home lab, the way a vulnerability management team would.

> **Status:** in progress. Sections are filled in as each assessment is completed.

## What this project demonstrates

- Scoping an assessment and staying inside it
- Asset discovery and port/service enumeration with **Nmap**
- Authenticated and unauthenticated scanning with **Nessus Essentials**
- Prioritising findings by real-world risk (**CVSS**, **EPSS** and the **CISA Known Exploited Vulnerabilities** catalogue), not just severity labels
- Remediating findings, then **rescanning to verify** they are fixed
- Writing a report for two audiences: a one-page executive summary and detailed technical findings

## Lab environment

| Target | Purpose |
| --- | --- |
| Windows evaluation VM (unpatched) | Missing patches, weak configuration |
| Ubuntu server VM | Exposed services, outdated packages |
| Metasploitable 2 | Deliberately vulnerable Linux target |
| Home network devices (discovery only) | Asset inventory, exposed admin pages, default credentials |

All targets are systems I own. No scanning of third-party or work networks.

## Methodology

1. **Scope:** define targets and rules of engagement
2. **Discover:** Nmap host discovery and service enumeration
3. **Scan:** Nessus basic network scan, then credentialed scan
4. **Prioritise:** rank by exploitability and impact (CVSS + EPSS + KEV)
5. **Remediate:** patch, reconfigure or mitigate
6. **Verify:** rescan and compare before and after
7. **Report:** executive summary + technical findings

## Deliverables

- [ ] Scope and rules of engagement (`docs/scope.md`)
- [ ] Nmap discovery results (`scans/`)
- [ ] Initial Nessus scan summary (`scans/`)
- [ ] Prioritised findings table
- [ ] Remediation log
- [ ] Verification rescan showing fixed findings
- [ ] Final report (`reports/`)

## Repository layout

```
docs/          scope, methodology, remediation notes
scans/         sanitised Nmap and Nessus exports
reports/       assessment reports
screenshots/   before and after evidence
```

## Tools

Nmap, Nessus Essentials, Proxmox/VirtualBox, Linux, Windows
