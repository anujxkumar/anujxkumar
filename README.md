# Hi, I'm Anuj 👋

**Solution Architect · Infrastructure, Cloud & Security**

I design, build and migrate infrastructure for small and mid-size businesses. Over 13 years I've moved from helpdesk to leading professional-services projects end to end: discovery, scoping, design, build, cutover and handover.

- ☁️ **Azure infrastructure:** on-prem → Azure migration (Azure Migrate, or new VMs + data moves), hub-spoke networking, VPN Gateway site-to-site tunnels, point-to-site client VPN with Entra ID, Azure Firewall, and third-party NVA firewalls in Azure (FortiGate HA, SonicWall NSv). Built with PowerShell (Az), Azure CLI and Terraform
- 🔐 **Network & security:** Palo Alto, FortiGate, SonicWall, site-to-site IPsec (including AWS with BGP), GlobalProtect / SSL VPN with Entra ID SAML, Aruba CX, Meraki
- ⚡ **Power Platform:** Power Apps, Power Pages with Entra External ID, Power Automate, Dataverse security, customer-managed keys
- 🛡️ **Security & compliance:** Microsoft Purview (DLP, classification, Compliance Manager), Microsoft Sentinel, Defender, HIPAA / NIST mapping
- 📧 **Microsoft 365:** tenant-to-tenant migrations, tenant consolidation and multitenant organizations, hybrid Exchange decommission, mail migrations, Entra ID, Conditional Access
- 💻 **Endpoint & identity:** Intune (MDM/MAM), Configuration Manager (SCCM/MECM) to Intune, Autopilot, JumpCloud, Google Workspace directory sync
- 🖥️ **Windows Server & AD:** domain migrations, in-place upgrades, Group Policy, Folder Redirection, Hyper-V / SCVMM, VMware, Nutanix, Azure Virtual Desktop

---

### 📂 Guidebooks

Each repo is a standalone guide: **review → planning → step-by-step build → validation → rollback → findings → lessons learned → handover**, plus the scripts and templates used.

#### ☁️ Azure
| Repo | What's inside |
|---|---|
| [**azure-migrate-server-migration**](https://github.com/kumarxanuj/azure-migrate-server-migration) | Discovery, assessment, landing zone, replication waves, test migration and cutover with Azure Migrate |
| [**azure-vm-rebuild-data-migration**](https://github.com/kumarxanuj/azure-vm-rebuild-data-migration) | Rebuild as new Azure VMs and move the data: Robocopy, AzCopy, shares and permissions, SQL |
| [**azure-s2s-vpn-gateway**](https://github.com/kumarxanuj/azure-s2s-vpn-gateway) | VPN Gateway S2S: design, deployment (PowerShell / CLI / Terraform), FortiGate, Palo Alto and SonicWall on-prem configs |
| [**azure-p2s-vpn-entra-id**](https://github.com/kumarxanuj/azure-p2s-vpn-entra-id) | Point-to-site client VPN with Entra ID authentication, MFA, Intune client rollout |
| [**azure-firewall-hub-spoke**](https://github.com/kumarxanuj/azure-firewall-hub-spoke) | Azure Firewall hub-spoke: policy, rule collections, UDRs, DNS proxy, KQL queries |
| [**azure-fortigate-nva-ha**](https://github.com/kumarxanuj/azure-fortigate-nva-ha) | FortiGate-VM active-passive HA behind Azure load balancers, Terraform + FortiOS bootstrap |
| [**azure-sonicwall-nsv-nva**](https://github.com/kumarxanuj/azure-sonicwall-nsv-nva) | SonicWall NSv in Azure: deployment, WAN/LAN design, routing, VPN |
| [**azure-archive-storage-migration**](https://github.com/kumarxanuj/azure-archive-storage-migration) | Hundreds of TB to Blob Archive over private endpoints: AzCopy auth fixes, cross-region private DNS, retention |

#### 🔐 Network & firewalls
| Repo | What's inside |
|---|---|
| [**paloalto-fortigate-aws-s2s-vpn**](https://github.com/kumarxanuj/paloalto-fortigate-aws-s2s-vpn) | Multi-site IPsec mesh: Palo Alto HQ, FortiGate branches and AWS with BGP |
| [**paloalto-globalprotect-saml-entra**](https://github.com/kumarxanuj/paloalto-globalprotect-saml-entra) | GlobalProtect with Entra ID SAML: setup, certificate renewal, client troubleshooting |
| [**fortigate-ssl-vpn-remote-access**](https://github.com/kumarxanuj/fortigate-ssl-vpn-remote-access) | FortiGate SSL VPN hardening and migration to IPsec IKEv2 dial-up |
| [**branch-firewall-remote-prestaging**](https://github.com/kumarxanuj/branch-firewall-remote-prestaging) | Pre-staging a branch firewall at a non-technical helper's location before shipping |
| [**paloalto-new-site-build-meraki**](https://github.com/kumarxanuj/paloalto-new-site-build-meraki) | New site on Palo Alto + Meraki switch stack and APs |
| [**fortigate-aruba-temp-vlan-case-study**](https://github.com/kumarxanuj/fortigate-aruba-temp-vlan-case-study) | Case study: temporary VLAN to bring a stale-IP PC online without touching it |
| [**ipsec-vpn-troubleshooting-playbook**](https://github.com/kumarxanuj/ipsec-vpn-troubleshooting-playbook) | IPsec troubleshooting by log message, with a "no shared key found" case study and per-vendor commands |

#### 📧 Microsoft 365 & Exchange
| Repo | What's inside |
|---|---|
| [**m365-tenant-to-tenant-migration-bittitan**](https://github.com/kumarxanuj/m365-tenant-to-tenant-migration-bittitan) | Tenant-to-tenant with BitTitan MigrationWiz: app registrations, passes, domain cutover, user comms |
| [**m365-tenant-consolidation-mto**](https://github.com/kumarxanuj/m365-tenant-consolidation-mto) | Consolidating tenants and using a multitenant organization for the one that must stay separate |
| [**exchange-hybrid-decommission**](https://github.com/kumarxanuj/exchange-hybrid-decommission) | Removing the last on-prem Exchange server: cloud-managed attributes, SMTP relay, operations after |
| [**isp-mail-to-hosted-migration**](https://github.com/kumarxanuj/isp-mail-to-hosted-migration) | Small-office move from ISP mailboxes to hosted mail: IMAP/PST import, DNS, per-user checklist |

#### 💻 Endpoint & identity
| Repo | What's inside |
|---|---|
| [**intune-mam-ios**](https://github.com/kumarxanuj/intune-mam-ios) | Intune app protection for iPhone/iPad with Conditional Access, Graph reporting |
| [**jumpcloud-mdm-google-workspace**](https://github.com/kumarxanuj/jumpcloud-mdm-google-workspace) | JumpCloud MDM for Windows + Mac with Google Workspace as the identity source |
| [**sccm-to-intune-migration**](https://github.com/kumarxanuj/sccm-to-intune-migration) | Co-management workloads, Hybrid Autopilot profile issues, Win32/GPO migration, task-sequence and content fixes, SCCM exit |

#### 🖥️ Windows Server & Active Directory
| Repo | What's inside |
|---|---|
| [**ad-single-label-domain-migration**](https://github.com/kumarxanuj/ad-single-label-domain-migration) | Moving off a single-label AD domain: new forest, ADMT, Folder Redirection, servers |
| [**windows-server-inplace-upgrade-2025**](https://github.com/kumarxanuj/windows-server-inplace-upgrade-2025) | In-place upgrade to Windows Server 2025: readiness, baselines, DCs, `0xC1900215` fix |
| [**windows-printer-cleanup-remote**](https://github.com/kumarxanuj/windows-printer-cleanup-remote) | Remove stale printer mappings for every user profile on remote PCs, with inventory, backup and -WhatIf |

#### ⚡ Power Platform
| Repo | What's inside |
|---|---|
| [**power-platform-governance-toolkit**](https://github.com/kumarxanuj/power-platform-governance-toolkit) | Replace the CoE Starter Kit with read-only PowerShell: inventory, DLP impact checks, orphaned/inactive resources, HTTP endpoint discovery, dashboard |
| [**power-platform-management-app**](https://github.com/kumarxanuj/power-platform-management-app) | WPF admin GUI (IntuneManagement-style) for inventory, flows with HTTP calls and DLP impact, run from a workstation |
| [**power-automate-http-connector-dlp-scan**](https://github.com/kumarxanuj/power-automate-http-connector-dlp-scan) | Find flows using built-in HTTP actions and HTTP request triggers (hidden from admin center inventory) before tightening DLP |
| [**power-platform-alm-azure-devops**](https://github.com/kumarxanuj/power-platform-alm-azure-devops) | One solution per project through Azure DevOps: capture, build, deploy, Prod approvals, env variables and connections set automatically |
| [**power-platform-upload-malware-scanning**](https://github.com/kumarxanuj/power-platform-upload-malware-scanning) | Scan Power Apps / Power Pages uploads with Defender for Storage before they reach Dataverse: ARM, Logic App, flows, Power Fx, JS |
| [**dataverse-file-column-malware-scanning**](https://github.com/kumarxanuj/dataverse-file-column-malware-scanning) | Scan files already in Dataverse file columns: Dataverse webhook, Defender for Storage, Event Grid and one Logic App, audit table |
| [**power-pages-malware-scan-staging-router**](https://github.com/kumarxanuj/power-pages-malware-scan-staging-router) | Staging-table design for Power Pages uploads: one Logic App router, per-table routing config, clean files promoted, infected ones quarantined |
| [**power-pages-external-id-provisioning**](https://github.com/kumarxanuj/power-pages-external-id-provisioning) | Invite-only Power Pages with Entra External ID: sign-up off, Graph provisioning flow, record-level access |
| [**entra-external-id-inactive-account-review**](https://github.com/kumarxanuj/entra-external-id-inactive-account-review) | Weekly inactive-account review for External ID: Function App with Easy Auth, approver app role, Logic Apps, audit trail, no new secrets |
| [**power-platform-cmk-enterprise-policy**](https://github.com/kumarxanuj/power-platform-cmk-enterprise-policy) | Customer-managed keys with an enterprise policy, and how to investigate long-running or failed operations |

#### 🛡️ Security & compliance
| Repo | What's inside |
|---|---|
| [**purview-ephi-dlp-sentinel**](https://github.com/kumarxanuj/purview-ephi-dlp-sentinel) | Tracking ePHI with Purview DLP (simulation first) and sign-in alerting in Sentinel, with KQL and HIPAA/NIST mapping |

> Everything here is written from real projects or built from vendor documentation, and **sanitized**: client names, people, domains, public IPs and keys are replaced with placeholders (`contoso.com`, `SITE-A`, RFC 5737 documentation ranges). Azure "common pitfalls" sections come from documentation, not from a specific client.

---

### 🧭 How I work
1. **Verify before committing.** Read the running config and confirm both sides of a tunnel before anything goes live.
2. **Pilot first.** Report-only policies, small POC groups and single-user rollbacks come before broad rollout.
3. **Infrastructure as code where it helps.** Azure builds come with PowerShell, CLI and Terraform so they can be repeated.
4. **Document so the next engineer doesn't need me.** Every build ends with a handover document.
