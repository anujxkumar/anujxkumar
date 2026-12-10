# Hi, I'm Anuj 👋

**Solution architect · Azure, Microsoft 365, endpoint and network security · 13+ years in IT**

I've spent 13 years doing IT work, from fixing laptops on a helpdesk to leading large projects: moving companies to the cloud, replacing firewalls, and merging email systems after acquisitions. This profile is where I share how that work is actually done, written so that **anyone can follow it**, not just specialists.

> **New here? Start with the simulations: [anujxkumar.github.io](https://anujxkumar.github.io)**
> Click through a real IT project in your browser, step by step, in safe practice consoles. Six full projects plus three "something's broken, can you fix it?" challenges. No sign-up, nothing to install.
>
> **Connect:** [LinkedIn](https://www.linkedin.com/in/anujxkumar/) · [Simulation site](https://anujxkumar.github.io)

---

## 🧭 How to use this

1. **Just curious?** Try a [simulation](https://anujxkumar.github.io). Each step explains what you're doing and why, in plain English.
2. **Have a real problem to solve?** Find it in the list below. Every guide opens with:
   - an **"In plain words"** box: what the problem is, who it helps and how big the job is
   - an **"At a glance"** diagram of how the pieces fit together
   - then the full step-by-step guide: check → plan → build → test → how to undo → lessons learned → official references
3. **Want the scripts?** Most guides include ready-to-use PowerShell, Azure CLI or Terraform files. Screen-by-screen (GUI) steps come first; scripts are there when they save time.

---

## 📚 Guides, by what you want to do

### ☁️ Move to the cloud and build in Azure

| Guide | What it helps you do |
|---|---|
| [**azure-migrate-server-migration**](https://github.com/anujxkumar/azure-migrate-server-migration) | Move servers to Azure as they are · [▶ try it](https://anujxkumar.github.io/servers.html) |
| [**azure-vm-rebuild-data-migration**](https://github.com/anujxkumar/azure-vm-rebuild-data-migration) | Build clean new servers in Azure and move only the data |
| [**azure-archive-storage-migration**](https://github.com/anujxkumar/azure-archive-storage-migration) | Park huge amounts of old data cheaply in Azure |
| [**avd-win11-rebuild-fslogix**](https://github.com/anujxkumar/avd-win11-rebuild-fslogix) | Give staff a Windows 11 desktop that runs in the cloud · [▶ try it](https://anujxkumar.github.io/avd.html) |
| [**azure-regulatory-compliance-remediation**](https://github.com/anujxkumar/azure-regulatory-compliance-remediation) | Turn a red compliance dashboard green, with evidence |

### 🌐 Connect offices, the cloud and people working from home

| Guide | What it helps you do |
|---|---|
| [**azure-s2s-vpn-gateway**](https://github.com/anujxkumar/azure-s2s-vpn-gateway) | Link an office to Azure with a permanent encrypted tunnel |
| [**azure-p2s-vpn-entra-id**](https://github.com/anujxkumar/azure-p2s-vpn-entra-id) | Let staff connect from home with their work account |
| [**paloalto-fortigate-aws-s2s-vpn**](https://github.com/anujxkumar/paloalto-fortigate-aws-s2s-vpn) | Link several offices and AWS so every site reaches every other |
| [**entra-private-access-vpn-replacement**](https://github.com/anujxkumar/entra-private-access-vpn-replacement) | Retire the old VPN: open file shares from anywhere without it |
| [**fortigate-ssl-vpn-remote-access**](https://github.com/anujxkumar/fortigate-ssl-vpn-remote-access) | Set up remote access on an office FortiGate |
| [**paloalto-globalprotect-saml-entra**](https://github.com/anujxkumar/paloalto-globalprotect-saml-entra) | Understand and fix a Palo Alto remote-access VPN |
| [**ipsec-vpn-troubleshooting-playbook**](https://github.com/anujxkumar/ipsec-vpn-troubleshooting-playbook) | Work out why a site-to-site tunnel is down · [▶ try it](https://anujxkumar.github.io/challenge-network.html) |

### 🔐 Protect the network with firewalls

| Guide | What it helps you do |
|---|---|
| [**azure-firewall-hub-spoke**](https://github.com/anujxkumar/azure-firewall-hub-spoke) | Put one security checkpoint in the middle of an Azure network · [▶ try it](https://anujxkumar.github.io/azure.html) |
| [**azure-fortigate-nva-ha**](https://github.com/anujxkumar/azure-fortigate-nva-ha) | Run a pair of FortiGates in Azure that cover for each other |
| [**azure-sonicwall-nsv-nva**](https://github.com/anujxkumar/azure-sonicwall-nsv-nva) | Run a SonicWall firewall inside Azure |
| [**sonicwall-to-meraki-mx-migration**](https://github.com/anujxkumar/sonicwall-to-meraki-mx-migration) | Swap a SonicWall for a Meraki firewall in one evening · [▶ try it](https://anujxkumar.github.io/firewall.html) |
| [**paloalto-new-site-build-meraki**](https://github.com/anujxkumar/paloalto-new-site-build-meraki) | Build a new office network: firewall, switches and Wi-Fi |
| [**branch-firewall-remote-prestaging**](https://github.com/anujxkumar/branch-firewall-remote-prestaging) | Set up a branch firewall before it arrives on site |
| [**fortigate-aruba-temp-vlan-case-study**](https://github.com/anujxkumar/fortigate-aruba-temp-vlan-case-study) | Case study: get a stuck PC online without touching it |

### 📧 Email, Microsoft 365 and Teams

| Guide | What it helps you do |
|---|---|
| [**m365-tenant-to-tenant-migration-bittitan**](https://github.com/anujxkumar/m365-tenant-to-tenant-migration-bittitan) | Move a whole company to a new Microsoft 365 setup · [▶ try it](https://anujxkumar.github.io/sim.html) |
| [**m365-tenant-consolidation-mto**](https://github.com/anujxkumar/m365-tenant-consolidation-mto) | Merge several Microsoft 365 setups after an acquisition |
| [**exchange-hybrid-decommission**](https://github.com/anujxkumar/exchange-hybrid-decommission) | Switch off the last old Exchange email server |
| [**isp-mail-to-hosted-migration**](https://github.com/anujxkumar/isp-mail-to-hosted-migration) | Move a small office off internet-provider email addresses · [▶ try it](https://anujxkumar.github.io/challenge-mail.html) |
| [**m365-backup-to-azure-storage-automation**](https://github.com/anujxkumar/m365-backup-to-azure-storage-automation) | Keep your own backup copy of email and files |

### 💻 Laptops, phones and user accounts

| Guide | What it helps you do |
|---|---|
| [**autopilot-hash-and-hybrid-join-recovery**](https://github.com/anujxkumar/autopilot-hash-and-hybrid-join-recovery) | Make new laptops set themselves up, and fix it when they don't · [▶ try it](https://anujxkumar.github.io/autopilot.html) |
| [**sccm-to-intune-migration**](https://github.com/anujxkumar/sccm-to-intune-migration) | Move PC management from on-site servers to the cloud · [▶ try it](https://anujxkumar.github.io/challenge-autopilot.html) |
| [**intune-mam-ios**](https://github.com/anujxkumar/intune-mam-ios) | Protect work data on personal iPhones |
| [**jumpcloud-mdm-google-workspace**](https://github.com/anujxkumar/jumpcloud-mdm-google-workspace) | Manage Windows PCs and Macs for a Google Workspace company |
| [**hybrid-identity-sync-fixes**](https://github.com/anujxkumar/hybrid-identity-sync-fixes) | Fix account matching between the office directory and Microsoft 365 |
| [**entra-external-id-inactive-account-review**](https://github.com/anujxkumar/entra-external-id-inactive-account-review) | Clean up unused customer accounts every week |

### 🖥️ Windows servers and databases

| Guide | What it helps you do |
|---|---|
| [**ad-single-label-domain-migration**](https://github.com/anujxkumar/ad-single-label-domain-migration) | Rename an old one-word office domain the safe way |
| [**windows-server-inplace-upgrade-2025**](https://github.com/anujxkumar/windows-server-inplace-upgrade-2025) | Upgrade a server to Windows Server 2025 when Setup refuses |
| [**sql-transactional-replication-cross-domain**](https://github.com/anujxkumar/sql-transactional-replication-cross-domain) | Keep a live copy of a database on another server |
| [**windows-printer-cleanup-remote**](https://github.com/anujxkumar/windows-printer-cleanup-remote) | Remove old printers from every user on a PC, remotely |

### ⚡ Power Platform (Power Apps, Power Automate, Power Pages)

| Guide | What it helps you do |
|---|---|
| [**power-platform-governance-toolkit**](https://github.com/anujxkumar/power-platform-governance-toolkit) | See every app and flow, who owns it and what's abandoned |
| [**power-platform-management-app**](https://github.com/anujxkumar/power-platform-management-app) | A simple Windows app for everyday Power Platform admin |
| [**power-automate-http-connector-dlp-scan**](https://github.com/anujxkumar/power-automate-http-connector-dlp-scan) | Find flows that call outside websites before you block them |
| [**power-platform-alm-azure-devops**](https://github.com/anujxkumar/power-platform-alm-azure-devops) | Release apps safely from test to live with approvals |
| [**power-platform-upload-malware-scanning**](https://github.com/anujxkumar/power-platform-upload-malware-scanning) | Scan uploaded files for viruses before they're saved |
| [**dataverse-file-column-malware-scanning**](https://github.com/anujxkumar/dataverse-file-column-malware-scanning) | Remove infected files from records within seconds |
| [**power-pages-malware-scan-staging-router**](https://github.com/anujxkumar/power-pages-malware-scan-staging-router) | Hold public uploads in a waiting area until they're scanned |
| [**power-pages-external-id-provisioning**](https://github.com/anujxkumar/power-pages-external-id-provisioning) | An invitation-only website where each person sees only their own record |
| [**power-platform-cmk-enterprise-policy**](https://github.com/anujxkumar/power-platform-cmk-enterprise-policy) | Encrypt Power Platform data with your own key |

### 🛡️ Security and compliance

| Guide | What it helps you do |
|---|---|
| [**purview-ephi-dlp-sentinel**](https://github.com/anujxkumar/purview-ephi-dlp-sentinel) | Find and protect patient health information |

---

## 📖 A few words you'll see a lot

| Word | What it means |
|---|---|
| **Azure** | Microsoft's cloud: computers, storage and networks you rent instead of buying |
| **Microsoft 365 / tenant** | Microsoft's email, Teams and Office service. A *tenant* is one company's own copy of it |
| **VPN / tunnel** | An encrypted connection that makes two networks, or a laptop and a network, act as one |
| **Firewall** | The security guard between networks: it decides what traffic is allowed in or out |
| **Intune / Autopilot** | Microsoft tools that set up and look after laptops and phones from the cloud |
| **Entra ID** | Microsoft's sign-in system: who you are, your password, MFA and what you're allowed to open |
| **Migration / cutover** | Moving something to a new system. The *cutover* is the moment you switch to it |
| **Rollback** | The plan to go back to how things were if the change goes wrong |

---

<details>
<summary><b>🛠️ What I work on (the detailed list)</b></summary>

- ☁️ **Azure infrastructure:** on-prem → Azure migrations (Azure Migrate, or new VMs + data moves), hub-and-spoke networking with Azure Firewall Premium (TLS inspection, IDPS), multi-region Private Endpoints and Private DNS, VPN Gateway site-to-site tunnels, point-to-site client VPN with Entra ID, and third-party NVA firewalls in Azure (FortiGate HA, SonicWall NSv). Built with PowerShell (Az), Azure CLI and Terraform
- 🖥️ **Azure Virtual Desktop & virtualization:** AVD pooled and personal host pools, golden-image management, sizing and scoping; Hyper-V / SCVMM 2022, VMware ESXi 7, Nutanix Prism, P2V / V2V migrations
- 💾 **Storage, backup & data migration:** ~222 TB moved to the Azure Archive tier, Azure Backup retention design (daily / weekly / monthly / yearly), AzCopy with Entra ID auth over Private Endpoints, storage RBAC and firewall troubleshooting
- 💻 **Endpoint management:** Configuration Manager (SCCM/MECM) → Intune at enterprise scale, co-management workload moves, Hybrid Autopilot, Win32 app packaging (100+ apps), GPO → Intune settings (500+ GPOs assessed), Intune MAM, JumpCloud MDM
- 📧 **Microsoft 365:** tenant-to-tenant migrations with BitTitan MigrationWiz (mail, OneDrive, SharePoint, Teams), tenant consolidation and multitenant organizations, hybrid Exchange decommission, PST and IMAP mail migrations, Entra ID, Conditional Access
- 🛡️ **Security & compliance:** Microsoft Purview DLP for ePHI, data classification, Compliance Manager (HIPAA / HITRUST, NIST SP 800-53 and 800-171, GDPR, FERPA), Microsoft Sentinel, Defender
- 🔐 **Network & security:** Palo Alto, FortiGate, SonicWall, site-to-site IPsec (including AWS with BGP), GlobalProtect / SSL VPN with Entra ID SAML, Aruba CX, Meraki
- ⚡ **Power Platform:** governance without the CoE Starter Kit, DLP, ALM with Azure DevOps, Power Pages with Entra External ID, malware scanning for uploads, customer-managed keys
- 🗂️ **Windows Server & AD:** domain migrations, account-lockout troubleshooting, in-place upgrades, Group Policy, Folder Redirection
- 🛠️ **MSP operations:** ConnectWise Automate and Manage, Datto RMM, N-able, LogicMonitor, Acronis Cyber Protect Cloud, PowerShell automation

</details>

> **About these guides:** everything here comes from real projects or is built from official vendor documentation, and is **sanitised**: company names, people, domains, public IP addresses and keys are replaced with placeholders (`contoso.com`, `SITE-A`, documentation IP ranges). Always test in your own environment and check the official documentation before changing anything live.
