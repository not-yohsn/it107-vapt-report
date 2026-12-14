# IT 107 Final Project — Vulnerability Assessment & Penetration Testing (VAPT)

A professional VAPT report produced from hands-on labs against an **isolated, intentionally
vulnerable lab environment** (Metasploitable2, OWASP BWA/DVWA) using Kali Linux. For
educational use only; all testing was performed on authorized lab targets.

**Student:** John Joseph Perez · **Section:** DTLM1 · IT 107

## Scope & methodology
Reconnaissance (Nmap) → exploitation (Metasploit) → web attacks (OS command injection,
SQL injection, SQLMap). Findings rated with CVSS 3.1 and mapped to CWE/CVE.

## Key findings
- **F-01** Samba `usermap_script` RCE (CVE-2007-2447) — Critical (9.8)
- **F-02** OS Command Injection — High (8.8)
- **F-03** SQL Injection — High (8.1)
- Plus anonymous FTP, cleartext services, weak TLS, SMB signing disabled, and a bind shell

## Contents
- `VAPT_Final_Perez_DTLM1.pdf` — the full report (12 sections, 8 findings)
- `VAPT_Evidence_Perez_DTLM1.zip` — packaged evidence
- `vapt_evidence/` — lab screenshots (Nmap, Metasploit, command injection, SQL injection)
- Course specification and report templates (reference)
