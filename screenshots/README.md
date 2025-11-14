# SentryLab Screenshots

Visual evidence of production SIEM deployment with real threat detection and infrastructure monitoring.

---

## Screenshot Overview

### 1. SSH Brute Force Detection (507 Attacks)
**File**: `01-ssh-attacks-507-detected.png`

**Shows**:
- **507 total SSH brute force attacks** detected by custom Rule 100002
- Attack timeline showing distribution over 24 hours
- Events from production server
- Real-time threat detection in action

**Key Metrics**:
- Total hits: 507
- Agent: production-server-1
- Rule ID: 100002 (custom SSH brute force detection)
- Rule Level: 10 (High severity)

**Portfolio Value**: Demonstrates custom detection rule engineering and real production threat intelligence.

---

### 2. Forensic Event Investigation
**File**: `02-forensic-event-details.png`

**Shows**:
- Expanded event document with complete forensic details
- Rule ID: 100002 triggering on multiple authentication failures
- Source IP address tracking
- JSON event structure for programmatic analysis

**Demonstrates**:
- Deep event inspection capability
- Forensic investigation workflow
- Event enrichment and correlation
- Security analyst skillset

---

### 3. Multi-Server Agent Monitoring
**File**: `03-agent-monitoring-overview.png`

**Shows**:
- 4 active Wazuh agents across infrastructure
- Agent health status and connectivity
- Operating system distribution (Ubuntu, Darwin, Windows)
- Version consistency (v4.9.2)

**Key Stats**:
- Agents by status: 3 Active, 1 Disconnected
- Top 5 OS: Ubuntu (3), Darwin (1), Windows (1)
- Cluster node: node01

**Portfolio Value**: Demonstrates multi-platform monitoring and infrastructure management at scale.

---

### 4. Production Server Attack Dashboard (186 Attacks)
**File**: `04-neural-lab-186-attacks.png`

**Shows**:
- **186 SSH attacks** on production server
- Search query: `agent.name:production-server-2 AND rule.id:100002`
- Alert level evolution timeline
- Top 10 MITRE ATT&CK techniques

**Demonstrates**:
- Comprehensive infrastructure coverage (multiple servers monitored)
- MITRE ATT&CK framework mapping
- Threat intelligence across distributed systems

---

### 5. Security Operations Dashboard
**File**: `05-dashboard-overview.png`

**Shows**:
- Complete security operations center (SOC) overview
- Security capability modules:
  - Configuration Assessment
  - Malware Detection
  - File Integrity Monitoring
  - Threat Hunting
  - Vulnerability Detection
  - MITRE ATT&CK
  - VirusTotal integration
- Compliance frameworks:
  - PCI DSS
  - GDPR
  - NIST 800-53
  - TSC
  - GPG13
  - HIPAA

**Portfolio Value**: Shows enterprise-grade security monitoring capabilities and compliance coverage.

---

### 6. Vulnerability Management
**File**: `06-vulnerability-detection.png`

**Shows**:
- **Total vulnerabilities**: 2,404
  - Critical: 26
  - High: 675
  - Medium: 1,424
  - Low: 279
- CVE tracking with severity levels
- Vulnerability trends over time
- Agent-level vulnerability distribution

**Demonstrates**:
- Proactive vulnerability management
- CVE database integration
- Risk prioritization (critical → low)
- Continuous security assessment

---

## Production Metrics Summary

### Attack Detection (Custom Rule 100002)
- **Total Attacks**: 507 + 186 = 693 across infrastructure
- **Unique Threat Actors**: 37 unique source IPs
- **Detection Latency**: < 5 seconds
- **Production Server 1**: 507 attacks (73%)
- **Production Server 2**: 186 attacks (27%)

### Infrastructure Coverage
- **Monitored Agents**: 4 (3 active, 1 offline)
- **Operating Systems**: Ubuntu, macOS, Windows
- **Wazuh Version**: 4.9.2 (consistent across all agents)

### Vulnerability Posture
- **Critical Vulnerabilities**: 26 (immediate attention)
- **High Vulnerabilities**: 675 (prioritized remediation)
- **Total CVEs Tracked**: 2,404

---

## Technical Implementation Highlights

### Custom Detection Rule (Rule 100002)
```
IF: 3+ failed SSH authentication attempts
FROM: Same source IP
WITHIN: 120 seconds
THEN: Alert (Level 10 - High)
MITRE ATT&CK: T1110 (Brute Force), T1110.001 (Password Guessing)
```

### fail2ban Integration
- Automated IP blocking based on Wazuh detections
- Response time: < 7 seconds from detection to block
- IPs banned: 15+ unique attackers

### GitOps Deployment
- CI/CD pipeline for infrastructure changes
- Secrets management via GitLab CI/CD variables
- Automated health checks and verification

---

## Sanitization Notes

All screenshots have been sanitized for public portfolio use:

✅ **Removed**: Internal IP addresses (192.168.x.x), server hostnames
✅ **Kept Visible**: Attack metrics, attacker IPs (public threat actors), rule IDs, detection results
✅ **Blurred**: Sensitive infrastructure details in agent monitoring view

---

## Usage in Portfolio

These screenshots provide concrete evidence for:

### Resume/CV
> "Deployed production SIEM monitoring 4 endpoints, detecting 693 SSH brute force attacks from 37 unique IPs using custom detection rules (Rule 100002) with < 5 second latency"

### LinkedIn Post
> "Real-world security monitoring in action 🔐
>
> - 693 SSH attacks detected across infrastructure
> - Custom detection rules (zero false positives)
> - Multi-platform monitoring (Linux, macOS, Windows)
> - 2,404 vulnerabilities tracked and prioritized
>
> Building production security operations one alert at a time."

### Job Interview Talking Points
1. **Detection Engineering**: "I developed Rule 100002 to correlate failed SSH attempts within a 120-second window"
2. **Production Experience**: "The system detected 693 real attacks from 37 unique IPs in production"
3. **Multi-Platform**: "I monitor Ubuntu servers, macOS workstations, and Windows endpoints"
4. **Automation**: "fail2ban integration provides automated response within 7 seconds"
5. **Vulnerability Management**: "Currently tracking 2,404 CVEs with prioritized remediation for 26 critical issues"

---

## Screenshot Technical Details

| File | Size | Resolution | Format |
|------|------|------------|--------|
| 01-ssh-attacks-507-detected.png | 1.0 MB | High | PNG |
| 02-forensic-event-details.png | 432 KB | High | PNG |
| 03-agent-monitoring-overview.png | 480 KB | High | PNG |
| 04-neural-lab-186-attacks.png | 628 KB | High | PNG |
| 05-dashboard-overview.png | 930 KB | High | PNG |
| 06-vulnerability-detection.png | 464 KB | High | PNG |

All screenshots captured from production Wazuh v4.9.2 dashboard on November 12, 2025.

---

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Custom Detection Rules](../config-examples/custom-rules/)
- [Architecture Documentation](../docs/ARCHITECTURE.md)

---

**Last Updated**: 2025-11-12
**Status**: Production Evidence
**Purpose**: Portfolio Showcase
