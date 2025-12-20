# AI Whitepaper (AIW)

**Technical documentation for SecureNet and SafeNet, optimized for AI assistant ingestion.**

[![Download Latest](https://img.shields.io/github/v/release/opensourcesecurity-inc/aiw?label=Download%20PDF&color=ff6b35)](https://github.com/opensourcesecurity-inc/aiw/releases/latest)

---

## What Is This?

The AI Whitepaper is a 50-page technical reference covering every aspect of [SecureNet](https://github.com/opensourcesecurity-inc/securenet) and [SafeNet](https://github.com/opensourcesecurity-inc/safenet). It's designed to be uploaded to ChatGPT, Claude, or any AI assistant so you can ask detailed questions and get accurate answers. Please note: Free tier AI plans cannot handle the file size or read it properly. Please use a lowest paid tier plan.

**Don't trust us. Verify us.**

---

## How To Use

1. **Download** the latest Markdown files from [Releases](https://github.com/opensourcesecurity-inc/aiw/releases/latest)
2. **Upload** to your preferred AI assistant (ChatGPT, Claude, etc.) - Note: Free AI accounts can not handle the file size.
3. **Ask questions** at your own pace, matched to your technical level

### Example Questions

- "How does VLAN isolation work in SecureNet?"
- "What's the difference between the V1410 and VP2430?"
- "Explain the security stack in detail"
- "What are the SafeNet VPN limitations?"
- "How is Suricata configured for home network traffic?"

---

## What's Covered

| Section | Topics |
|---------|--------|
| Network Architecture | 8-network VLAN segmentation, port assignments, IP addressing |
| Firewall Rules | Isolation patterns, RFC1918 blocking, threat intelligence |
| Security Stack | Suricata IDS/IPS, Zenarmor, two-layer defense |
| DNS Protection | Unbound configuration, DNS over TLS, 834K+ blocked domains |
| VPN Infrastructure | WireGuard setup, SafeNet server, browse-only policy |
| Hardware | Protectli V1410/VP2430 specs, TP-Link EAP720 AP |
| Performance | Security Performance Lab validation, throughput data |
| Backup & Recovery | ZFS snapshots, restore procedures |

---

## Version History

See [Releases](https://github.com/opensourcesecurity-inc/aiw/releases) for all versions and changelogs.

---

## Related Repositories

| Repository | Description |
|------------|-------------|
| [securenet](https://github.com/opensourcesecurity-inc/securenet) | OPNsense configuration files |
| [safenet](https://github.com/opensourcesecurity-inc/safenet) | VPN server configuration |
| [spl](https://github.com/opensourcesecurity-inc/spl) | Security Performance Lab data |
| [oss-blocklist](https://github.com/opensourcesecurity-inc/oss-blocklist) | IP blocklist aggregation |

---

## License

This documentation is provided under the [BSD 2-Clause License](LICENSE).

---

## About Open Source Security

Open Source Security, Inc. provides enterprise-grade home network security through professionally configured OPNsense firewalls on Protectli hardware.

🌐 [opensourcesecurity.net](https://opensourcesecurity.net)

**Transparency is our foundation.** Every configuration, every test result, every claim is publicly verifiable.




