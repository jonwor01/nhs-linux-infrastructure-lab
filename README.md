# NHS-Linux-Infrastructure-lab
Healthcare Linux Infrastructure & Compliance Home Lab


Overview

A multi-server Linux administration lab designed to simulate a UK healthcare IT environment (aligned with NHS Data Security & Protection Toolkit principles and Red Hat Certified System Administrator [RHCSA] objectives).

Lab Architecture

• Primary Clinical Storage Node (rhel): Red Hat Enterprise Linux server hosting simulated patient record directories with strict Role-Based Access Control (RBAC).
• Central Admin & Audit Bastion (almaserver): AlmaLinux management host used for secure SSH administration, timezone compliance, and automated health auditing.

Key Technical Implementations


1. Role-Based Access Control (RBAC) & Granular Permissions

• Created isolated clinical and governance user groups (clinicians, auditors) to enforce least-privilege access to /srv/patient_records.
• Configured SGID permissions (2770) so newly created clinical files inherit departmental group ownership automatically.
• Applied Access Control Lists (setfacl / getfacl) granting the auditors group read-only inspection rights without modification or deletion privileges.

2. Server Hardening & Secure Remote Administration

• Configured cryptographic Ed25519 SSH key-based authentication between the admin bastion (almaserver) and clinical node (rhel).
• Hardened /etc/ssh/sshd_config by disabling direct root login (PermitRootLogin no) to mitigate brute-force risks.

3. Automated Compliance & Health Monitoring

• Authored a modular Bash health-check script (nhs_health_check.sh) on almaserver that queries rhel over SSH to verify uptime, root/storage disk capacity (df -h), and critical service states (sshd, firewalld).
• Automated daily compliance reporting via cron, outputting timestamped audit logs for operational review.
• Synchronized system clocks across nodes to Europe/London (timedatectl) to ensure accurate cross-server log correlation.
