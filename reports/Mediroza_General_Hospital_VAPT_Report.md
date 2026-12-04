# VULNERABILITY ASSESSMENT & PENETRATION TESTING (VAPT) REPORT

**Client:** Mediroza General Hospital  
**Target Infrastructure:** `https://medirozahospital.com`  
**Engagement Type:** Full Black-Box Web Application Penetration Test  
**Lead Security Assessor:** Sarhan Khan  
**Report Date:** December 4, 2026  
**Document Classification:** CONFIDENTIAL — AUTHORISED PERSONNEL ONLY  

---

## 1. Executive Summary

### 1.1 Engagement Overview
Mediroza General Hospital commissioned an independent, black-box Vulnerability Assessment and Penetration Testing (VAPT) engagement against its public web infrastructure (`https://medirozahospital.com`). The objective was to identify exploitable vulnerabilities, demonstrate real-world business impact across four defined engagement milestones (**M1–M4**), and deliver actionable remediation guidance.

### 1.2 Overall Risk Rating: **CRITICAL**
The target web application presents a **Critical** overall security risk. During the 5-day assessment, an unauthenticated attacker pathway was successfully executed from perimeter entry to complete backend database compromise:
1. **Initial Access (M1):** SQL Injection in the Patient Portal authentication mechanism (`/patient/login.php`) allowed complete login bypass and unauthorized retrieval of three confidential patient pathology reports.
2. **Cryptographic Extraction (M2):** Offline password auditing against the downloaded PDF files using both web-based hash cracking utilities and Kali Linux wordlists (`rockyou.txt`) recovered the document passwords.
3. **Database Compromise (M3):** Metadata forensics (`ExifTool`) on the unlocked PDFs uncovered an IT administrator username (`j.malik`) and a developer comment pointing to `/old`, where an unauthenticated SQL backup (`mediroza_db_backup_2019.sql`) exposed full employee payroll data, South African National IDs, and corporate shareholder equity records.

### 1.3 Findings Distribution

| Severity | Count | Primary Business & Regulatory Impact |
| :--- | :---: | :--- |
| **Critical** | 2 | Full authentication bypass on patient portal; unauthenticated exposure of 30 staff PII/salary records and 10 shareholder equity records (POPIA/GDPR violation). |
| **High** | 1 | Offline compromise of password-protected patient pathology lab reports (Protected Health Information / PHI). |
| **Medium** | 1 | Leakage of internal staff usernames and legacy migration paths enabling targeted lateral movement. |
| **Low** | 1 | Exact CMS version disclosure (`Mediroza CMS 1.4.2`) facilitating targeted exploit research. |

---

## 2. Scope, Rules of Engagement & Milestone Alignment

### 2.1 Scope & Constraints
* **Target Domain:** `https://medirozahospital.com` (strictly limited to authorized web infrastructure).
* **Prohibited Activities:** Social engineering, Denial-of-Service (DoS) / flooding attacks, and out-of-scope testing.
* **Testing Approach:** Zero-knowledge Black-Box methodology aligned with **OWASP WSTG v4.2** and **PTES**, scored using **CVSS v3.1**.

### 2.2 Project Milestones Execution Summary

| Milestone | Objective | Execution Summary |
| :--- | :--- | :--- |
| **M1: Initial Access** | Retrieve 3 confidential patient PDF lab reports | Exploited SQL Injection on `/patient/login.php` to bypass authentication and download `patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`. |
| **M2: Data Extraction** | Crack encryption on all 3 retrieved PDF files | Extracted `$pdf$` cryptographic hashes; cracked Reports 1 & 2 via Networkwalks Hash Cracker and Report 3 via Kali Linux `rockyou.txt` dictionary attack. |
| **M3: Attack & Pivot** | Locate staff salaries and shareholder details | Extracted PDF metadata with `ExifTool` to uncover `/old`, retrieving `mediroza_db_backup_2019.sql` containing complete `staff` and `shareholders` tables. |
| **M4: Pentest Report** | Deliver professional client VAPT report | Compiled technical findings, CVSS v3.1 metrics, redacted Proof-of-Concept evidence, and prioritized remediation roadmap. |

---

## 3. Detailed Technical Findings

---

### [VULN-01] Authentication Bypass via SQL Injection in Patient Portal (Milestone M1)

| Attribute | Detail |
| :--- | :--- |
| **Severity** | **Critical** |
| **CVSS v3.1 Score** | **9.8** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) |
| **Affected Endpoint** | `https://medirozahospital.com/patient/login.php` |
| **CWE Classification** | CWE-89: Improper Neutralization of Special Elements used in an SQL Command |

#### Description
The Patient Portal login endpoint (`/patient/login.php`) concatenates user-supplied input directly into backend SQL authentication queries without parameterized statements or input sanitization. An unauthenticated attacker can inject boolean-based SQL payloads to bypass authentication controls entirely and access authenticated patient sessions.

#### Steps to Reproduce (Proof of Concept)
1. Navigate to the Patient Portal login page at `https://medirozahospital.com/patient/login.php`.
2. Submit an authentication bypass payload (e.g., `' OR 1=1-- -`) in the login parameter.
3. The backend SQL query evaluates to true, granting unauthorized authenticated access to the Patient Portal dashboard.
4. Locate and download the three hosted pathology report files (`patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`).

![Milestone M1 Proof of Concept](../evidence/m1_sqli_patient_portal_bypass.png)

#### Business & Security Impact
* **Complete Authentication Bypass:** Any external attacker can gain unauthorized access to the patient portal without valid credentials.
* **Unauthorized PHI Access:** Enabled direct retrieval of confidential patient diagnostic reports, serving as the initial entry point for the full compromise chain.

#### Remediation
1. **Parameterized Queries (Prepared Statements):** Refactor all database queries in `/patient/login.php` (and `/staff/login.php`) to use PDO or MySQLi prepared statements with bound parameters.
2. **Strict Input Validation:** Enforce server-side allow-listing and format validation on all login fields prior to query execution.
3. **Least-Privilege Database User:** Restrict the web application's database user permissions so it cannot execute administrative or schema-level operations.

---

### [VULN-02] Unauthenticated Exposure of Internal HR & Shareholder SQL Backup (Milestone M3)

| Attribute | Detail |
| :--- | :--- |
| **Severity** | **Critical** |
| **CVSS v3.1 Score** | **9.8** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) |
| **Affected Endpoint** | `https://medirozahospital.com/old/mediroza_db_backup_2019.sql` |
| **CWE Classification** | CWE-530: Exposure of Backup File to an Unauthorized Control Sphere |

#### Description
An unencrypted SQL database dump (`mediroza_db_backup_2019.sql`) created by the `Mediroza CMS 1.4.2 backup module` was stored inside a publicly accessible legacy directory (`/old`). Because no authentication or web server access controls restrict `/old`, any visitor can download the entire `mediroza_hr` database containing employee PII, salaries, and shareholder ownership records.

#### Steps to Reproduce (Proof of Concept)
1. Inspect the metadata of `patient_report_3_unlocked.pdf` (see `VULN-04`), which revealed the developer comment: `DB backup moved to /old before site migration, do not delete`.
2. Request `https://medirozahospital.com/old/mediroza_db_backup_2019.sql` via browser or HTTP client.
3. The server responds with HTTP `200 OK` and serves the complete SQL dump file.

**Redacted Evidence Snippet (`mediroza_db_backup_2019.sql`):**
```sql
-- mediroza_db_backup_2019.sql
-- Mediroza General Hospital - internal database backup
-- Generated by Mediroza CMS 1.4.2 backup module
-- Host: localhost    Database: mediroza_hr
-- WARNING: contains confidential staff and shareholder records

INSERT INTO `staff` (`id`,`full_name`,`job_title`,`department`,`email`,`phone`,`national_id`,`monthly_salary_zar`,`date_joined`) VALUES
(1,'Dr. Rajesh Naidoo','Chief Pathologist','Diagnostics Lab','r.naidoo@medirozahospital.com','+27 82 101 ****','8502101301****',138000,'2009-03-16'),
(2,'Sarah Botha','Chief Financial Officer','Finance','s.botha@medirozahospital.com','+27 82 102 ****','8503102302****',152000,'2011-07-01'),
(9,'Jameel Malik','IT Systems Administrator','IT','j.malik@medirozahospital.com','+27 82 109 ****','8510109309****',58000,'2015-04-12');

INSERT INTO `shareholders` (`id`,`shareholder_name`,`share_percent`,`shares_held`,`share_class`) VALUES
(1,'Dr. Rajesh Naidoo',18.0,180000,'Ordinary'),
(2,'Cedar Health Holdings (Pty) Ltd',15.0,150000,'Ordinary');
```

![Milestone M3 SQL Backup Proof of Concept](../evidence/m3_sql_backup_salaries_shareholders.png)

#### Business & Security Impact
* **Severe Regulatory & Legal Exposure (POPIA / GDPR):** Full disclosure of 30 employees' names, South African National IDs, mobile phone numbers, corporate emails, and monthly salaries (`ZAR`).
* **Corporate Governance Breach:** Exposure of the `shareholders` table reveals exact equity percentages and share classes for all 10 hospital shareholders.
* **Targeted Phishing & Credential Attacks:** Valid corporate emails for executive leadership and IT administrators (`j.malik@medirozahospital.com`) enable high-impact follow-on attacks against `/staff/login.php`.

#### Remediation
1. **Immediate Purge:** Delete `mediroza_db_backup_2019.sql` and remove the `/old` directory from the web root immediately.
2. **Off-Webroot Encrypted Storage:** Store all database backups outside public web directories with strong encryption-at-rest and strict IAM access controls.
3. **Web Server Access Rules:** Configure LiteSpeed server rules to block HTTP access to `.sql`, `.bak`, `.old`, `.zip`, and `.tar.gz` extensions.

---

### [VULN-03] Weak Password Protection on Encrypted Patient Pathology Reports (Milestone M2)

| Attribute | Detail |
| :--- | :--- |
| **Severity** | **High** |
| **CVSS v3.1 Score** | **7.5** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`) |
| **Affected Assets** | `patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf` |
| **CWE Classification** | CWE-521: Weak Password Requirements / CWE-326: Inadequate Encryption Strength |

#### Description
Patient pathology reports generated by the `Mediroza Lab Reporting Module` are encrypted using legacy **PDF 1.4 (128-bit RC4)** encryption and secured with low-entropy, dictionary-guessable passwords. Once downloaded, an attacker can perform unrestricted offline dictionary attacks to recover the passwords and view confidential medical diagnostics.

#### Steps to Reproduce (Proof of Concept)
1. Extract the `$pdf$2*3*128*...` cryptographic password hashes from the three downloaded PDF files.
2. **Cracking Reports 1 & 2:** Load the extracted hashes into the **Networkwalks Hash Calculator & Dictionary Cracker** alongside an external password dictionary to recover the cleartext passwords for `patient_report_1.pdf` and `patient_report_2.pdf`.
3. **Cracking Report 3:** Execute an offline dictionary attack in Kali Linux using the **`rockyou.txt`** wordlist against `patient_report_3.pdf` to recover its password and unlock the document.
4. Decrypt all three PDF files (`patient_report_1_unlocked.pdf`, `patient_report_2_unlocked.pdf`, `patient_report_3_unlocked.pdf`) to access full diagnostic lab results.

![Milestone M2 PDF Cracking Proof of Concept](../evidence/m2_pdf_hash_cracking_poc.png)

#### Business & Security Impact
* **Confidentiality Breach of Medical Records (PHI):** Unauthorized disclosure of patient pathology results (Full Blood Count and Lipid Profile reports).
* **Attack Chain Escalation:** Unlocking `patient_report_3.pdf` exposed internal document metadata that directly led to `VULN-02`.

#### Remediation
1. **Strong Cryptographic Standards:** Upgrade the `Mediroza Lab Reporting Module` to output **PDF 1.7 / 2.0** encrypted with **AES-256** instead of deprecated RC4.
2. **High-Entropy Password Generation:** Generate unique, high-entropy passwords (minimum 12–16 random alphanumeric and special characters) per report rather than dictionary words.

---

### [VULN-04] Sensitive Internal Path & Staff Username Disclosure via PDF Metadata (Milestone M3 Pivot)

| Attribute | Detail |
| :--- | :--- |
| **Severity** | **Medium** |
| **CVSS v3.1 Score** | **5.3** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`) |
| **Affected Assets** | `patient_report_1_unlocked.pdf`, `patient_report_2_unlocked.pdf`, `patient_report_3_unlocked.pdf` |
| **CWE Classification** | CWE-200: Exposure of Sensitive Information to an Unauthorized Actor |

#### Description
Document metadata embedded inside the generated pathology PDFs was not sanitized prior to distribution. Inspection of the file headers revealed internal CMS versions, staff usernames, cleartext patient names/test subjects, and an operational developer comment pointing directly to the hidden `/old` backup directory.

#### Steps to Reproduce (Proof of Concept)
Run `exiftool` against the unlocked pathology reports on Kali Linux:
```bash
exiftool patient_report_3_unlocked.pdf
```

**Observed Output:**
```text
ExifTool Version Number         : 13.50
PDF Version                     : 1.4
Author                          : j.malik
Comments                        : DB backup moved to /old before site migration, do not delete
Creator                         : Mediroza CMS 1.4.2
Keywords                        : pathology, patient report
Producer                        : Mediroza Lab Reporting Module
Subject                         : Full Blood Count
Title                           : Pathology Report - E. Thompson
```
*(Metadata in `patient_report_1` and `patient_report_2` similarly exposed patient names **S. Dlamini** [Full Blood Count] and **P. Reddy** [Lipid Profile] in unencrypted header fields).*

![Milestone M3 ExifTool Metadata Proof of Concept](../evidence/m3_exiftool_metadata_leak.png)

#### Business & Security Impact
* **Direct Catalyst for Critical Data Breach:** The `Comments` field acted as an explicit pointer to `/old`, enabling immediate discovery of `mediroza_db_backup_2019.sql` (`VULN-02`).
* **Username Enumeration:** Leaking `Author: j.malik` confirms internal corporate username formatting (`first_initial.lastname`).

#### Remediation
1. **Automated Metadata Sanitization:** Strip all non-essential EXIF/PDF metadata (`Author`, `Comments`, `Creator`, `Producer`) automatically during PDF generation using `exiftool -all=` or `qpdf`.
2. **Developer Security Hygiene:** Prohibit storing migration notes or file paths inside document metadata fields.

---

### [VULN-05] CMS Version & Technology Stack Disclosure in HTML Source

| Attribute | Detail |
| :--- | :--- |
| **Severity** | **Low** |
| **CVSS v3.1 Score** | **3.7** (`CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:N`) |
| **Affected Endpoints** | `https://medirozahospital.com/contact.html` (and site-wide pages) |
| **CWE Classification** | CWE-200: Exposure of Sensitive Information to an Unauthorized Actor |

#### Description
While the LiteSpeed web server suppresses backend `X-Powered-By` headers, the public HTML source code discloses the exact CMS and version (`Mediroza CMS 1.4.2`) via the `<meta name="generator">` tag and page footer, alongside PHP authentication paths (`/staff/login.php` and `/patient/login.php`).

#### Steps to Reproduce (Proof of Concept)
Inspect the HTML source of `https://medirozahospital.com/contact.html`:
```html
<meta name="generator" content="Mediroza CMS 1.4.2">
...
<div class="footer-bottom">&copy; 2026 Mediroza General Hospital. All rights reserved. Powered by Mediroza CMS</div>
```

#### Business & Security Impact
* **Accelerated Reconnaissance:** Allows attackers to map the exact software version (`1.4.2`) to known public exploits without active fingerprinting.

#### Remediation
1. Remove `<meta name="generator" content="Mediroza CMS 1.4.2">` and the `Powered by Mediroza CMS` version string from all frontend templates.

---

## 4. Prioritized Remediation Roadmap

| Priority | Action Item | Finding ID | Target SLA |
| :---: | :--- | :---: | :---: |
| **P1 (Immediate)** | Patch SQL Injection in `/patient/login.php` (and `/staff/login.php`) using parameterized queries; delete `/old/mediroza_db_backup_2019.sql` and block `.sql`/`.bak` files at the LiteSpeed server level. | `VULN-01`, `VULN-02` | **Within 24 Hours** |
| **P2 (Urgent)** | Enforce AES-256 PDF encryption with high-entropy random passwords and rotate passwords for all exposed staff accounts (including `j.malik`). | `VULN-03`, `VULN-02` | **Within 7 Days** |
| **P3 (Short-Term)** | Integrate automated PDF metadata stripping (`Author`, `Comments`, `Title`) into the lab reporting export pipeline. | `VULN-04` | **Within 14 Days** |
| **P4 (Routine)** | Remove `<meta name="generator">` tags and CMS version disclosures from global HTML templates. | `VULN-05` | **Within 30 Days** |
