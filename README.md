# linux-hardening-audit-tool
A Linux security auditing and hardening tool that checks firewall configuration, SSH security, unused services, file permissions, rootkits, and generates CIS benchmark-based reports using Lynis.
Name: Ch Rohit Kumar

University: Aditya University

Domain: Cybersecurity

Internship: ELEVATE LABS

Duration: 1st January 2026 – 30th April 2026

🎯 Project Objective

The objective of this project is to audit and improve the security configuration of a Linux system.
The tool checks firewall settings, unused services, SSH configuration, critical file permissions, rootkit indicators, and generates a CIS benchmark-based security report.

🔍 Project Modules
1️⃣ Firewall Audit

Firewall rules control incoming and outgoing network traffic. Misconfigured firewall rules can expose the system to attacks.

Commands Used
sudo ufw status verbose
sudo ufw status numbered
sudo iptables -L -v -n
sudo firewall-cmd --list-all
2️⃣ Unused Services Check

Unused services increase the attack surface. These services should be stopped and disabled.

Check Enabled Services
sudo systemctl list-unit-files --type=service | grep enabled
Stop and Disable Service
sudo systemctl stop apache2
sudo systemctl disable apache2
Check Open Ports
sudo ss -tulnp
3️⃣ SSH Security Audit

SSH must be securely configured to prevent unauthorized remote access.

✔ Disable root login
✔ Use key-based authentication
✔ Monitor failed login attempts

Commands Used
sudo systemctl status ssh
sudo journalctl -u ssh
sudo systemctl restart ssh
4️⃣ Critical File Permission Verification

The following files must have correct permissions:

/etc/passwd

/etc/shadow

Check Permissions
ls -l /etc/passwd
ls -l /etc/shadow
sudo stat /etc/passwd
sudo stat /etc/shadow
Correct Permissions
sudo chmod 644 /etc/passwd
sudo chmod 640 /etc/shadow
5️⃣ Rootkit Detection

Rootkits hide malicious activity and unauthorized access.

Install Tools
sudo apt update
sudo apt install rkhunter -y
sudo apt install chkrootkit -y
Run Scan
sudo rkhunter --check --skip-keypress
sudo chkrootkit
6️⃣ CIS Benchmark Audit

CIS Benchmarks provide security configuration standards.

Install Lynis
sudo apt install lynis -y
Generate Report
sudo lynis audit system > cis_report.txt

The generated report provides:

Security score

Vulnerabilities

Recommended improvements

🛡️ Hardening Recommendations

Update system regularly

Enable firewall with default deny policy

Disable unnecessary services

Enforce strong password policies

Monitor logs regularly

Perform periodic security audits

Example Hardening Commands
sudo apt update && sudo apt upgrade -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw enable
🧰 Tools Used

Linux (Kali / Ubuntu / CentOS)

UFW / iptables / firewalld

systemctl

Lynis

rkhunter

chkrootkit

ss

journalctl

 Project Outcome

After completing the audit and hardening:

✔ Reduced attack surface
✔ Secured SSH configuration
✔ Disabled unused services
✔ Verified file permissions
✔ Checked for rootkits
✔ Generated CIS benchmark compliance report

The system is now more secure and aligned with industry security best practices.

📌 Conclusion

This project demonstrates practical Linux system security auditing and hardening techniques. By following structured security checks and applying recommended configurations, the overall system security posture is significantly improved.

Regular monitoring and periodic audits are essential to maintain a secure Linux environment.
