# 🖥 Linux SysAdmin Homelab

![Linux](https://img.shields.io/badge/Linux-Debian-red?logo=debian)
![Fedora](https://img.shields.io/badge/Client-Fedora-blue?logo=fedora)
![Docker](https://img.shields.io/badge/Containers-Docker-blue?logo=docker)
![Ansible](https://img.shields.io/badge/Automation-Ansible-black?logo=ansible)
![Monitoring](https://img.shields.io/badge/Monitoring-Prometheus-orange?logo=prometheus)
![Grafana](https://img.shields.io/badge/Visualization-Grafana-F46800?logo=grafana)
![Status](https://img.shields.io/badge/Project-Active-success)

---

## 📌 Project Overview

This repository documents my hands-on Linux System Administration training using:

- 🖥 **Debian Server** (Lenovo Mini PC)
- 💻 **Fedora Workstation** (Admin Client)
- 🐳 Containerized services
- ⚙ Infrastructure automation
- 📊 Monitoring & alerting stack
- 🔐 Security hardening & recovery simulations

This lab simulates real-world production scenarios including service deployment, monitoring, automation, and disaster recovery.

---

# 🏗 Homelab Architecture

                ┌────────────────────────┐
                │     Fedora Workstation │
                │  (Admin / Client Node) │
                └────────────┬───────────┘
                             │ SSH
                             │
                ┌────────────▼────────────┐
                │     Debian Server       │
                │  (Lenovo Mini PC)       │
                ├─────────────────────────┤
                │ • Nginx Web Server      │
                │ • PostgreSQL Database   │
                │ • Samba/NFS File Share  │
                │ • Docker Containers     │
                │ • Prometheus            │
                │ • Grafana               │
                │ • Ansible               │
                └─────────────────────────┘

---

# 🚀 12-Week Infrastructure Roadmap

## Phase 1 – Core Linux Mastery
- Minimal Debian installation
- Static IP configuration
- SSH key authentication
- User & group management
- Firewall configuration
- Service management via systemd

## Phase 2 – Service Deployment
- Nginx web server with HTTPS
- PostgreSQL database with backups
- File sharing (Samba/NFS)
- Log analysis & troubleshooting

## Phase 3 – Modern Infrastructure
- Docker containerization
- Persistent storage management
- Ansible automation
- Full infrastructure rebuild via playbooks

## Phase 4 – Observability & Security
- Prometheus metrics collection
- Grafana dashboards
- Fail2ban protection
- Automated backup strategy
- Disaster recovery simulations

---

# 💣 Chaos Engineering & Failure Testing

To simulate real-world incidents, I intentionally break:

- SSH access
- Firewall rules
- DNS resolution
- Disk capacity limits
- Docker networking
- Database services
- systemd unit files
- Boot configuration (/etc/fstab)

Each failure is documented with:
- Root cause
- Diagnosis steps
- Logs analyzed
- Recovery method

---

# 📊 Monitoring Stack

| Component     | Purpose |
|--------------|----------|
| Prometheus   | Metrics collection |
| Grafana      | Visualization dashboards |
| Node Exporter| Host metrics |
| Alerts       | Resource threshold monitoring |

---

# 🔐 Security Hardening

- SSH key-only authentication
- Root login disabled
- Firewall restricted ports
- Fail2ban intrusion prevention
- Automated security updates
- Regular backup validation

---

# 🔁 Disaster Recovery Capability

- Full system rebuild from documentation
- Ansible-based infrastructure recreation
- Database restoration from backups
- File recovery from backup archives

---

# 📂 Repository Structure


---

# 🧠 Skills Demonstrated

- Linux system administration
- Networking fundamentals
- Service deployment
- Containerization
- Infrastructure as Code
- Monitoring & alerting
- Security hardening
- Incident response
- Disaster recovery planning

---

# 🎯 Professional Goal

Transition from:

**Linux SysAdmin → DevOps Engineer → Site Reliability Engineer**

---

# 📬 Contact

[Your LinkedIn]
[Your Email]

---

