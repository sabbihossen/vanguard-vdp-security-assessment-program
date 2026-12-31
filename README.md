# Vanguard VDP — External Security Assessment

**Author:** Sheikh Sabbir Hossain  
**Assessment type:** Public-surface reconnaissance and limited security review  
**Program:** Vanguard Vulnerability Disclosure Program (HackerOne)  
**Assessment period recorded in source report:** December 2026

> **Outcome:** No confirmed exploitable vulnerability was established from the activities and evidence documented in this assessment. This repository records a limited, evidence-led review—not a claim that the target is vulnerability-free.

## Overview

This portfolio project documents an authorized-scope review of publicly observable Vanguard web assets. It organizes the assessment into program-policy review, attack-surface identification, reconnaissance, vulnerability-assessment planning, limited offline validation, and reporting.

The source report records 4,343 unique subdomains and 1,110 live hosts. It identifies API-, login-, OAuth-, developer-, and portal-related hostnames as areas of potential interest. Hostname discovery alone does not establish that an asset is in scope or vulnerable; each asset and test method requires policy verification.

## Assessment summary

| Area | Recorded outcome |
|---|---|
| Program and policy review | Documented |
| Subdomain enumeration | 4,343 unique names recorded |
| Live-host verification | 1,110 hosts recorded |
| Public HTTP/TLS observations | Redirect, HSTS and TLS 1.2/1.3 observations documented |
| Public HTML review | Limited offline static checks documented |
| Dynamic authenticated testing | Not performed |
| Production exploitation | Not performed |
| Confirmed vulnerabilities | None established |

## Methodology

1. Review the public VDP policy and rules of engagement.
2. Identify the primary domain and classify discovered hostnames.
3. Normalize and review the collected subdomain dataset.
4. Record live-host and public-service observations.
5. Prepare a vulnerability-assessment matrix and evidence log.
6. Perform only the limited offline review described in the report.
7. Record validation status, limitations, and defensive recommendations.

## Repository structure

```text
.
├── README.md                 # Overview + complete visual evidence gallery
├── docs/                     # Detailed methodology and assessment notes
├── evidence/                 # Original screenshots extracted from the report
└── LICENSE
```

## Evidence gallery

The following screenshots are embedded directly in this README so reviewers can inspect the assessment evidence without opening separate documentation pages. Images are arranged in a compact two-column layout; open any image to view it at full size.

<table>
  <tr>
    <td width="50%" valign="top"><strong>01 · Live-host verification (PDF p. 25)</strong><br><a href="evidence/page-25.png"><img src="evidence/page-25.png" alt="Live host verification evidence, report page 25" width="100%"></a><br><sub>Recorded live-host count and selected hostnames.</sub></td>
    <td width="50%" valign="top"><strong>02 · Reconnaissance terminal output (PDF p. 26)</strong><br><a href="evidence/page-26.png"><img src="evidence/page-26.png" alt="Reconnaissance terminal output, report page 26" width="100%"></a><br><sub>Supporting terminal evidence for host discovery.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>03 · Attack-surface categories (PDF p. 30)</strong><br><a href="evidence/page-30.png"><img src="evidence/page-30.png" alt="Attack surface category analysis, report page 30" width="100%"></a><br><sub>Classification and category statistics.</sub></td>
    <td width="50%" valign="top"><strong>04 · Assessment methodology and evidence log (PDF p. 46)</strong><br><a href="evidence/page-46.png"><img src="evidence/page-46.png" alt="Assessment methodology and evidence log, report page 46" width="100%"></a><br><sub>Assessment preparation and recorded testing status.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>05 · Vulnerability assessment conclusion (PDF p. 48)</strong><br><a href="evidence/page-48.png"><img src="evidence/page-48.png" alt="Vulnerability assessment conclusion, report page 48" width="100%"></a><br><sub>Summary of assessment outcomes and limitations.</sub></td>
    <td width="50%" valign="top"><strong>06 · Static validation review (PDF p. 84)</strong><br><a href="evidence/page-84.png"><img src="evidence/page-84.png" alt="Static validation review, report page 84" width="100%"></a><br><sub>HTML form/input and potential XSS-pattern review.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>07 · Overall assessment outcome (PDF p. 90)</strong><br><a href="evidence/page-90.png"><img src="evidence/page-90.png" alt="Overall assessment outcome, report page 90" width="100%"></a><br><sub>Consolidated outcomes and scope of completed checks.</sub></td>
    <td width="50%" valign="top"><strong>08 · TLS certificate analysis (PDF p. 99)</strong><br><a href="evidence/page-99.png"><img src="evidence/page-99.png" alt="TLS certificate analysis, report page 99" width="100%"></a><br><sub>Observed certificate details and interpretation.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>09 · PoC and validation status (PDF p. 108)</strong><br><a href="evidence/page-108.png"><img src="evidence/page-108.png" alt="Proof of concept and validation status, report page 108" width="100%"></a><br><sub>Confirms no validated exploitable finding was established.</sub></td>
    <td width="50%" valign="top"><strong>10 · Environment and final conclusion (PDF p. 120)</strong><br><a href="evidence/page-120.png"><img src="evidence/page-120.png" alt="Environment and final conclusion, report page 120" width="100%"></a><br><sub>Tools/environment summary and final assessment conclusion.</sub></td>
  </tr>
</table>

## Key observations

- The report records HTTPS redirect behavior and HSTS presence.
- TLS 1.2 and TLS 1.3 support were observed in the recorded checks; the report does not claim a comprehensive TLS audit.
- A limited review of one downloaded public HTML document did not identify the tested secret-like patterns, forms/inputs, or selected XSS-related patterns.
- The report explicitly states that comprehensive JavaScript analysis, authenticated testing, dynamic injection testing, and production exploitation were not performed.

## Responsible testing

This repository is a sanitized portfolio presentation of the assessment record. It does not publish credentials, private user data, exploit payloads, or claims of unauthorized access. Do not test any third-party asset without explicit authorization and current scope confirmation. A discovered hostname is not automatically an authorized target.

## Author

**Sheikh Sabbir Hossain**  
Cybersecurity Researcher | Web & API Security | Vulnerability Assessment
