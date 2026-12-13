# Commands and Configurations — 6-Phase Security Lab


## Phase 1: Reconnaissance, Baseline & Vulnerability Scanning

```bash
free -h
nmap --version
nmap -sn 10.0.2.0/24
nmap 10.0.2.3
nmap -sV 10.0.2.3
nmap -Pn -F 10.0.2.4
nmap --script vuln 10.0.2.3
nmap -Pn --script vuln 10.0.2.4
nmap -Fn T4 --top-ports 20 --script vuln 10.0.2.4
```

From Kali Linux (`10.0.2.x` lab subnet)

```bash
nmap -sV -sC --script vulners -oN ubuntu_scan.txt 10.0.2.3
sudo nmap -sS -Pn -p 1-65535 --min-rate 1000 -oN windows_allports.txt 10.0.2.4
ls -lh ~/ubuntu_scan.txt ~/windows_allports.txt 2>/dev/null; ls -lh ~/*.txt
grep -oE "CVE-[0-9]+-[0-9]+ [0-9.]+" ~/ubuntu_scan.txt | sort -u -k2 -nr
grep -i "cve " ~/ubuntu_scan.txt
```

---

## Phase 2: Identity & Access Management (IAM) and File Permissions

```bash
sudo groupadd hr && sudo groupadd finance && sudo groupadd it_ops
getent group hr finance it_ops

sudo useradd -m -s /bin/bash -G hr alice_hr
sudo useradd -m -s /bin/bash -G finance bob_fin
sudo useradd -m -s /bin/bash -G it_ops charlie_it

sudo passwd alice_hr
sudo passwd bob_fin
sudo passwd charlie_it

id alice_hr && id bob_fin && id charlie_it

sudo mkdir -p /srv/company/hr /srv/company/finance
echo "CONFIDENTIAL: HR Payroll Records" | sudo tee /srv/company/hr/payroll.txt > /dev/null
echo "CONFIDENTIAL: Q4 Budget Data" | sudo tee /srv/company/finance/budget.txt > /dev/null

sudo chown -R root:hr /srv/company/hr
sudo chown -R root:finance /srv/company/finance
sudo chmod 750 /srv/company/hr /srv/company/finance
sudo chmod 640 /srv/company/hr/payroll.txt /srv/company/finance/budget.txt

ls -ld /srv/company/*
sudo ls -l /srv/company/hr /srv/company/finance

sudo usermod -aG sudo charlie_it
getent group sudo

su - alice_hr -c "cat /srv/company/hr/payroll.txt"
su - alice_hr -c "cat /srv/company/finance/budget.txt"
su - alice_hr -c "sudo -l"
```

---

## Phase 3: Firewall & Network/Service Hardening

```bash
sudo bash -c '{ date; id alice_hr; id bob_fin; id charlie_it; ls -ld /srv/company/*; ls -l /srv/company/*/*; getent group sudo; }' > /labadmin/phase3_iam_audit.txt
cat ~/phase3_iam_audit.txt
```

Hardening & network verification commands documented across the lab

```bash
ip -br addr
sudo ufw status verbose
sudo systemctl status ssh
sudo sshd -t
sudo systemctl reload ssh
```

`/etc/ssh/sshd_config.d/99-hardening.conf`:

```text
PermitRootLogin no
```

From Windows Command Prompt

```cmd
ssh labadmin@10.0.2.3
```

---

## Phase 4: Log Monitoring & Security Event Visibility

```bash
cat ~/phase4_network_audit.txt
```

---

## Phase 5: Database Security & SQL Injection Testing

```bash
cat ~/phase5_monitoring_audit.txt
```

---

## Phase 6: Final Consolidation, Reporting & Remediation Review

### PostgreSQL Setup, Roles, SQLi Mitigation & Backup/Restore

```bash
sudo systemctl status postgresql
sudo -u postgres psql
```

```sql
CREATE DATABASE company_lab;
\c company_lab

CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    username TEXT,
    role TEXT,
    salary INT
);

INSERT INTO employees (username, role, salary) VALUES ('alice', 'analyst', 50000);
INSERT INTO employees (username, role, salary) VALUES ('bob', 'Engineer', 75000);
SELECT * FROM employees;

CREATE USER app_reader WITH PASSWORD '<PASSWORD>';
CREATE USER app_writer WITH PASSWORD '<PASSWORD>';

GRANT CONNECT ON DATABASE company_lab TO app_reader, app_writer;
GRANT USAGE ON SCHEMA public TO app_reader, app_writer;
GRANT SELECT, INSERT, UPDATE ON TABLE employees TO app_reader;
GRANT SELECT, INSERT, UPDATE ON TABLE employees TO app_writer;
GRANT USAGE, SELECT ON SEQUENCE employees_id_seq TO app_writer;

\du
\dp

SELECT id, username, role FROM employees WHERE username='alice';
SELECT id, username, role FROM employees WHERE username='' OR '1'='1';

PREPARE safe_user_lookup(text) AS SELECT id, username, role FROM employees WHERE username=$1;
EXECUTE safe_user_lookup('' OR '1'='1');

SHOW password_encryption;
\q
```

```bash
sudo -u postgres pg_dump -F c -f /tmp/company_lab.backup company_lab
ls -lh /tmp/company_lab.backup
sudo -u postgres createdb company_lab_restore
sudo -u postgres pg_restore -d company_lab_restore /tmp/company_lab.backup
sudo -u postgres psql -d company_lab_restore -c "SELECT * FROM employees;"
```
