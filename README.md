# 🔐 Linux Server Security Hardening Report: SSH & Sudo Policy (`CIS Baseline`)

**Security Engineer:** Rawan Samreen  
**Program:** NCSC — Masar Cybersecurity Training (System Hardening & DevSecOps)  
**Target Infrastructure:** Bazaarjo Build Server (`buildsrv` — Ubuntu Container)  
**Standards Applied:** `CIS Ubuntu Linux Benchmark` | `DevSecOps Hardening Baseline`  
**Classification:** `TLP:WHITE` — Educational & Security Engineering Portfolio  

---

## 1. Executive Summary

Following the recent workstation compromise at **Bazaarjo**, a comprehensive configuration audit and manual security hardening engagement was performed on the pre-deployment build server (**`buildsrv`**) prior to integrating automated Source Control Management (`SCM`). By remediating excessive `sudo` privileges (`NOPASSWD`), disabling direct `root` and password-based SSH logins, enforcing modern cryptographic suites, and locking down SSH key file permissions, the server now conforms to **CIS Benchmarks** and production DevSecOps security baselines.

---

## 2. Vulnerability Audit & CIS Compliance Mapping

| Security Control Domain | Identified Misconfiguration | CIS Benchmark Violated | Risk Impact | Remediation Applied |
| :--- | :--- | :--- | :--- | :--- |
| **Privilege Escalation (`Sudo`)** | `NOPASSWD: ALL` active in `/etc/sudoers.d/010-bazaarjo-weak` | `CIS 5.3.4` / `5.3.5` (Ensure users re-authenticate for privilege escalation) | Any compromised user session (`dev` or `tempuser`) can escalate to `root` silently without a password. | Removed `NOPASSWD` directive; enforced mandatory password authentication for `sudo`. |
| **Administrative Access (`Root`)** | `PermitRootLogin yes` enabled in `sshd_config` | `CIS 5.2.10` (Ensure SSH root login is disabled) | Exposes the administrative `root` account directly to remote brute-force and credential stuffing attacks. | Configured `PermitRootLogin no` to block all direct root SSH sessions. |
| **Authentication Mechanism** | `PasswordAuthentication yes` and empty passwords permitted | `CIS 5.2.11` / `5.2.13` (Disable SSH password authentication) | Vulnerable to password guessing, credential replay, and automated brute-force attacks. | Enforced `PasswordAuthentication no` and `PermitEmptyPasswords no` (Key-only auth). |
| **Login Scope & Session Limits** | Unrestricted user access and high retry/grace timeouts | `CIS 5.2.4` / `5.2.7` / `5.2.8` (Limit SSH access & session retries) | Over-broad lateral movement surface (`tempuser` allowed) and prolonged unauthenticated socket exposure. | Restricted access via `AllowUsers dev`, set `MaxAuthTries 3`, and tightened `LoginGraceTime 60`. |
| **Key & Directory Hygiene** | Permissive permissions (`777/666`) on `~/.ssh` and `authorized_keys` | `CIS 5.2.1` / `5.2.2` (Ensure permissions on SSH files are configured) | Unauthorized local users can read or inject rogue public keys to hijack SSH access. | Enforced `chmod 700 /home/dev/.ssh` and `chmod 600 /home/dev/.ssh/authorized_keys` (`dev:dev`). |
| **Cryptographic Suite** | Legacy weak `SHA-1`, `3DES`, and CBC ciphers active | `CIS 5.2.14` – `5.2.16` (Use only approved strong ciphers, MACs, and Kex) | Susceptible to Man-in-the-Middle (`MITM`) downgrade attacks and cryptographic decryption. | Hardened `sshd_config` with modern AEAD ciphers (`aes256-gcm`, `chacha20-poly1305`), `curve25519-sha256`, and `hmac-sha2-512-etm`. |
---

## 3. Technical Remediation & Visual Verification

### 3.1 Sudo Privilege Hardening (`/etc/sudoers.d/010-bazaarjo-weak`)
* Audited `sudo -l` privileges and edited `/etc/sudoers.d/010-bazaarjo-weak` to strip `NOPASSWD`, ensuring privilege elevation strictly requires valid user authentication.

<p align="center">
  <img src="images/01-sudo-policy-hardening.png" alt="Sudo Policy Audit and NOPASSWD Remediation" width="850" />
</p>

### 3.2 SSH Configuration & Modern Cryptographic Suite (`/etc/ssh/sshd_config`)
Hardened `/etc/ssh/sshd_config` to enforce key-only authentication for `dev` and deprecate all legacy algorithms:
```text
Protocol 2
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
ChallengeResponseAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
LoginGraceTime 60
AllowUsers dev

# Modern Cryptographic Suite
KexAlgorithms curve25519-sha256@libssh.org,diffie-hellman-group-exchange-sha256
Ciphers aes256-gcm@openssh.com,aes128-gcm@openssh.com,chacha20-poly1305@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
```

<p align="center">
  <img src="images/02-sshd-config-modern-crypto.png" alt="Hardened sshd_config with Modern Cryptography" width="850" />
</p>

### 3.3 SSH Key Hygiene & File Permissions
Enforced strict ownership (`dev:dev`) and CIS-compliant permissions on the developer's SSH directory and authorized keys file:
```bash
chmod 700 /home/dev/.ssh
chmod 600 /home/dev/.ssh/authorized_keys
chown -R dev:dev /home/dev/.ssh
```

<p align="center">
  <img src="images/03-ssh-key-permissions.png" alt="SSH Directory and Authorized Keys Permissions Verification" width="850" />
</p>

### 3.4 Runtime Configuration Verification (`sshd -T` & Active Policy Check)
Validated that the active SSH daemon enforces all hardened directives without syntax errors or conflicting overrides:
```bash
sshd -T | grep -E "permitrootlogin|passwordauthentication|allowusers|maxauthtries|logingracetime"
```

<p align="center">
  <img src="images/04-sshd-hardening-verification.png" alt="Final SSH Hardening Configuration Verification" width="850" />
</p>

---

## 4. DevOps Next-Step Security Recommendations

To maintain continuous compliance across Bazaarjo's build and SCM infrastructure, the DevOps team should immediately schedule three operational tasks:

1. **Golden Base Image Rebuild (`Immutable Infrastructure`):** Bake this CIS-hardened SSH and `sudo` configuration directly into Bazaarjo's base Ubuntu container/VM golden image so newly provisioned build nodes inherit secure defaults automatically.
2. **Enterprise SSH Key Rotation & Deprovisioning:** Purge all legacy developer SSH keys used prior to Omar's incident, enforce `Ed25519` key pairs with mandatory passphrases, and remove unused accounts (`tempuser`).
3. **Configuration Drift Auditing (`Ansible / CI Compliance Gate`):** Deploy automated configuration management (`Ansible`) and periodic `sshd -T` compliance checks to detect and revert any unauthorized changes to `sshd_config` or `/etc/sudoers.d/`.
