# SentryLab Architecture Guide

**Learning Journey: Building a Production-Grade SIEM from Scratch**

---

## Overview

This document outlines the architecture I designed and implemented for SentryLab - a production SIEM deployment monitoring real infrastructure. This showcases:

- Multi-platform security monitoring (Linux, macOS, Windows)
- Distributed agent architecture
- Zero-trust networking solutions
- Docker container security monitoring
- Custom detection rule development

**Key Learning**: How to architect and deploy enterprise SIEM infrastructure from scratch.

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Internet-Exposed Servers"
        A1[Production Server 1<br/>Ubuntu 24.04<br/>9 Docker Containers]
        A2[Production Server 2<br/>Ubuntu 24.04<br/>10 Docker Containers]
    end

    subgraph "Zero-Trust VPN"
        VPN[Tailscale Mesh<br/>WireGuard-based<br/>Encrypted Tunnels]
    end

    subgraph "Homelab Environment"
        subgraph "Wazuh Stack (Docker Compose)"
            M[Wazuh Manager<br/>Event Processing<br/>Rule Engine]
            I[Wazuh Indexer<br/>OpenSearch<br/>Log Storage]
            D[Wazuh Dashboard<br/>Web Interface<br/>Visualization]
        end

        A3[Development Workstation<br/>macOS]
    end

    A1 -->|Encrypted Agent| VPN
    A2 -->|Encrypted Agent| VPN
    A3 -->|Encrypted Agent| VPN
    VPN -->|Tunnel| M

    M -->|Events| I
    I -->|Query| D

    style A1 fill:#ff6b6b
    style A2 fill:#ff6b6b
    style M fill:#4ecdc4
    style I fill:#45b7d1
    style D fill:#96ceb4
    style VPN fill:#ffeaa7
```

**What I Learned**:
- How to design distributed SIEM architecture
- Solving remote agent connectivity without port forwarding
- Scaling considerations for log ingestion
- Security best practices for monitoring infrastructure

---

## Core Components

### 1. Wazuh Manager (Central Brain)

**What It Does**:
- Receives events from all agents
- Parses logs using decoders
- Evaluates events against 300+ detection rules
- Generates security alerts
- Coordinates file integrity monitoring

**My Configuration**:
```yaml
# Docker Compose
wazuh-manager:
  image: wazuh/wazuh-manager:4.9.2
  ports:
    - "1514:1514"  # Agent events (TCP)
    - "1515:1515"  # Agent registration (TCP)
    - "55000:55000"  # API
  volumes:
    - wazuh_etc:/var/ossec/etc
    - wazuh_logs:/var/ossec/logs
    - wazuh_queue:/var/ossec/queue
```

**Custom Rules I Created**:
- 6 Docker security detection rules
- SSH brute force detection
- Container restart failure monitoring
- Privileged container alerts
- DNS configuration issue detection

---

### 2. Wazuh Indexer (Log Storage)

**What It Does**:
- Stores all security events
- Indexes logs for fast searching
- Provides query API for dashboard
- Manages data retention (90 days)

**My Configuration**:
```yaml
wazuh-indexer:
  image: wazuh/wazuh-indexer:4.9.2
  ports:
    - "9200:9200"  # HTTPS API
  environment:
    - "OPENSEARCH_JAVA_OPTS=-Xms2g -Xmx2g"  # JVM heap
  volumes:
    - wazuh-indexer-data:/var/lib/wazuh-indexer
```

**Performance**:
- ~1,000 events/day ingestion
- 90-day retention
- <500ms query response time

---

### 3. Wazuh Dashboard (SOC Interface)

**What It Does**:
- Real-time security event visualization
- Agent management
- Compliance reporting (PCI DSS, GDPR)
- Threat hunting interface

**Features I Use**:
- Security Events module
- Docker security dashboard (custom)
- Integrity Monitoring (FIM)
- Vulnerability Detection
- Threat Hunting

---

### 4. Wazuh Agents (Endpoint Monitoring)

**Deployed On**:
- 2x Ubuntu 24.04 servers (internet-exposed)
- 1x macOS workstation (development)

**What Agents Monitor**:
```xml
<!-- Agent Configuration Excerpt -->
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>  <!-- SSH authentication -->
</localfile>

<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/syslog</location>  <!-- Docker events -->
</localfile>

<syscheck>
  <directories check_all="yes">/etc</directories>  <!-- File integrity -->
  <directories check_all="yes">/usr/bin,/usr/sbin</directories>
</syscheck>

<rootcheck>
  <system_audit>/var/ossec/etc/shared/rootkit_files.txt</system_audit>
</rootcheck>
```

**What I Learned**:
- Multi-platform agent deployment (APT, PKG, MSI)
- Log collection strategies
- Performance tuning (queue sizes, intervals)
- Agent authentication and key management

---

## Network Architecture Challenge

### The Problem

**Scenario**: Homelab Wazuh manager on private network (192.168.0.0/16), agents on public internet servers.

**Challenges**:
- Manager not accessible from internet
- No static public IP for homelab
- Don't want to expose manager via port forwarding
- NAT traversal issues

### The Solution: Tailscale VPN + Subnet Routing

```mermaid
graph LR
    subgraph "Public Internet"
        A[Server 1<br/>Public IP]
        B[Server 2<br/>Public IP]
    end

    subgraph "Tailscale VPN Mesh"
        TS[Tailscale<br/>Coordination]
    end

    subgraph "Private Homelab"
        C[Homelab<br/>192.168.x.x]
        D[Wazuh Manager<br/>172.20.0.10]
    end

    A -->|WireGuard<br/>Encrypted| TS
    B -->|WireGuard<br/>Encrypted| TS
    C -->|WireGuard<br/>Encrypted| TS

    TS -->|Mesh Network| A
    TS -->|Mesh Network| B
    TS -->|Mesh Network| C

    C -->|Advertises<br/>192.168.0.0/16| D

    style TS fill:#ffeaa7
    style C fill:#74b9ff
```

**How I Solved It**:

1. **Installed Tailscale** on all nodes (agents + manager host)
2. **Enabled subnet routing** on homelab:
   ```bash
   # Advertise private subnet to VPN
   tailscale up --advertise-routes=192.168.0.0/16 --accept-routes
   ```
3. **Configured agents** to connect via VPN:
   ```xml
   <server>
     <address>192.168.x.x</address>  <!-- Manager's private IP -->
     <port>1514</port>
     <protocol>tcp</protocol>
   </server>
   ```

**Results**:
- ✅ Zero port forwarding required
- ✅ End-to-end encryption (WireGuard)
- ✅ ~18ms latency (acceptable)
- ✅ Works behind NAT/CGNAT
- ✅ Automatic reconnection on network changes

**What I Learned**:
- Zero-trust networking principles
- VPN mesh architecture vs hub-and-spoke
- Subnet routing concepts
- WireGuard protocol advantages

---

## Docker Security Monitoring

**Challenge**: Monitor 19 production Docker containers for security issues.

### My Implementation

**1. Native Integration Approach**

Instead of complex custom event streaming, I leveraged Docker's built-in logging to `journald` and `syslog`:

```xml
<!-- Agent Configuration -->
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/syslog</location>
</localfile>
```

**2. Custom Detection Rules**

Extended Wazuh's built-in Docker rules (86000-86999):

```xml
<!-- Container Restart Failure Detection -->
<rule id="100050" level="7">
  <if_sid>86001</if_sid>  <!-- Docker info messages -->
  <match>ShouldRestart failed|restart canceled</match>
  <description>Docker: Container restart failed</description>
  <group>docker,availability,</group>
</rule>

<!-- Multiple Failures = Crash Loop -->
<rule id="100051" level="9" frequency="3" timeframe="300">
  <if_matched_sid>100050</if_matched_sid>
  <description>Docker: Multiple container failures - crash loop detected</description>
  <group>docker,availability,service_degradation,</group>
</rule>

<!-- DNS Configuration Issues -->
<rule id="100070" level="5">
  <if_sid>86001</if_sid>
  <match>No non-localhost DNS nameservers</match>
  <description>Docker: DNS configuration issue detected</description>
  <group>docker,networking,</group>
</rule>
```

**3. Docker Wodle (Container Inventory)**

Configured Docker wodle for container metadata:

```xml
<wodle name="docker-listener">
  <interval>1m</interval>
  <attempts>5</attempts>
  <run_on_start>yes</run_on_start>
  <disabled>no</disabled>
</wodle>
```

**What I Learned**:
- Native integration > custom solutions
- Wazuh decoder system architecture
- Rule chaining with `if_sid`
- Frequency-based anomaly detection
- When to use platform features vs building custom tools

**Results**:
- 19 containers monitored
- ~1,000 Docker events/day analyzed
- Container restart failures detected
- DNS issues automatically alerted
- Privileged container monitoring (future)

---

## Data Flow: Event to Alert

```mermaid
sequenceDiagram
    participant Agent as Wazuh Agent<br/>(Server 1)
    participant VPN as Tailscale VPN
    participant Manager as Wazuh Manager
    participant Rules as Rule Engine
    participant Index as Wazuh Indexer
    participant Dash as Dashboard

    Agent->>Agent: 1. Monitor /var/log/auth.log
    Agent->>Agent: 2. Detect SSH failure
    Agent->>VPN: 3. Send event (encrypted)
    VPN->>Manager: 4. Decrypt & forward
    Manager->>Manager: 5. Decode log (sshd decoder)
    Manager->>Rules: 6. Evaluate against rules
    Rules->>Rules: 7. Check threshold (8 in 120s)
    Rules->>Manager: 8. Generate alert (Level 10)
    Manager->>Index: 9. Ship via Filebeat
    Index->>Index: 10. Index document
    Dash->>Index: 11. Query events
    Index->>Dash: 12. Return results
    Dash->>Dash: 13. Render in UI
```

**Detection Time**: <5 seconds from event to visible alert

---

## Production Metrics

**Current Deployment**:
- **Agents**: 3 active (Linux x2, macOS x1)
- **Containers Monitored**: 19 production containers
- **Event Volume**: ~1,000 events/day
- **Storage Used**: ~5GB (90-day retention)
- **SSH Attacks Detected**: 693 in 24 hours
- **Detection Rules**: 300+ built-in, 6 custom Docker rules
- **Uptime**: 99.9%

---

## Key Technical Challenges & Solutions

### Challenge 1: Agent Version Mismatch

**Problem**: Agents failing to connect with "Incompatible version" error.

**Root Cause**: Mixed Wazuh 4.8.x and 4.9.x versions.

**Solution**:
```bash
# Standardized on 4.9.2 across all components
WAZUH_MANAGER="192.168.x.x" apt-get install wazuh-agent=4.9.2-1
```

**Learning**: Version compatibility critical in distributed systems.

---

### Challenge 2: Docker Rule Syntax

**Problem**: Custom rules with `<field name="docker.Action">` failing with "Field is static" error.

**Root Cause**: Misunderstanding Wazuh's JSON decoder vs field matching.

**Solution**: Used `<if_sid>` chaining with `<match>` on raw log text instead:
```xml
<rule id="100050" level="7">
  <if_sid>86001</if_sid>  <!-- Extend built-in Docker rule -->
  <match>ShouldRestart failed</match>
  <description>Docker: Container restart failed</description>
</rule>
```

**Learning**: Read documentation thoroughly, use platform idioms.

---

### Challenge 3: Manager Not Receiving Events

**Problem**: Agents connected but no events flowing.

**Root Cause**: `syslog` not being monitored on agents.

**Solution**: Added `<localfile>` configuration:
```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/syslog</location>
</localfile>
```

**Learning**: Verify log sources explicitly in agent config.

---

## Security Best Practices Implemented

**Authentication**:
- ✅ Changed all default passwords
- ✅ TLS encryption for agent communication
- ✅ Certificate-based indexer auth
- ⚠️ MFA not yet implemented (roadmap)

**Network Security**:
- ✅ Zero-trust VPN (Tailscale)
- ✅ No public exposure of manager ports
- ✅ Encrypted agent communication
- ✅ Firewall rules on all servers

**Access Control**:
- ✅ Dashboard access restricted to VPN
- ✅ Role-based access control (RBAC)
- ✅ Audit logging enabled

**Data Protection**:
- ✅ 90-day log retention
- ✅ Daily backups (automated)
- ⚠️ At-rest encryption (roadmap)

---

## Configuration Management

**Infrastructure as Code**:
```bash
sentry-lab/
├── docker-compose.yml        # Full stack definition
├── .env.example              # Environment template
├── config-examples/
│   ├── ossec.conf           # Manager configuration
│   ├── agent-ossec.conf     # Agent template
│   └── custom-rules.xml     # Detection rules
```

**Version Control**:
- All configurations in Git
- GitOps workflow for changes
- Automated backup scripts

**Deployment Time**: <30 minutes for complete stack

---

## Lessons Learned

### Technical Skills Gained

1. **SIEM Architecture**: Understanding distributed monitoring systems
2. **Network Engineering**: VPN mesh networks, subnet routing, NAT traversal
3. **Container Security**: Docker logging, event monitoring, security best practices
4. **Rule Development**: Custom detection rule creation, correlation, frequency analysis
5. **Linux Administration**: Multi-platform agent deployment, log management
6. **Troubleshooting**: Systematic debugging of distributed systems

### Design Principles Applied

1. **Simplicity**: Use native features over custom solutions
2. **Defense in Depth**: Multiple layers of security controls
3. **Zero Trust**: Encrypted VPN for all communication
4. **Observability**: Comprehensive logging and monitoring
5. **Automation**: Infrastructure as Code, automated backups

### What I'd Do Differently

1. **Start with smaller scope**: Tried to implement too many features at once
2. **Test in lab first**: Some production troubleshooting could have been avoided
3. **Document as I go**: Retrospective documentation harder than incremental
4. **Read docs fully**: Several issues from skimming instead of reading thoroughly

---

## Scalability Considerations

**Current**: Single-node deployment

**Scaling Path**:

1. **50-100 agents**: Current architecture sufficient
2. **100-500 agents**: Add manager workers (cluster mode)
3. **500+ agents**: Multi-node indexer cluster, load balancing
4. **High availability**: 3-node manager + indexer clusters, geographic redundancy

**Cost Analysis**:
- Current: ~$15/month (2 VPS + homelab power)
- Commercial SIEM: $150-300/month for equivalent
- **Savings**: ~90% vs commercial solutions

---

## Technology Stack

| Component | Technology | Why I Chose It |
|-----------|-----------|----------------|
| SIEM Platform | Wazuh 4.9.2 | Open source, enterprise features, active development |
| Log Storage | OpenSearch | Powerful search, proven scalability, Wazuh integration |
| VPN | Tailscale | Zero-trust, easy setup, WireGuard performance |
| Container Runtime | Docker | Industry standard, great for learning |
| OS | Ubuntu 24.04 LTS | Stable, well-documented, 5-year support |

---

## Future Roadmap

### Phase 1: Enhanced Monitoring
- [ ] Email/Slack alert integration
- [ ] Active response automation (IP blocking)
- [ ] fail2ban integration across all agents
- [ ] Privileged container detection rules

### Phase 2: Advanced Features
- [ ] Threat intelligence feeds (MISP integration)
- [ ] SOAR workflows (n8n automation)
- [ ] Machine learning anomaly detection
- [ ] Multi-factor authentication (MFA)

### Phase 3: High Availability
- [ ] 3-node manager cluster
- [ ] Multi-node indexer cluster
- [ ] Geographic redundancy
- [ ] Automated failover testing

---

## References & Learning Resources

**Official Documentation**:
- Wazuh: https://documentation.wazuh.com/
- OpenSearch: https://opensearch.org/docs/
- Tailscale: https://tailscale.com/kb/

**Learning Resources**:
- MITRE ATT&CK Framework: https://attack.mitre.org/
- PCI DSS Compliance: https://www.pcisecuritystandards.org/
- Wazuh Community: https://groups.google.com/g/wazuh

**My Learning Path**:
1. Started with basic Wazuh manager deployment
2. Added first agent (Ubuntu server)
3. Tackled networking challenge (Tailscale solution)
4. Implemented Docker monitoring (custom rules)
5. Created incident response playbook
6. Built this portfolio documentation

---

## Conclusion

SentryLab demonstrates my ability to:

✅ Design and deploy enterprise security infrastructure
✅ Solve complex networking challenges
✅ Develop custom security detection rules
✅ Manage distributed systems at scale
✅ Document technical implementations professionally

**This is a living project** - continuously improved and expanded as I learn new techniques.

---

**Last Updated**: 2025-11-14
**Version**: 1.0
**Author**: Carl-Frederic Nickell

*This is an educational portfolio project showcasing security engineering skills for potential employers and the security community.*
