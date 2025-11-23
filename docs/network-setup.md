# Network Setup Guide: Solving Remote Agent Connectivity

**The Challenge**: How do you connect Wazuh agents on public cloud servers to a manager running in a private homelab?

This guide documents my solution using **Tailscale VPN with subnet routing** - a zero-trust approach that avoids port forwarding and works behind NAT/CGNAT.

---

## The Problem

### Scenario

**Homelab Setup**:
- Wazuh Manager running on homelab server
- Private network: `192.168.1.0/24` (example)
- No static public IP
- Behind residential ISP router (NAT)

**Remote Agents**:
- Public cloud VPS servers (Hetzner, AWS, DigitalOcean, etc.)
- Public IPs: `203.0.113.10`, `203.0.113.20` (example IPs)
- Need to connect to Wazuh Manager on ports 1514/1515

**The Challenge**:
```
❌ Cloud agents can't reach 192.168.1.x (private network)
❌ Port forwarding opens security holes
❌ Dynamic public IP makes configuration fragile
❌ NAT traversal issues
❌ No control over ISP firewall
```

---

## Traditional Solutions (and Why I Didn't Use Them)

### Option 1: Port Forwarding

```
Internet → ISP Router → Port 1514/1515 → Homelab Manager
```

**Why I Avoided This**:
- ❌ Exposes SIEM manager directly to internet
- ❌ Requires static public IP (expensive) or DDNS (unreliable)
- ❌ ISP may block or restrict ports
- ❌ Single point of failure
- ❌ Violates zero-trust principles

### Option 2: Cloud-Hosted Manager

```
Internet → Cloud VPS (Manager) → Agents
```

**Why I Avoided This**:
- ❌ Monthly costs for VPS ($20-50/month)
- ❌ Storage costs for log retention
- ❌ Homelab hardware sits unused
- ❌ Less control over infrastructure

### Option 3: Site-to-Site VPN

```
Homelab ←→ VPN Server ←→ Cloud Agents
```

**Why I Avoided This**:
- ❌ Complex setup (OpenVPN/IPSec configuration)
- ❌ Requires VPN server infrastructure
- ❌ Manual certificate management
- ❌ Difficult to add/remove nodes dynamically

---

## My Solution: Tailscale + Subnet Routing

### What is Tailscale?

**Tailscale** is a zero-trust VPN built on WireGuard. It creates a secure mesh network where every node can reach every other node directly.

**Key Features**:
- WireGuard encryption (ChaCha20Poly1305)
- NAT traversal (STUN/DERP fallback)
- Dynamic peer discovery
- No central VPN server to manage
- Free for personal use (up to 100 devices)

### How Subnet Routing Works

**Concept**: One Tailscale node can advertise an entire subnet to the VPN, making private IPs reachable from anywhere.

```mermaid
graph TB
    subgraph "Public Internet"
        A[Cloud Server 1<br/>203.0.113.10<br/>Tailscale: 100.64.0.2]
        B[Cloud Server 2<br/>203.0.113.20<br/>Tailscale: 100.64.0.3]
    end

    subgraph "Tailscale Mesh VPN"
        TS[Tailscale<br/>Control Plane<br/>Coordination Server]
    end

    subgraph "Private Homelab<br/>192.168.1.0/24"
        C[Homelab Server<br/>192.168.1.5<br/>Tailscale: 100.64.0.4]
        M[Wazuh Manager<br/>Docker: 172.20.0.10]
    end

    A -.->|Register| TS
    B -.->|Register| TS
    C -.->|Register +<br/>Advertise 192.168.1.0/24| TS

    A -->|Encrypted Tunnel| C
    B -->|Encrypted Tunnel| C

    C -->|Docker Network| M

    style TS fill:#ffeaa7
    style C fill:#74b9ff
    style M fill:#4ecdc4
```

**How It Works**:
1. Homelab server **advertises** `192.168.1.0/24` subnet to Tailscale
2. Cloud agents **accept routes** and get routing table updated
3. Agent traffic to `192.168.1.x` automatically routes through Tailscale tunnel
4. Homelab server forwards to Docker network where Manager lives

---

## Step-by-Step Implementation

### Step 1: Install Tailscale on All Nodes

**Ubuntu/Debian** (Cloud Servers + Homelab):
```bash
# Add Tailscale repository
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/focal.gpg | sudo apt-key add -
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/focal.list | sudo tee /etc/apt/sources.list.d/tailscale.list

# Install
sudo apt-get update
sudo apt-get install tailscale

# Start service
sudo systemctl enable --now tailscaled
```

**macOS**:
```bash
# Install via Homebrew
brew install tailscale

# Or download from https://tailscale.com/download
```

**Verify Installation**:
```bash
tailscale version
# Expected: tailscale 1.56.1 or later
```

### Step 2: Authenticate Nodes

**On Each Node**:
```bash
sudo tailscale up
```

This will output a URL:
```
To authenticate, visit: https://login.tailscale.com/a/xxxxx
```

1. Open URL in browser
2. Log in with your Tailscale account (Google/Microsoft/GitHub SSO)
3. Approve device

**Check Status**:
```bash
tailscale status
```

Expected output:
```
100.64.0.2  cloud-server-1      user@      linux   -
100.64.0.3  cloud-server-2      user@      linux   -
100.64.0.4  homelab-server      user@      linux   -
```

### Step 3: Enable Subnet Routing on Homelab

**On Homelab Server**:
```bash
# Enable IP forwarding (required for routing)
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# Advertise private subnet to VPN
sudo tailscale up --advertise-routes=192.168.1.0/24 --accept-routes
```

**Note**: In my setup, I advertised `192.168.1.0/24` where the Wazuh Manager resides. Adjust the subnet to match your network architecture.

### Step 4: Approve Subnet Routes (Tailscale Admin Console)

1. Go to https://login.tailscale.com/admin/machines
2. Find your homelab server
3. Click the `...` menu → **Edit route settings**
4. Check the box for `192.168.1.0/24`
5. Click **Save**

![Tailscale Route Approval](https://tailscale.com/kb/1019/subnets/subnet-routes-approval.png)

### Step 5: Enable Route Acceptance on Agents

**On Cloud Servers**:
```bash
sudo tailscale up --accept-routes
```

This tells the agent to accept advertised routes from other nodes.

**Verify Routing**:
```bash
# Check routing table
ip route show | grep 192.168.1

# Expected output:
192.168.1.0/24 via 100.64.0.4 dev tailscale0
```

### Step 6: Configure Wazuh Agents

**On Cloud Servers** (`/var/ossec/etc/ossec.conf`):
```xml
<ossec_config>
  <client>
    <server>
      <!-- Use Wazuh Manager's PRIVATE IP -->
      <address>192.168.1.5</address>
      <port>1514</port>
      <protocol>tcp</protocol>
    </server>
  </client>
</ossec_config>
```

**Restart Agent**:
```bash
sudo systemctl restart wazuh-agent
```

### Step 7: Verify Connectivity

**Test from Agent**:
```bash
# Ping manager through VPN
ping 192.168.1.5

# Test Wazuh port
telnet 192.168.1.5 1514
```

**Check Agent Status** (on Manager):
```bash
docker exec sentry-lab-manager /var/ossec/bin/agent_control -l
```

Expected output:
```
Wazuh agent_control. List of available agents:
   ID: 000, Name: wazuh-manager (server), IP: 127.0.0.1, Active/Local
   ID: 001, Name: cloud-server-1, IP: any, Active
   ID: 002, Name: cloud-server-2, IP: any, Active
```

---

## Troubleshooting

### Agent Shows "Disconnected"

**Check Tailscale Status**:
```bash
# On agent
tailscale status

# Should show homelab server as reachable
100.64.0.4  homelab-server  user@  linux  -
```

**Test Connectivity**:
```bash
# Ping manager's private IP
ping 192.168.1.5

# If fails: routing not working
# If succeeds: check Wazuh configuration
```

**Check Route Acceptance**:
```bash
# Verify routes are accepted
ip route show | grep 192.168.1

# If missing, re-run:
sudo tailscale up --accept-routes
```

### "Connection Refused" on Port 1514

**Check Wazuh Manager is Listening**:
```bash
# On homelab
docker exec sentry-lab-manager netstat -tlnp | grep 1514

# Expected: LISTEN on 1514
```

**Check Firewall on Homelab**:
```bash
# Allow Tailscale subnet
sudo ufw allow from 192.168.1.0/24 to any port 1514
sudo ufw allow from 100.64.0.0/10 to any port 1514
```

### High Latency

**Check Tailscale Path**:
```bash
tailscale status

# Look for "relay" vs "direct"
100.64.0.4  homelab-server  user@  linux  relay "fra"
# "relay" = using DERP relay (slower)

100.64.0.4  homelab-server  user@  linux  direct
# "direct" = peer-to-peer (faster)
```

**Optimize for Direct Connections**:
```bash
# Ensure UDP is not blocked on homelab
sudo ufw allow 41641/udp  # WireGuard port
```

---

## Network Diagram

### Before Tailscale (❌ Doesn't Work)

```
Cloud Agent (203.0.113.10)
           |
           | Tries to reach 192.168.1.5
           ↓
        INTERNET
           |
           ↓
    ISP Router (NAT)
           |
           | Private network not routable
           ↓
  Homelab (192.168.1.5) ← Wazuh Manager

❌ Connection fails: 192.168.1.5 is not reachable from internet
```

### After Tailscale (✅ Works)

```
Cloud Agent (203.0.113.10)
  Tailscale IP: 100.64.0.2
           |
           | Connect to 192.168.1.5
           ↓
    Tailscale Control Plane
    (Coordination Server)
           |
           | Route via 100.64.0.4
           ↓
Homelab Server (192.168.1.5)
  Tailscale IP: 100.64.0.4
  Advertises: 192.168.1.0/24
           |
           | Forward to Docker network
           ↓
   Wazuh Manager (172.20.0.10)

✅ Connection succeeds: Traffic encrypted & routed through Tailscale
```

---

## Security Considerations

### Encryption

**All Tailscale traffic is encrypted**:
- Protocol: WireGuard
- Cipher: ChaCha20Poly1305
- Key Exchange: Noise protocol framework
- Key Rotation: Automatic

**No Plaintext Traffic**:
- Even if ISP monitors traffic, only encrypted packets visible
- No man-in-the-middle attacks possible

### Authentication

**Device Authentication**:
- Each device must be approved via Tailscale admin console
- Requires SSO login (Google/GitHub/Microsoft)
- Devices can be revoked instantly

**Access Control Lists (ACLs)**:
```json
{
  "acls": [
    {
      "action": "accept",
      "src": ["cloud-server-1", "cloud-server-2"],
      "dst": ["homelab-server:1514", "homelab-server:1515"]
    }
  ]
}
```

### Network Segmentation

**Principle**: Only advertise subnets that need to be accessed.

**Good**:
```bash
# Only advertise Wazuh Manager subnet
tailscale up --advertise-routes=192.168.1.0/24
```

**Bad**:
```bash
# DON'T advertise entire homelab
tailscale up --advertise-routes=192.168.0.0/16
```

---

## Performance Metrics

**My Experience**:

| Metric | Value |
|--------|-------|
| Latency (cloud to homelab) | ~18ms average |
| Connection Type | Direct (peer-to-peer) 90% of time |
| Bandwidth Overhead | <5% (WireGuard is efficient) |
| Agent Event Latency | <5 seconds (end-to-end) |
| Connection Stability | 99.9% uptime |

**Latency Comparison**:
- Direct connection: 10-20ms
- DERP relay (fallback): 50-150ms
- Traditional VPN (OpenVPN): 30-100ms

---

## Cost Analysis

**Tailscale Pricing**:
- Personal use: FREE (up to 100 devices)
- Team plan: $6/user/month (optional, for larger teams)
- Enterprise: Custom pricing

**My Setup**:
- 3 devices (2 cloud agents + 1 homelab)
- Total cost: **$0/month**

**Savings vs Alternatives**:
- Cloud-hosted manager: $20-50/month
- Static IP for port forwarding: $5-15/month
- Commercial VPN service: $10-20/month

**Total Savings**: ~$35-85/month

---

## Alternatives Considered

### 1. WireGuard (Self-Hosted)

**Pros**:
- Open source
- Full control
- No third-party dependency

**Cons**:
- Manual configuration (complex)
- Static IP required for VPN server
- Manual key management
- No automatic NAT traversal

**Why Tailscale Won**: Automation and ease of use.

### 2. ZeroTier

**Pros**:
- Similar to Tailscale
- Also free for personal use
- Good NAT traversal

**Cons**:
- Slower in my testing
- Less intuitive UI
- Smaller community

**Why Tailscale Won**: Better performance and documentation.

### 3. OpenVPN

**Pros**:
- Industry standard
- Widely supported
- Lots of tutorials

**Cons**:
- Complex setup
- Requires VPN server infrastructure
- Certificate management burden
- Slower than WireGuard

**Why Tailscale Won**: Modern protocol (WireGuard) and zero config.

---

## Lessons Learned

### What Worked Well

✅ **Zero Configuration**: Tailscale "just works" without complex firewall rules
✅ **NAT Traversal**: Works behind residential ISP without issues
✅ **Performance**: 18ms latency is acceptable for SIEM use case
✅ **Security**: WireGuard encryption provides peace of mind
✅ **Scalability**: Easy to add new agents (just `tailscale up`)

### What I'd Improve

⚠️ **Single Point of Failure**: Homelab server down = all agents disconnected
⚠️ **Tailscale Dependency**: Relies on third-party control plane (though encrypted)
⚠️ **No High Availability**: Would need multiple subnet routers for redundancy

### Skills Gained

- Understanding of VPN mesh networks vs hub-and-spoke
- WireGuard protocol internals
- NAT traversal techniques (STUN, DERP)
- Subnet routing concepts
- Zero-trust networking principles

---

## Future Enhancements

### Short-Term
- [ ] Set up Tailscale ACLs for fine-grained access control
- [ ] Monitor Tailscale connection status with alerts
- [ ] Document failover procedures if homelab is down

### Long-Term
- [ ] High availability: Secondary subnet router (automatic failover)
- [ ] MagicDNS: Use Tailscale's DNS for friendly hostnames
- [ ] Split tunneling: Optimize routing for different traffic types

---

## Resources

**Official Documentation**:
- Tailscale Subnet Routing: https://tailscale.com/kb/1019/subnets/
- WireGuard Protocol: https://www.wireguard.com/protocol/
- Wazuh Agent Connection: https://documentation.wazuh.com/current/user-manual/agent/agent-connection.html

**Community Resources**:
- Tailscale Reddit: r/Tailscale
- Wazuh Community: https://groups.google.com/g/wazuh
- My blog post: [Building a Zero-Trust SIEM with Tailscale](#) *(future)*

---

## Conclusion

**Problem**: Connect remote Wazuh agents to private homelab manager.

**Solution**: Tailscale VPN with subnet routing.

**Results**:
- ✅ Zero port forwarding
- ✅ End-to-end encryption
- ✅ Works behind NAT/CGNAT
- ✅ $0/month cost
- ✅ <20ms latency
- ✅ Easy to scale

**This solution demonstrates**:
- Modern zero-trust networking principles
- Problem-solving with existing tools
- Security-first architecture
- Cost-effective infrastructure design

---

**Last Updated**: 2025-11-14
**Author**: Carl-Frederic Nickell

*This is an educational guide documenting my real-world solution to a common SIEM deployment challenge.*
