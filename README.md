# week-4-Networkwalks-internship.-Mediroza-Hospital-BlackBox-VAPT
# 🛡️ Black-Box Penetration Testing & Vulnerability Assessment — Mediroza General Hospital

[![Assessment Type](https://img.shields.io/badge/Assessment-Black--Box%20VAPT-critical)](#)
[![Methodology](https://img.shields.io/badge/Framework-OWASP%20WSTG%20%7C%20PTES-blue)](#)
[![Findings](https://img.shields.io/badge/Findings-2%20Critical%20%7C%201%20High%20%7C%201%20Medium%20%7C%201%20Low-orange)](#)

## 📌 Executive Overview
This repository presents the complete Vulnerability Assessment and Penetration Testing (VAPT) deliverables for **Mediroza General Hospital** (`https://medirozahospital.com`). Executed over a 5-day black-box engagement under strict Rules of Engagement (RoE), the assessment simulated a real-world external attacker with zero prior credentials.

By chaining **SQL Injection**, **offline PDF cryptanalysis**, and **metadata forensics**, the engagement progressed from unauthenticated perimeter reconnaissance to full administrative exposure of patient pathology reports, employee Personally Identifiable Information (PII), payroll records, and corporate shareholder equity data.

---

## 🔗 End-to-End Attack Chain (Milestones M1 – M4)

```text
[Reconnaissance & Fingerprinting]
  │  Identified Mediroza CMS 1.4.2 (PHP/LiteSpeed) & /patient/login.php
  ▼
[M1: Initial Access — SQL Injection]
  │  Bypassed Patient Portal authentication via SQLi to access & download 3 encrypted PDF reports
  ▼
[M2: Data Extraction — Cryptographic Password Auditing]
  │  Extracted PDF hashes & cracked weak passwords (Networkwalks Cracker + Kali rockyou.txt)
  ▼
[M3: Privilege & Data Pivot — Metadata Forensics & Exposed SQL Backup]
  │  ExifTool revealed internal user (j.malik) & comment: "DB backup moved to /old"
  │  Accessed /old/mediroza_db_backup_2019.sql exposing 30 staff salaries/PII & 10 shareholders
  ▼
[M4: Executive & Technical VAPT Reporting]
     Documented CVSS v3.1 risk ratings, sanitized PoCs, and prioritized remediation roadmap
```

---

## 📊 Vulnerability Summary Matrix

| ID | Vulnerability Title | Milestone | Severity | CVSS v3.1 |
| :--- | :--- | :---: | :---: | :---: |
| **VULN-01** | Authentication Bypass via SQL Injection in Patient Portal | **M1** | **Critical** | `9.8` |
| **VULN-02** | Unauthenticated Exposure of Internal HR & Shareholder SQL Backup | **M3** | **Critical** | `9.8` |
| **VULN-03** | Weak Password Protection on Encrypted Patient Pathology Reports | **M2** | **High** | `7.5` |
| **VULN-04** | Internal Backup Path & Staff Username Disclosure via PDF Metadata | **M3** | **Medium** | `5.3` |
| **VULN-05** | CMS Version & Technology Stack Disclosure in HTML Source | **Recon** | **Low** | `3.7` |

---

## 📂 Repository Structure

```text
Mediroza-Hospital-BlackBox-VAPT/
├── README.md
├── reports/
│   └── Mediroza_General_Hospital_VAPT_Report.md
├── evidence/
│   ├── m1_sqli_patient_portal_bypass.png
│   ├── m2_pdf_hash_cracking_poc.png
│   ├── m3_exiftool_metadata_leak.png
│   └── m3_sql_backup_salaries_shareholders.png
└── wordlists/
    └── custom_hospital_wordlist.txt
```

## ⚠️ Responsible Disclosure & Privacy Notice
All testing activities were conducted strictly within written authorization and agreed scope boundaries. Sensitive PII/PHI (National IDs, phone numbers, and medical values) within this repository have been redacted in accordance with responsible disclosure standards.
