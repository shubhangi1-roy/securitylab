# securitylab

Six-phase hands-on cybersecurity lab covering Ubuntu Server (`10.0.2.3`), Kali Linux reconnaissance, Windows target checks (`10.0.2.4`), IAM and file permissions, UFW and SSH hardening, audit/log monitoring, and PostgreSQL access control, SQL injection defense, and backup/restore

## Repository Files

* **`securitywriteup.docx`** — Phase-by-phase breakdown (Phases 1–6) of tools, commands/activities, key findings, and results
* **`SCREENSHOTSsecurity.docx`** — Captioned terminal and lab screenshots organized across Phases 1–6
* **`commands-and-configs.md`** — Reference commands, hardening settings, SQL queries, and backup/restore steps across all six phases (with `<PASSWORD>` placeholders)

## Phases Covered

1. **Reconnaissance, Baseline & Vulnerability Scanning** — Host discovery, service/version detection, port/vulnerability scans, and CVE filtering
2. **Identity & Access Management (IAM) and File Permissions** — Role groups (`hr`, `finance`, `it_ops`), user accounts, `/srv/company` ownership (`750`/`640`), and `sudo` privilege checks
3. **Firewall & Network/Service Hardening** — UFW status/rules, `PermitRootLogin no` SSH hardening, interface checks, and SSH reachability testing
4. **Log Monitoring & Security Event Visibility** — Network and system audit outputs for verifying active controls and detecting changes
5. **Database Security & SQL Injection Testing** — Authentication log review, input validation/parameterization concepts, and role privilege boundaries
6. **Final Consolidation, Reporting & Remediation Review** — PostgreSQL (`company_lab`) setup, roles, `safe_user_lookup` prepared statement check, `pg_dump`/`pg_restore`, and report/screenshot cleanup
