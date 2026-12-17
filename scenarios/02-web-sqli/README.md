# Scenario 02 - Web SQL Injection (Local Lab Web App)

- **MITRE ATT&CK:** T1190 (Exploit Public-Facing Application), T1059 (Command Injection), T1059.007 (XSS), T1006 (Path Traversal), T1595 (Active Scanning)
- **Target:** Local vulnerable Python web app (`http://127.0.0.1:8000`)
- **Attacker:** Local attack simulator (`simulate_attack.py`)
- **Detection Tool:** WebLog Threat Analyzer v1.0

## Objective

Simulate real web application attacks against a local vulnerable target, capture live Apache Combined Format access logs, and detect the attacks using WebLog Threat Analyzer.

## Lab Setup

1. **Vulnerable target (`lab_web_app.py`)**
   - Python `http.server` + SQLite backend.
   - Intentionally vulnerable to SQL Injection (`/login`, `/product`), XSS (`/search`), and Path Traversal (`/etc/passwd`).
   - Writes every request to `lab_access.log` in Apache Combined Log Format.

2. **Attack simulator (`simulate_attack.py`)**
   - Sends real HTTP requests against `127.0.0.1:8000`:
     - SQLi login bypass: `GET /login?user=admin' OR '1'='1'--&pass=x`
     - SQLi UNION SELECT with `User-Agent: sqlmap/1.7`
     - XSS: `GET /search?q=<script>alert(1)</script>`
     - Path Traversal: `GET /../../etc/passwd`
     - Sensitive file probe: `GET /.env` with `User-Agent: Nikto/2.5`
     - Command Injection: `GET /admin.php?cmd=;whoami`
     - 6 failed login attempts (`POST /login` -> 401) to test brute-force detection

3. **Log analysis**
   ```powershell
   python analyzer.py lab_access.log
   Invoke-Item .\report.html
   ```

## Evidence

1. WebLog Threat Analyzer Live Report (127.0.0.1 local lab traffic)

<img width="1906" height="940" alt="Capture d'écran 2026-12-17 154252" src="https://github.com/user-attachments/assets/f4f04bf8-92be-445f-89c7-f92d30e4da18" />

2. Related Project

[WebLog Threat Analyzer](https://github.com/Abdellahaa2/WebLog-Threat-Analyzer)
