# Hi, I'm Anuj 👋

**Solution Architect · Azure, Infrastructure, Endpoint & Security**

> **Try my projects hands-on: [anujxkumar.github.io](https://anujxkumar.github.io)**. Six interactive simulations (tenant-to-tenant mailbox migration, Azure hub-and-spoke, Hyper-V to Azure, SonicWall to Meraki MX, Autopilot and Intune, AVD Windows 11 rebuild) plus three troubleshooting challenges. Each guidebook repo below opens with an at-a-glance diagram and, where one exists, a link to its simulation.
>
> **Connect:** [LinkedIn](https://www.linkedin.com/in/anujxkumar/) · [Simulation site](https://anujxkumar.github.io)

I design, build and migrate infrastructure, from small offices to enterprise estates. Over 13 years I've moved from helpdesk to leading professional-services projects end to end: discovery, scoping and SOWs, design, build, cutover and documentation. I work at a managed service provider, so most of my projects run across many client tenants at once.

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

---

### 📂 Guidebooks

Each repo is a standalone guide: **review → planning → step-by-step build → validation → rollback → findings → lessons learned → references**, plus the scripts and templates used.

#### ☁️ Azure
| Repo | What's inside |
|---|---|
| [**azure-migrate-server-migration**](https://github.com/anujxkumar/azure-migrate-server-migration) | Discovery, assessment, landing zone, replication waves, test migration and cutover with Azure Migrate |
| [**azure-vm-rebuild-data-migration**](https://github.com/anujxkumar/azure-vm-rebuild-data-migration) | Rebuild as new Azure VMs and move the data: Robocopy, AzCopy, shares and permissions, SQL |
| [**azure-s2s-vpn-gateway**](https://github.com/anujxkumar/azure-s2s-vpn-gateway) | VPN Gateway S2S: design, deployment (PowerShell / CLI / Terraform), FortiGate, Palo Alto and SonicWall on-prem configs |
| [**azure-p2s-vpn-entra-id**](https://github.com/anujxkumar/azure-p2s-vpn-entra-id) | Point-to-site client VPN with Entra ID authentication, MFA, Intune client rollout |
| [**azure-firewall-hub-spoke**](https://github.com/anujxkumar/azure-firewall-hub-spoke) | Azure Firewall hub-spoke: policy, rule collections, UDRs, DNS proxy, KQL queries |
| [**azure-fortigate-nva-ha**](https://github.com/anujxkumar/azure-fortigate-nva-ha) | FortiGate-VM active-passive HA behind Azure load balancers, Terraform + FortiOS bootstrap |
| [**azure-sonicwall-nsv-nva**](https://github.com/anujxkumar/azure-sonicwall-nsv-nva) | SonicWall NSv in Azure: deployment, WAN/LAN design, routing, VPN |
| [**azure-archive-storage-migration**](https://github.com/anujxkumar/azure-archive-storage-migration) | Hundreds of TB to Blob Archive over private endpoints: AzCopy auth fixes, cross-region private DNS, retention |
| [**avd-win11-rebuild-fslogix**](https://github.com/anujxkumar/avd-win11-rebuild-fslogix) | Windows 10 → 11 multi-session AVD rebuild: FSLogix profile settings and health checks, Folder Redirection → OneDrive KFM, golden-image patching, UAT plan |
| [**azure-regulatory-compliance-remediation**](https://github.com/anujxkumar/azure-regulatory-compliance-remediation) | Work down Azure Policy regulatory compliance (HIPAA/HITRUST, NIST 800-171, CMMC): diagnostic settings, activity log export, CMK, private endpoints, exemptions |

#### 🔐 Network & firewalls
| Repo | What's inside |
|---|---|
| [**paloalto-fortigate-aws-s2s-vpn**](https://github.com/anujxkumar/paloalto-fortigate-aws-s2s-vpn) | Multi-site IPsec mesh: Palo Alto HQ, FortiGate branches and AWS with BGP |
| [**paloalto-globalprotect-saml-entra**](https://github.com/anujxkumar/paloalto-globalprotect-saml-entra) | GlobalProtect with Entra ID SAML: setup, certificate renewal, client troubleshooting |
| [**fortigate-ssl-vpn-remote-access**](https://github.com/anujxkumar/fortigate-ssl-vpn-remote-access) | FortiGate SSL VPN hardening and migration to IPsec IKEv2 dial-up |
| [**branch-firewall-remote-prestaging**](https://github.com/anujxkumar/branch-firewall-remote-prestaging) | Pre-staging a branch firewall at a non-technical helper's location before shipping |
| [**paloalto-new-site-build-meraki**](https://github.com/anujxkumar/paloalto-new-site-build-meraki) | New site on Palo Alto + Meraki switch stack and APs |
| [**fortigate-aruba-temp-vlan-case-study**](https://github.com/anujxkumar/fortigate-aruba-temp-vlan-case-study) | Case study: temporary VLAN to bring a stale-IP PC online without touching it |
| [**ipsec-vpn-troubleshooting-playbook**](https://github.com/anujxkumar/ipsec-vpn-troubleshooting-playbook) | IPsec troubleshooting by log message, with a "no shared key found" case study and per-vendor commands |
| [**sonicwall-to-meraki-mx-migration**](https://github.com/anujxkumar/sonicwall-to-meraki-mx-migration) | SonicWall to Meraki MX cutover: export parsing, object and rule mapping, uplinks and core switches, cutover checklist |
| [**entra-private-access-vpn-replacement**](https://github.com/anujxkumar/entra-private-access-vpn-replacement) | Retire an SSL VPN with Entra Private Access (Global Secure Access): app segments, private DNS, drive mapping, Intune packaging |

#### 📧 Microsoft 365 & Exchange
| Repo | What's inside |
|---|---|
| [**m365-tenant-to-tenant-migration-bittitan**](https://github.com/anujxkumar/m365-tenant-to-tenant-migration-bittitan) | Tenant-to-tenant with BitTitan MigrationWiz: app registrations, passes, domain cutover, user comms |
| [**m365-tenant-consolidation-mto**](https://github.com/anujxkumar/m365-tenant-consolidation-mto) | Consolidating tenants and using a multitenant organization for the one that must stay separate |
| [**exchange-hybrid-decommission**](https://github.com/anujxkumar/exchange-hybrid-decommission) | Removing the last on-prem Exchange server: cloud-managed attributes, SMTP relay, operations after |
| [**isp-mail-to-hosted-migration**](https://github.com/anujxkumar/isp-mail-to-hosted-migration) | Small-office move from ISP mailboxes to hosted mail: IMAP/PST import, DNS, per-user checklist |
| [**m365-backup-to-azure-storage-automation**](https://github.com/anujxkumar/m365-backup-to-azure-storage-automation) | Scheduled export of mailboxes and SharePoint to Azure Blob with Automation runbooks (GCC): app registration, Hybrid Worker, lifecycle, restores |

#### 💻 Endpoint & identity
| Repo | What's inside |
|---|---|
| [**intune-mam-ios**](https://github.com/anujxkumar/intune-mam-ios) | Intune app protection for iPhone/iPad with Conditional Access, Graph reporting |
| [**jumpcloud-mdm-google-workspace**](https://github.com/anujxkumar/jumpcloud-mdm-google-workspace) | JumpCloud MDM for Windows + Mac with Google Workspace as the identity source |
| [**sccm-to-intune-migration**](https://github.com/anujxkumar/sccm-to-intune-migration) | Co-management workloads, Hybrid Autopilot profile issues, Win32/GPO migration, task-sequence and content fixes, SCCM exit |
| [**autopilot-hash-and-hybrid-join-recovery**](https://github.com/anujxkumar/autopilot-hash-and-hybrid-join-recovery) | Collect and import Autopilot hashes at scale, readiness checks, and a fallback path when hybrid join stalls |
| [**hybrid-identity-sync-fixes**](https://github.com/anujxkumar/hybrid-identity-sync-fixes) | Entra Connect hard/soft match, UPN suffix fixes, duplicate-attribute conflicts, restored cloud-only users, AD replication health |

#### 🖥️ Windows Server & Active Directory
| Repo | What's inside |
|---|---|
| [**ad-single-label-domain-migration**](https://github.com/anujxkumar/ad-single-label-domain-migration) | Moving off a single-label AD domain: new forest, ADMT, Folder Redirection, servers |
| [**windows-server-inplace-upgrade-2025**](https://github.com/anujxkumar/windows-server-inplace-upgrade-2025) | In-place upgrade to Windows Server 2025: readiness, baselines, DCs, `0xC1900215` fix |
| [**windows-printer-cleanup-remote**](https://github.com/anujxkumar/windows-printer-cleanup-remote) | Remove stale printer mappings for every user profile on remote PCs, with inventory, backup and -WhatIf |
| [**sql-transactional-replication-cross-domain**](https://github.com/anujxkumar/sql-transactional-replication-cross-domain) | SQL Server transactional replication between untrusted domains: distributor, publication, subscription, monitoring, plus a migration checklist |

#### ⚡ Power Platform
| Repo | What's inside |
|---|---|
| [**power-platform-governance-toolkit**](https://github.com/anujxkumar/power-platform-governance-toolkit) | Replace the CoE Starter Kit with read-only PowerShell: inventory, DLP impact checks, orphaned/inactive resources, HTTP endpoint discovery, dashboard |
| [**power-platform-management-app**](https://github.com/anujxkumar/power-platform-management-app) | WPF admin GUI (IntuneManagement-style) for inventory, flows with HTTP calls and DLP impact, run from a workstation |
| [**power-automate-http-connector-dlp-scan**](https://github.com/anujxkumar/power-automate-http-connector-dlp-scan) | Find flows using built-in HTTP actions and HTTP request triggers (hidden from admin center inventory) before tightening DLP |
| [**power-platform-alm-azure-devops**](https://github.com/anujxkumar/power-platform-alm-azure-devops) | One solution per project through Azure DevOps: capture, build, deploy, Prod approvals, env variables and connections set automatically |
| [**power-platform-upload-malware-scanning**](https://github.com/anujxkumar/power-platform-upload-malware-scanning) | Scan Power Apps / Power Pages uploads with Defender for Storage before they reach Dataverse: ARM, Logic App, flows, Power Fx, JS |
| [**dataverse-file-column-malware-scanning**](https://github.com/anujxkumar/dataverse-file-column-malware-scanning) | Scan files already in Dataverse file columns: Dataverse webhook, Defender for Storage, Event Grid and one Logic App, audit table |
| [**power-pages-malware-scan-staging-router**](https://github.com/anujxkumar/power-pages-malware-scan-staging-router) | Staging-table design for Power Pages uploads: one Logic App router, per-table routing config, clean files promoted, infected ones quarantined |
| [**power-pages-external-id-provisioning**](https://github.com/anujxkumar/power-pages-external-id-provisioning) | Invite-only Power Pages with Entra External ID: sign-up off, Graph provisioning flow, record-level access |
| [**entra-external-id-inactive-account-review**](https://github.com/anujxkumar/entra-external-id-inactive-account-review) | Weekly inactive-account review for External ID: Function App with Easy Auth, approver app role, Logic Apps, audit trail, no new secrets |
| [**power-platform-cmk-enterprise-policy**](https://github.com/anujxkumar/power-platform-cmk-enterprise-policy) | Customer-managed keys with an enterprise policy, and how to investigate long-running or failed operations |

#### 🛡️ Security & compliance
| Repo | What's inside |
|---|---|
| [**purview-ephi-dlp-sentinel**](https://github.com/anujxkumar/purview-ephi-dlp-sentinel) | Tracking ePHI with Purview DLP (simulation first) and sign-in alerting in Sentinel, with KQL and HIPAA/NIST mapping |

> Everything here is written from real projects or built from vendor documentation, and **sanitized**: client names, people, domains, public IPs and keys are replaced with placeholders (`contoso.com`, `SITE-A`, RFC 5737 documentation ranges). Azure "common pitfalls" sections come from documentation, not from a specific client.
