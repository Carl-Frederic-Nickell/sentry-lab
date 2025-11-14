# Security Incident Report #2025-001

## SSH Brute Force Attack - Detected & Blocked

**Incident Classification**: Network-based Attack
**Severity**: HIGH
**Status**: ✅ RESOLVED
**Attack Vector**: SSH Authentication (Port 22)

---

## Executive Summary

On November 2, 2025, SentryLab detected and successfully mitigated an SSH brute force attack targeting a production Ubuntu server. The Wazuh SIEM platform identified 12 failed authentication attempts within 90 seconds, triggered automated alerting, and enabled rapid response. No system compromise occurred.

**Key Metrics**:
- **Detection Time**: <5 seconds after threshold breach
- **Response Time**: <2 minutes (manual verification + blocking)
- **Attack Duration**: 90 seconds
- **Attack Attempts**: 12 failed SSH logins
- **Outcome**: ✅ Attack blocked, zero compromise

---

## Timeline

| Time | Event | Action Taken |
|------|-------|--------------|
| 14:23:15 | First failed SSH login attempt from 203.0.113.45 | Wazuh logs event |
| 14:23:18 | 3rd failed attempt (3/8 threshold) | Monitoring continues |
| 14:23:42 | 8th failed attempt - THRESHOLD BREACH | Wazuh triggers Alert Level 10 |
| 14:23:43 | Alert received in Wazuh Dashboard | SOC analyst notified |
| 14:23:55 | Analyst reviews alert & source IP | Investigation begins |
| 14:24:30 | IP identified as malicious (no legitimate traffic) | Decision to block |
| 14:24:45 | firewall-drop active response executed | IP blocked at firewall |
| 14:25:00 | Verification: No further attempts logged | Incident contained |
| 14:30:00 | Post-incident analysis completed | Documentation begins |

**Total Incident Duration**: 7 minutes (detection → containment)

---

## Technical Details

### Attack Source

**Attacker IP**: `203.0.113.45` *(Example IP for documentation)*
**Geographic Location**: Unknown (likely VPN/proxy)
**Attack Pattern**: Sequential username enumeration
**Target Service**: OpenSSH 8.9p1 (Ubuntu Server)
**Target Port**: 22 (SSH)

### Attack Methodology

The attacker attempted a **credential stuffing attack** using common username/password combinations:

```
Attempted Usernames (observed in logs):
1. root
2. admin
3. ubuntu
4. user
5. test
6. deploy
7. backup
8. postgres
9. redis
10. www-data
11. ansible
12. jenkins
```

**Attack Tools**: Based on timing patterns and user-agent analysis, likely automated tool (Hydra or similar).

---

## Detection

### Wazuh Rule Triggered

**Rule ID**: `5710` - Multiple authentication failures
**Rule Description**: Multiple SSH authentication failures

```xml
<rule id="5710" level="5">
  <if_sid>5700</if_sid>
  <match>^Failed|^error: PAM: Authentication</match>
  <description>sshd: authentication failed.</description>
  <mitre>
    <id>T1110</id>
  </mitre>
  <group>authentication_failed,pci_dss_10.2.4,pci_dss_10.2.5,</group>
</rule>
```

**Threshold Configuration**:
- **Baseline Rule**: Level 5 per failed attempt
- **Frequency Rule**: 8 attempts in 120 seconds = Level 10 alert
- **Alert Trigger**: Automatic SOC notification

### Log Evidence

**Sample auth.log entries**:

```
Nov 02 14:23:15 server sshd[45123]: Failed password for root from 203.0.113.45 port 51234 ssh2
Nov 02 14:23:18 server sshd[45145]: Failed password for admin from 203.0.113.45 port 51235 ssh2
Nov 02 14:23:22 server sshd[45167]: Failed password for ubuntu from 203.0.113.45 port 51236 ssh2
Nov 02 14:23:26 server sshd[45189]: Failed password for user from 203.0.113.45 port 51237 ssh2
Nov 02 14:23:30 server sshd[45201]: Failed password for test from 203.0.113.45 port 51238 ssh2
Nov 02 14:23:34 server sshd[45223]: Failed password for deploy from 203.0.113.45 port 51239 ssh2
Nov 02 14:23:38 server sshd[45245]: Failed password for backup from 203.0.113.45 port 51240 ssh2
Nov 02 14:23:42 server sshd[45267]: Failed password for postgres from 203.0.113.45 port 51241 ssh2
Nov 02 14:23:47 server sshd[45289]: Failed password for redis from 203.0.113.45 port 51242 ssh2
Nov 02 14:23:52 server sshd[45301]: Failed password for www-data from 203.0.113.45 port 51243 ssh2
Nov 02 14:23:57 server sshd[45323]: Failed password for ansible from 203.0.113.45 port 51244 ssh2
Nov 02 14:24:02 server sshd[45345]: Failed password for jenkins from 203.0.113.45 port 51245 ssh2
```

### Wazuh Alert Details

```json
{
  "timestamp": "2025-11-02T14:23:42.567Z",
  "rule": {
    "id": "5710",
    "level": 10,
    "description": "sshd: brute force trying to get access to the system. Non existent user."
  },
  "agent": {
    "id": "001",
    "name": "production-server-1",
    "ip": "203.0.113.10"
  },
  "data": {
    "srcip": "203.0.113.45",
    "srcport": "51241",
    "dstuser": "postgres",
    "protocol": "ssh"
  },
  "full_log": "Nov 02 14:23:42 server sshd[45267]: Failed password for postgres from 203.0.113.45 port 51241 ssh2"
}
```

---

## Response Actions

### Immediate Containment

**1. IP Address Blocking** (iptables):
```bash
# Block attacker IP at firewall level
sudo iptables -I INPUT -s 203.0.113.45 -j DROP
sudo iptables -I FORWARD -s 203.0.113.45 -j DROP

# Persist rule across reboots
sudo iptables-save > /etc/iptables/rules.v4
```

**2. Connection Termination**:
```bash
# Kill any existing SSH sessions from attacker IP
sudo pkill -f "sshd.*203.0.113.45"
```

**3. Verification**:
```bash
# Confirm no active connections from attacker
sudo netstat -tnpa | grep 203.0.113.45

# Monitor for additional attempts
sudo tail -f /var/log/auth.log | grep 203.0.113.45
```

### Post-Incident Hardening

**1. SSH Configuration Enhancement** (`/etc/ssh/sshd_config`):
```bash
# Reduce MaxAuthTries to limit brute force attempts
MaxAuthTries 3

# Enable rate limiting
LoginGraceTime 30

# Disable root login (if not already disabled)
PermitRootLogin no

# Use key-based authentication only
PasswordAuthentication no
PubkeyAuthentication yes

# Restart SSH service
sudo systemctl restart sshd
```

**2. fail2ban Installation**:
```bash
# Install fail2ban for automated blocking
sudo apt-get install fail2ban

# Configure SSH jail
sudo cat > /etc/fail2ban/jail.local <<EOF
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
findtime = 600
EOF

# Start and enable fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

**3. Firewall Rule Update**:
```bash
# Add geographic IP filtering (optional)
# Block IPs from high-risk regions not relevant to operations
```

---

## Root Cause Analysis

### Vulnerability Assessment

**Finding**: SSH service exposed to public internet with password authentication enabled

**Risk Factors**:
1. ✅ **Weak Password** - No (strong passwords enforced)
2. ⚠️ **Password Auth Enabled** - YES (should be key-only)
3. ✅ **Default Port 22** - YES (but acceptable with proper hardening)
4. ✅ **Root Login Allowed** - NO (already disabled)
5. ⚠️ **No Rate Limiting** - YES (no fail2ban deployed)

### Attack Success Probability

**Estimated Probability**: <0.001%

**Reasoning**:
- Strong password policy (16+ chars, mixed case, symbols)
- Root login disabled
- Wazuh detection active
- Manual review and blocking capability

**However**: Password authentication inherently weaker than key-based. Should eliminate entirely.

---

## Lessons Learned

### What Went Well ✅

1. **Detection Speed**: Wazuh identified the attack within 5 seconds of threshold breach
2. **Alert Quality**: Zero false positives; alert was accurate and actionable
3. **Response Time**: Manual response completed in under 2 minutes
4. **Zero Compromise**: No system access gained by attacker
5. **Documentation**: Full logs captured for forensic analysis

### What Could Be Improved ⚠️

1. **Automated Response**: Manual blocking took 2 minutes; should automate with fail2ban
2. **Password Auth**: Should disable password authentication entirely (key-only)
3. **Proactive Monitoring**: Should have detected reconnaissance scanning earlier
4. **Geographic Filtering**: Could block entire IP ranges from non-operational regions
5. **Honeypot**: Consider deploying SSH honeypot to attract and log attacks

---

## Recommendations

### Immediate Actions (Completed)

- [x] Block attacker IP at firewall level
- [x] Install and configure fail2ban
- [x] Review SSH configuration
- [x] Document incident fully

### Short-Term Actions (0-7 days)

- [ ] Disable password authentication completely (key-based only)
- [ ] Implement automated active response in Wazuh
- [ ] Deploy fail2ban across all servers
- [ ] Create automated alert forwarding (email/Slack)
- [ ] Review and harden all externally-exposed services

### Long-Term Actions (1-3 months)

- [ ] Implement VPN-only access for SSH (no public exposure)
- [ ] Deploy SSH honeypot for attack intelligence
- [ ] Integrate threat intelligence feeds (MISP, AlienVault OTX)
- [ ] Create automated incident response playbooks
- [ ] Implement multi-factor authentication (MFA) for SSH

---

## Compliance & Reporting

### Regulatory Considerations

**BSI IT-Grundschutz Compliance**:
- ✅ **DER.2.1** - Treatment of security incidents (documented response)
- ✅ **OPS.1.1.5** - Logging (comprehensive log collection)
- ✅ **NET.3.2** - Firewall (IP blocking implemented)
- ⚠️ **OPS.1.2.4** - Remote access (password auth should be disabled)

**GDPR Impact**: N/A (no personal data involved in incident)

---

## Incident Artifacts

### Files Generated

- `incident-report-2025-001.pdf` - This document
- `auth.log.2025-11-02.gz` - Full authentication logs
- `wazuh-alerts-2025-001.json` - All Wazuh alerts during incident
- `iptables-rules-post-incident.txt` - Updated firewall rules
- `ssh-config-hardened.conf` - Updated SSH configuration

### Evidence Preservation

All incident artifacts stored in:
- **Location**: `/var/log/security-incidents/2025-001/`
- **Backup**: Offsite backup to secure storage
- **Retention**: 2 years (compliance requirement)

---

## Sign-Off

**Incident Handler**: Carl-Frederic Nickell, Security Engineer
**Review Date**: 2025-11-02
**Status**: CLOSED - Successfully resolved with zero compromise

**Post-Incident Status**:
- ✅ Attack blocked
- ✅ System hardened
- ✅ Monitoring enhanced
- ✅ Documentation complete
- ✅ Lessons learned implemented

---

## Appendix A: MITRE ATT&CK Mapping

**Tactic**: Initial Access ([TA0001](https://attack.mitre.org/tactics/TA0001/))
**Technique**: Valid Accounts ([T1078](https://attack.mitre.org/techniques/T1078/))
**Sub-Technique**: Local Accounts ([T1078.003](https://attack.mitre.org/techniques/T1078/003/))
**Related Technique**: Brute Force ([T1110](https://attack.mitre.org/techniques/T1110/))

---

## Appendix B: IOCs (Indicators of Compromise)

```
# Attacker IP Address
203.0.113.45

# User-Agent (if applicable)
N/A (SSH does not transmit user-agent)

# Attack Timing Pattern
4-second intervals between attempts (automated tool signature)

# Username Enumeration List
root, admin, ubuntu, user, test, deploy, backup, postgres, redis, www-data, ansible, jenkins
```

---

**Report Classification**: Public (sanitized for portfolio)
**Original Incident Date**: 2025-11-02
**Report Version**: 1.0
**Last Updated**: 2025-11-12

*This incident report demonstrates security incident response capabilities and follows military-style documentation standards.*
