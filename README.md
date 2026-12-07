# Hi, I'm Anuj 👋

**Solution Architect · Infrastructure, Cloud & Security**

I design, build and migrate infrastructure for small and mid-size businesses. Over 13 years I've moved from helpdesk to leading professional-services projects end to end: discovery, scoping, design, build, cutover and handover.

- 🔐 **Network & security:** Palo Alto, FortiGate, site-to-site IPsec (including AWS with BGP), SSL/GlobalProtect VPN with Entra ID SAML, Aruba CX, Meraki
- ☁️ **Microsoft cloud:** M365 tenant-to-tenant migrations, tenant consolidation, multitenant organizations, hybrid Exchange decommission, Entra ID, Conditional Access
- 💻 **Endpoint & identity:** Intune (MDM/MAM), JumpCloud, Google Workspace directory sync, Power Platform governance
- 🖥️ **Windows Server & AD:** domain migrations, in-place upgrades, Group Policy, Folder Redirection, Hyper-V and VMware

---

### 📂 Repositories

| Repo | What's inside |
|---|---|
| [network-firewall-playbooks](https://github.com/kumarxanuj/network-firewall-playbooks) | Multi-site firewall builds, S2S VPN design (Palo Alto ↔ FortiGate ↔ AWS), SSL VPN, troubleshooting findings, CLI cheat sheets |
| [m365-migration-playbooks](https://github.com/kumarxanuj/m365-migration-playbooks) | Tenant-to-tenant migration runbooks, tenant consolidation with MTO, hybrid Exchange decommission, IMAP mail migrations |
| [endpoint-identity-playbooks](https://github.com/kumarxanuj/endpoint-identity-playbooks) | Intune MAM for iOS, JumpCloud MDM rollout with OMA-URI policies, Power Platform governance without the CoE Starter Kit |
| [windows-server-ad-playbooks](https://github.com/kumarxanuj/windows-server-ad-playbooks) | Single-label AD domain migration, Folder Redirection re-ownership, Windows Server in-place upgrade troubleshooting |

> Everything here is written from real projects and **sanitized**: client names, people, domains, public IPs and keys are replaced with placeholders (`contoso.com`, `SITE-A`, RFC 5737 documentation ranges).

---

### 🧭 How I work
1. **Verify before committing.** Read the running config and confirm both sides of a tunnel before anything goes live.
2. **Pilot first.** Report-only policies, 5+5 POC devices and single-user rollbacks come before broad rollout.
3. **Document so the next engineer doesn't need me.** Every build ends with a handover document.
