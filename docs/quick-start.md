# SentryLab Quick Start Guide

Get your production SIEM up and running in under 30 minutes.

---

## Prerequisites

- **Operating System**: Linux (Ubuntu 22.04+ recommended), macOS, or Windows with WSL2
- **Docker**: Version 20.10+
- **Docker Compose**: Version 2.0+
- **RAM**: 8GB minimum (16GB recommended)
- **Disk**: 50GB free space
- **Network**: Ports 1514, 1515, 5601, 9200, 55000 available

---

## Step 1: Clone Repository

```bash
git clone https://github.com/Carl-Frederic-Nickell/sentry-lab.git
cd sentry-lab
```

---

## Step 2: Configure Environment

```bash
# Copy environment template
cp .env.example .env

# Edit with your favorite editor
nano .env  # or vim, code, etc.
```

**Important**: Change ALL passwords in `.env`:
- `WAZUH_INDEXER_PASSWORD`
- `WAZUH_API_PASSWORD`
- `WAZUH_DASHBOARD_PASSWORD`

**Use strong passwords**: 16+ characters, mixed case, numbers, symbols

---

## Step 3: Generate SSL Certificates

```bash
# Generate self-signed certificates (development)
./scripts/generate-certs.sh

# OR: Use your own certificates (production)
# Copy to ./config/certs/
```

Required certificates:
- `root-ca.pem` - Certificate Authority
- `manager.pem`, `manager-key.pem` - Wazuh Manager
- `indexer.pem`, `indexer-key.pem` - Wazuh Indexer
- `dashboard.pem`, `dashboard-key.pem` - Wazuh Dashboard
- `admin.pem`, `admin-key.pem` - Admin certificate

---

## Step 4: Deploy Wazuh Stack

```bash
# Start all services
docker-compose up -d

# Monitor startup logs
docker-compose logs -f

# Wait for healthy status (1-2 minutes)
docker-compose ps
```

Expected output:
```
NAME                    STATUS         PORTS
sentry-lab-manager     healthy        1514-1515,55000
sentry-lab-indexer     healthy        9200
sentry-lab-dashboard   healthy        5601
```

---

## Step 5: Access Dashboard

**URL**: http://localhost:5601

**Login**:
- Username: `admin`
- Password: `<your WAZUH_INDEXER_PASSWORD from .env>`

**First Login**:
1. Dashboard loads (may take 30 seconds)
2. Navigate to **Management** → **Agents**
3. You should see "No agents connected" (normal for fresh install)

---

## Step 6: Deploy Your First Agent

### Ubuntu/Debian Server

```bash
# 1. Add Wazuh repository
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | \
  tee /etc/apt/sources.list.d/wazuh.list

apt-get update

# 2. Install agent (replace <MANAGER-IP> with your manager's IP)
WAZUH_MANAGER="<MANAGER-IP>" apt-get install wazuh-agent -y

# 3. Start agent
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent

# 4. Verify
systemctl status wazuh-agent
```

### macOS

```bash
# 1. Download agent
curl -LO https://packages.wazuh.com/4.x/macos/wazuh-agent-4.9.2-1.arm64.pkg

# 2. Install
sudo installer -pkg wazuh-agent-4.9.2-1.arm64.pkg -target /

# 3. Configure manager IP
sudo sed -i '' 's/MANAGER_IP/<YOUR-MANAGER-IP>/g' /Library/Ossec/etc/ossec.conf

# 4. Start
sudo /Library/Ossec/bin/wazuh-control start
```

### Windows

```powershell
# Run PowerShell as Administrator

# 1. Download agent
Invoke-WebRequest -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.9.2-1.msi" -OutFile "wazuh-agent.msi"

# 2. Install
.\wazuh-agent.msi /q WAZUH_MANAGER="<MANAGER-IP>" WAZUH_AGENT_NAME="<HOSTNAME>"

# 3. Start service
NET START WazuhSvc
```

---

## Step 7: Verify Agent Connection

**Via Dashboard**:
1. Login to http://localhost:5601
2. Go to **Agents** section
3. You should see your agent listed as "Active"

**Via Command Line**:
```bash
docker exec sentry-lab-manager /var/ossec/bin/agent_control -l
```

Expected output:
```
Wazuh agent_control. List of available agents:
   ID: 000, Name: wazuh-manager (server), IP: 127.0.0.1, Active/Local
   ID: 001, Name: <your-agent-name>, IP: any, Active
```

---

## Step 8: Explore Security Events

**Dashboard Navigation**:
1. **Security Events**: Real-time security event stream
2. **Integrity Monitoring**: File changes detected
3. **Vulnerability Detection**: Known vulnerabilities in packages
4. **Compliance**: CIS benchmarks, PCI DSS, GDPR
5. **Agents**: Agent management and deployment

**Sample Queries**:
- View all SSH authentication failures: Search "sshd: authentication failed"
- File integrity changes: Navigate to **Integrity Monitoring** → **Events**
- Recent alerts: **Security Events** → Last 24 hours

---

## Common Issues & Solutions

### Dashboard won't load

**Problem**: White screen or endless loading
**Solution**:
```bash
# Check all services are healthy
docker-compose ps

# Check indexer health
curl -k -u admin:<password> https://localhost:9200/_cluster/health?pretty

# Restart dashboard if needed
docker-compose restart wazuh-dashboard
```

### Agent shows as "Disconnected"

**Problem**: Agent installed but not showing as active
**Solution**:
```bash
# On agent machine, check logs
tail -f /var/ossec/logs/ossec.log

# Common causes:
# 1. Firewall blocking ports 1514, 1515
# 2. Wrong manager IP in ossec.conf
# 3. Network connectivity issues

# Fix firewall
sudo ufw allow 1514/tcp
sudo ufw allow 1515/tcp

# Restart agent
sudo systemctl restart wazuh-agent
```

### "Indexer not reachable" error

**Problem**: Manager can't connect to indexer
**Solution**:
```bash
# Check indexer is running
docker logs sentry-lab-indexer

# Check network connectivity
docker exec sentry-lab-manager curl -k https://wazuh-indexer:9200

# Verify SSL certificates are present
docker exec sentry-lab-manager ls -la /etc/ssl/
```

---

## Next Steps

✅ **Deployed**: Wazuh stack running
✅ **Connected**: First agent reporting
🎯 **Now**:

1. **Deploy more agents**: Repeat Step 6 for all systems
2. **Configure monitoring**: Add custom rules (see `/config-examples/custom-rules.xml`)
3. **Set up alerts**: Configure email/Slack notifications
4. **Review security events**: Explore dashboard and tune detection rules
5. **Read documentation**: Check `/docs/architecture.md` for deep dive

---

## Production Checklist

Before going to production:

- [ ] Change ALL default passwords
- [ ] Use valid SSL certificates (not self-signed)
- [ ] Configure external SSO (Authentik, Keycloak)
- [ ] Set up automated backups
- [ ] Enable email/Slack alerts
- [ ] Review and tune detection rules
- [ ] Document your agent deployment
- [ ] Set up monitoring for Wazuh itself (Prometheus/Grafana)
- [ ] Restrict dashboard access (firewall/VPN)
- [ ] Enable MFA for dashboard access
- [ ] Create backup admin account
- [ ] Document incident response procedures

---

## Getting Help

- **Official Docs**: https://documentation.wazuh.com/
- **Community Forum**: https://groups.google.com/g/wazuh
- **GitHub Issues**: https://github.com/Carl-Frederic-Nickell/sentry-lab/issues
- **Wazuh Slack**: https://wazuh.com/community/join-us-on-slack/

---

**Congratulations!** Your SentryLab SIEM is now operational.

Time to deployment: ~30 minutes
Status: ✅ Production Ready
Next: Deploy agents and tune detection rules

*"Guard duty starts now."*
