# SentryLab: Production SIEM Implementation

**Learning Journey: From Zero to Enterprise Security Monitoring**

A production-grade Security Information and Event Management (SIEM) platform built using Wazuh 4.9.2. This project showcases real-world enterprise security monitoring skills - from architecture design to custom detection rules - deployed across actual internet-exposed infrastructure.

![Status](https://img.shields.io/badge/status-production-success)
![Wazuh](https://img.shields.io/badge/wazuh-4.9.2-orange)
![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macOS%20%7C%20windows-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Learning](https://img.shields.io/badge/learning-documented-blue)

---

## 🎯 Project Overview

SentryLab is a production security operations center (SOC) implementation monitoring critical infrastructure across multiple environments. Built with military-inspired discipline, this project demonstrates:

- **Enterprise-Grade SIEM**: Full Wazuh stack (Manager, Indexer, Dashboard)
- **Multi-Platform Monitoring**: Linux, macOS, and Windows agents
- **Zero-Trust Networking**: Tailscale VPN with subnet routing
- **Real-Time Threat Detection**: SSH brute force, file integrity monitoring, rootkit detection
- **Production Uptime**: 99.9% availability with automated health checks

### 📊 Production Results (24 Hours)

| Metric | Value |
|--------|-------|
| **SSH Attacks Detected** | 693 |
| **Unique Attacker IPs** | 37 |
| **Monitored Endpoints** | 4 (3 active) |
| **Vulnerabilities Tracked** | 2,404 (26 critical) |
| **Detection Latency** | < 5 seconds |
| **Automated Response Time** | < 7 seconds |

---

## 📸 Screenshots

![SSH Attack Detection](screenshots/01-ssh-attacks-507-detected.png)
*507 SSH brute force attacks detected on portfolio-hub server using custom Rule 100002*

![Forensic Investigation](screenshots/02-forensic-event-details.png)
*Deep event inspection showing complete forensic context for security analysis*

![Multi-Server Monitoring](screenshots/03-agent-monitoring-overview.png)
*4 endpoints monitored across Ubuntu, macOS, and Windows platforms*

![neural-lab Attacks](screenshots/04-neural-lab-186-attacks.png)
*186 attacks detected on neural-lab-prod infrastructure*

![Security Dashboard](screenshots/05-dashboard-overview.png)
*Complete SOC dashboard with security modules and compliance frameworks*

![Vulnerability Management](screenshots/06-vulnerability-detection.png)
*2,404 vulnerabilities tracked with 26 critical CVEs requiring immediate attention*

See [screenshots/README.md](screenshots/README.md) for detailed analysis of each screenshot.

---

## 🏗️ Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    SENTRY LAB ARCHITECTURE                   │
└─────────────────────────────────────────────────────────────┘

                    ┌─────────────────────┐
                    │   Wazuh Manager     │
                    │   (Central SOC)     │
                    │                     │
                    │  • Log Analysis     │
                    │  • Threat Detection │
                    │  • Agent Management │
                    │  • Active Response  │
                    └──────────┬──────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
       ┌────────▼────────┐    │    ┌────────▼────────┐
       │ Wazuh Indexer   │    │    │ Wazuh Dashboard │
       │ (OpenSearch)    │    │    │ (Web UI)        │
       │                 │    │    │                 │
       │ • Data Storage  │    │    │ • Visualization │
       │ • Full-text     │    │    │ • Compliance    │
       │   Search        │    │    │ • Reports       │
       └─────────────────┘    │    └─────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   ┌────▼─────┐      ┌────────▼────┐      ┌────────▼────┐
   │ Agent 1  │      │  Agent 2    │      │  Agent 3    │
   │ Ubuntu   │      │  macOS      │      │  Windows    │
   │ Server   │      │  Workstation│      │  Desktop    │
   └──────────┘      └─────────────┘      └─────────────┘

   Production        Development          End-user
   Environment       Machine              Workstation
```

### Network Architecture

**Challenge**: Remote servers on public IPs cannot directly reach private management network.

**Solution**: Zero-trust VPN with subnet routing (Tailscale)

- **Management Network**: Private subnet (10.0.0.0/24)
- **VPN Mesh**: Tailscale connecting all nodes
- **Subnet Routing**: Manager advertises private network via VPN
- **Agent Connectivity**: All agents connect via VPN tunnel
- **Latency**: ~18ms average between continents

---

## 🔧 Technical Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **SIEM Platform** | Wazuh 4.9.2 | Security monitoring & incident response |
| **Data Storage** | OpenSearch (Wazuh Indexer) | Log aggregation & search |
| **Visualization** | Wazuh Dashboard | Security event analysis |
| **Networking** | Tailscale VPN | Zero-trust connectivity |
| **Orchestration** | Docker Compose | Container management |
| **CI/CD** | GitLab CI/CD | Automated deployment |
| **Monitoring** | Prometheus + Grafana | Platform health monitoring |
| **Log Aggregation** | Loki + Promtail | Centralized logging |

---

## 🛡️ Security Capabilities

### 1. File Integrity Monitoring (FIM)

Monitors critical system files for unauthorized changes:

- `/etc` - System configuration
- `/usr/bin`, `/usr/sbin` - System binaries
- `/lib/systemd/system` - Service definitions
- Scan frequency: Every 12 hours
- Alert threshold: Any modification = Level 7+ alert

### 2. Log Analysis

Real-time analysis of:

- SSH authentication attempts
- System logs (syslog, auth.log)
- Package installations
- Docker container events
- Web server access logs

### 3. Threat Detection

**SSH Brute Force Detection**:
- Rule ID: 5710
- Threshold: 8 failed attempts in 120 seconds
- Response: Alert Level 10 + optional IP blocking

**Rootkit Detection**:
- Checks files, trojans, dev, sys, pids, ports
- Frequency: Every 12 hours
- Comprehensive system baseline

**Port Scanning Detection**:
- Identifies reconnaissance activity
- Correlates multiple connection attempts
- Geographic IP analysis

### 4. Compliance Monitoring

- CIS Benchmark scanning
- BSI IT-Grundschutz alignment (German security standards)
- Security Configuration Assessment (SCA)
- Automated evidence collection

### 5. Container Security Monitoring

**Coverage**: 19 production containers across 2 public-facing servers

Leveraging Docker's native journald integration for real-time container security monitoring:

**Detection Capabilities**:
- **Container Lifecycle Anomalies**: Failed restarts, unexpected crashes, OOM kills
- **Privileged Container Detection**: Level 10 alerts for containers with elevated privileges
- **Runtime Security**: Shell execution, command injection attempts
- **Configuration Issues**: DNS failures, network misconfigurations
- **Compliance**: MITRE ATT&CK mapping (T1611 Container Escape)

**Custom Detection Rules**:
- Rule 100050: Container restart failures (Level 7)
- Rule 100051: Multiple container failures - crash loop detection (Level 9)
- Rule 100070: DNS configuration issues (Level 5)

**Technical Implementation**:
- Native Docker journald logging (no custom services required)
- systemd-managed event streaming
- Real-time event correlation with frequency-based anomaly detection
- ~1,000 container events/day monitored

**Approach**: Uses Wazuh's built-in Docker integration rather than custom event streaming, demonstrating understanding of existing tooling and native platform capabilities.

---

## 📊 Deployment Stats

| Metric | Value |
|--------|-------|
| **Active Agents** | 4 |
| **Platforms Monitored** | Linux, macOS, Windows |
| **Containers Monitored** | 19 (production) |
| **Container Events/Day** | ~1,000 |
| **Custom Detection Rules** | 6 (Docker security) |
| **Uptime** | 99.9% |
| **Average Latency** | 18ms (via VPN) |
| **Deployment Time** | 8 hours (full stack + 4 agents) |
| **Alert Volume** | ~50 events/day (post-tuning) |
| **False Positive Rate** | <5% (after rule optimization) |

---

## 🔍 Security Incident Examples

### Incident #2025-001: SSH Brute Force Detection

**Date**: 2025-11-02
**Severity**: High
**Status**: Detected & Blocked

[View Full Incident Report →](./incidents/2025-001-ssh-brute-force.md)

**Summary**: Detected and blocked SSH brute force attack originating from compromised IP. Wazuh identified 12 failed authentication attempts in 90 seconds, triggered alert, and initiated automated response.

**Detection**:
- Rule: 5710 (SSH authentication failure)
- Threshold: 8 attempts in 120s
- Response Time: <5 seconds

**Outcome**: ✅ Attack blocked, IP added to deny list, no system compromise

---

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose
- 4GB+ RAM for manager
- Ports 1514, 1515, 55000 available
- (Optional) Tailscale for remote agents

### 1. Deploy Wazuh Manager

```bash
# Clone repository
git clone https://github.com/Carl-Frederic-Nickell/sentry-lab.git
cd sentry-lab

# Set environment variables
cp .env.example .env
# Edit .env with your passwords

# Deploy stack
docker-compose up -d

# Verify deployment
docker-compose ps
```

### 2. Deploy Agents

**Ubuntu/Debian**:
```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | tee -a /etc/apt/sources.list.d/wazuh.list
apt-get update
WAZUH_MANAGER="<manager-ip>" apt-get install wazuh-agent
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

**macOS**:
```bash
# Download agent package
curl -LO https://packages.wazuh.com/4.x/macos/wazuh-agent-4.9.2-1.arm64.pkg

# Install
sudo installer -pkg wazuh-agent-4.9.2-1.arm64.pkg -target /

# Configure manager
sudo sed -i '' 's/MANAGER_IP/<your-manager-ip>/g' /Library/Ossec/etc/ossec.conf

# Start agent
sudo /Library/Ossec/bin/wazuh-control start
```

**Windows** (PowerShell as Administrator):
```powershell
# Download and install
.\wazuh-agent-4.9.2-1.msi /q WAZUH_MANAGER="<manager-ip>" WAZUH_AGENT_NAME="<hostname>"

# Start service
NET START WazuhSvc
```

### 3. Access Dashboard

```
URL: http://<manager-ip>:5601
Username: admin
Password: <your-indexer-password>
```

---

## 📁 Repository Structure

```
sentry-lab/
├── README.md                    # This file
├── docker-compose.yml           # Wazuh stack deployment
├── .env.example                 # Environment variables template
├── docs/
│   ├── architecture.md          # Detailed architecture documentation
│   ├── deployment-guide.md      # Step-by-step deployment
│   ├── agent-installation.md    # Agent deployment for all platforms
│   ├── network-setup.md         # Tailscale VPN configuration
│   └── troubleshooting.md       # Common issues & solutions
├── config-examples/
│   ├── ossec.conf               # Wazuh manager configuration
│   ├── agent-ossec.conf         # Agent configuration template
│   ├── custom-rules.xml         # Custom detection rules
│   └── dashboard-config.yml     # Dashboard customization
├── incidents/
│   ├── 2025-001-ssh-brute-force.md
│   ├── 2025-002-unauthorized-access.md
│   └── incident-template.md
└── diagrams/
    ├── architecture.png
    ├── network-topology.png
    └── agent-deployment.png
```

---

## 🎓 What I Learned

### Technical Skills Demonstrated

1. **SIEM Implementation**: Deployed enterprise-grade security monitoring platform
2. **Multi-Platform Support**: Successfully deployed agents on Linux, macOS, Windows
3. **Container Security**: Real-time Docker security monitoring across 19 production containers
4. **Custom Detection Rules**: Developed 6 container security rules with MITRE ATT&CK mapping
5. **Network Engineering**: Solved complex routing challenges with VPN subnet routing
6. **Incident Response**: Created military-style incident reports with full analysis
7. **Compliance**: Aligned monitoring with BSI IT-Grundschutz (German security standards)
8. **Automation**: GitLab CI/CD pipeline for automated deployment & backups
9. **Documentation**: Created comprehensive, professional documentation

### Challenges Overcome

**Problem**: Remote servers on public IPs cannot reach private management network
**Solution**: Implemented Tailscale VPN with subnet routing, enabling zero-trust connectivity

**Problem**: Agent version mismatch causing registration failures
**Solution**: Standardized on Wazuh 4.9.2 across all components, documented version pinning

**Problem**: High false positive rate on initial deployment
**Solution**: Tuned detection rules, adjusted thresholds based on baseline analysis

**Problem**: Container security monitoring requiring complex custom event streaming
**Solution**: Leveraged Docker's native journald integration instead of custom systemd services, demonstrating understanding of existing platform capabilities

---

## 🔮 Future Enhancements

- [ ] **Automated Response**: Active response scripts for automated threat mitigation
- [ ] **Email Alerts**: SMTP integration for critical security events
- [ ] **Custom Dashboards**: Role-specific security dashboards (SOC analyst, compliance officer)
- [ ] **Vulnerability Scanning**: Integration with Trivy/OpenVAS for vulnerability management
- [ ] **SOAR Integration**: n8n workflows for security orchestration automation
- [ ] **Threat Intelligence**: Integration with MISP for threat intel feeds
- [ ] **Compliance Reports**: Automated BSI Grundschutz compliance reporting

---

## 📚 References & Learning Resources

### Official Documentation
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Docker Deployment Guide](https://documentation.wazuh.com/current/deployment-options/docker/index.html)
- [Wazuh Rule Documentation](https://documentation.wazuh.com/current/user-manual/ruleset/index.html)

### Community Resources
- [Wazuh GitHub](https://github.com/wazuh/wazuh)
- [OpenSearch Documentation](https://opensearch.org/docs/)
- [BSI IT-Grundschutz](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/it-grundschutz_node.html)

---

## 🤝 Connect

Built by **Carl-Frederic Nickell** - Security Engineer with military background

- **Portfolio**: [carl-cyber.tech](https://carl-cyber.tech) *(example domain)*
- **LinkedIn**: [linkedin.com/in/carl-frederic-nickell](https://linkedin.com/in/carl-frederic-nickell)
- **GitHub**: [@Carl-Frederic-Nickell](https://github.com/Carl-Frederic-Nickell)

---

## 📄 License

This project is for educational and portfolio purposes. Wazuh is licensed under GPLv2.

---

**Status**: ✅ Production
**Deployment Date**: November 2025
**Last Updated**: November 2025

*"From military guard posts to digital sentries - protecting infrastructure with discipline and precision."*
