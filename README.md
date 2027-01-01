![Awesome Universal Identity Directory Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Universal Identity Directory

## 🌐 Top Universal Identity Directory Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Cloud Directories, LDAP/X.500 Servers, Active Directory Compatibility, SCIM User Stores & Unified Identity Graphs*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Universal Identity Directories**. These tools act as the central authoritative source of truth for workforce, customer, and machine identities—unifying user profiles, custom schemas, group hierarchies, credentials, and directory protocols (LDAP, Kerberos, RADIUS, OIDC, SAML, and SCIM 2.0) across on-premises and cloud environments.



**Examples** include Okta Universal Directory, JumpCloud, Microsoft Entra ID, PingDirectory, Google Cloud Identity, OneLogin, ForgeRock, Rippling, CyberArk Identity, and Foxpass (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted LDAPv3 servers, Active Directory domain controllers, modern Rust/Go identity directories, and Identity Governance & Administration (IGA) stores — ideal for IAM architects, systems administrators, DevOps engineers, and organizations building sovereign identity infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Identity and Access Management (IAM) and Universal Directory market is valued at approximately **$22B–$25B** in 2026–2027 and is projected to grow at ~13% CAGR. The sector is **moderately concentrated** at the enterprise tier—dominated by hyperscalers (Microsoft Entra ID, Google Cloud Identity, AWS) and platform leaders (Okta, Ping Identity/ForgeRock)—while remaining **fragmented** across specialized cloud-native, developer-first, and open-source LDAP/SCIM alternatives.

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Directory Service](https://aws.amazon.com/directoryservice/)** | Managed cloud directory offering AWS Managed Microsoft AD and Simple AD for domain-joining EC2 instances, RDS databases, and enterprise workloads. | $36/mo (Simple AD Small) | 30-day free trial (up to 730 hours on Simple AD Small) | $638B rev (Amazon) |
| **[Microsoft Entra ID](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id)** | Enterprise cloud identity and access directory providing Conditional Access, hybrid AD synchronization, B2B/B2C external identities, and unified app governance. | $6/user/mo (Entra ID P1) | Free forever up to 500,000 directory objects (Entra ID Free) | $245B rev (Microsoft) |
| **[Google Cloud Identity](https://cloud.google.com/identity)** | Identity-as-a-Service (IDaaS) and Enterprise Mobility Management (EMM) directory managing users, groups, organizational units, and SSO across Google and third-party apps. | $6/user/mo (Cloud Identity Premium) | Free forever for up to 50 users (Cloud Identity Free) | $350B rev (Alphabet) |
| **[Rippling](https://www.rippling.com)** | Workforce identity directory linking HR, IT, and Finance systems so employee profile updates automatically propagate across payroll, devices, and SaaS permissions. | $8/user/mo (Rippling Unity + Identity) | 14-day guided demo/trial (no self-serve free tier) | $16.8B valuation |
| **[Okta Universal Directory](https://www.okta.com/products/universal-directory/)** | Cloud-native identity directory storing unlimited users, devices, and custom attributes while synchronizing bi-directionally with HRIS systems, Active Directory, and SaaS apps. | $2/user/mo (Universal Directory) | 30-day free trial (full Workforce Identity Cloud, up to 100 users) | $2.6B rev |
| **[PingDirectory](https://www.pingidentity.com/en/platform/pingdirectory.html)** | High-scale enterprise LDAP and JSON/SCIM user store engineered for hundreds of millions of identities, complex schemas, and multi-region active-active replication. | $3/user/mo (PingOne Workforce base) | 30-day free trial (full PingOne cloud sandbox) | $2.4B valuation (Ping Identity) |
| **[ForgeRock Directory Services (Ping Identity)](https://www.forgerock.com)** | Distributed, cloud-ready LDAPv3 and REST identity directory built for massive consumer (CIAM) and workforce scale with fine-grained access control. | $3/user/mo (PingOne / ForgeRock Identity Cloud) | 30-day free trial (developer sandbox, no CC required) | $2.4B valuation (Ping Identity) |
| **[CyberArk Identity](https://www.cyberark.com/products/workforce-identity/)** | Identity security directory combining workforce SSO, adaptive MFA, directory services, and privileged access controls across human and machine accounts. | $2/user/mo (Workforce Password Management / SSO) | 30-day free trial (full CyberArk Identity suite) | $1.0B rev |
| **[JumpCloud](https://jumpcloud.com)** | Open directory platform consolidating user and device management across LDAP, RADIUS, SSH, SAML/OIDC, and SCIM for macOS, Windows, and Linux fleets. | $9/user/mo (Core Directory) | Free forever for up to 10 users and 10 devices | $1.6B valuation |
| **[OneLogin (One Identity)](https://www.onelogin.com)** | Unified cloud directory and IAM platform featuring real-time Active Directory/LDAP connectors, Smart Hooks, and automated user lifecycle provisioning. | $2/user/mo (Starter / Advanced) | 30-day free trial (full Trusted Experience Platform) | $500M+ est. rev (One Identity) |
| **[Foxpass (by Splashtop)](https://www.foxpass.com)** | Cloud-hosted LDAP, RADIUS, and SSH key management directory built to synchronize with Google Workspace, Okta, and Entra ID for infrastructure authentication. | $3/user/mo (Cloud LDAP/RADIUS) | 14-day free trial (full features, no CC required) | $100M+ est. rev (Splashtop) |
| **[SecureW2 Cloud RADIUS & Directory](https://www.securew2.com)** | Cloud-based PKI and identity directory service enabling certificate-driven 802.1X Wi-Fi/VPN authentication integrated with major cloud IdPs. | $5/user/mo (JoinNow Cloud RADIUS) | 14-day free trial (guided POC environment) | $30M est. rev |



## 🛠️ Open-Source GitHub Projects

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Enterprise open-source Identity and Access Management (IAM) server featuring a built-in user directory, LDAP/Active Directory federation, OIDC/SAML, and fine-grained RBAC.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Open-source authentication and authorization server providing SSO and 2FA backed by LDAPv3 or file-based user directories.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible, modern open-source Identity Provider offering a unified user/group directory, built-in LDAP and RADIUS Outposts, and SCIM 2.0 provisioning.

- **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native, headless user management and identity directory powered by customizable JSON Schemas for user profiles, credentials, and multi-factor flows.

- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers)  
  UI-first open-source IAM and user directory platform built on Casbin with multi-organization hierarchies, LDAP sync, and OAuth/OIDC/SAML support.

- **[Logto](https://github.com/logto-io/logto)** [![GitHub stars](https://img.shields.io/github/stars/logto-io/logto?style=social&color=white)](https://github.com/logto-io/logto/stargazers)  
  Open-source customer and workforce identity directory providing RBAC, multi-tenant organizations, Management APIs, and OIDC/OAuth 2.1 authentication.

- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Cloud-native open-source identity platform built on event sourcing with multi-tenant organizations, audit-ready user directories, and OIDC/SAML/OAuth2 support.

- **[Dex](https://github.com/dexidp/dex)** [![GitHub stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers)  
  Open-source OpenID Connect (OIDC) identity andfederation service that acts as a portal to LDAP, SAML, and external identity directories.

- **[Kanidm](https://github.com/kanidm/kanidm)** [![GitHub stars](https://img.shields.io/github/stars/kanidm/kanidm?style=social&color=white)](https://github.com/kanidm/kanidm/stargazers)  
  Modern, security-hardened identity management platform written in Rust providing a native directory, POSIX UID/GID accounts, SSH key distribution, RADIUS, and OAuth2/OIDC.

- **[LLDAP (Light LDAP)](https://github.com/lldap/lldap)** [![GitHub stars](https://img.shields.io/github/stars/lldap/lldap?style=social&color=white)](https://github.com/lldap/lldap/stargazers)  
  Lightweight, opinionated authentication server written in Rust featuring a simplified LDAP interface, GraphQL API, and clean web UI for self-hosted environments.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  High-performance, flexible authorization/permission engine inspired by Google Zanzibar, ideal for pairing with universal user directories.

- **[FreeRADIUS](https://github.com/FreeRADIUS/freeradius-server)** [![GitHub stars](https://img.shields.io/github/stars/FreeRADIUS/freeradius-server?style=social&color=white)](https://github.com/FreeRADIUS/freeradius-server/stargazers)  
  Industry-standard open-source RADIUS server bridging universal LDAP and Active Directory user directories to Wi-Fi (802.1X), VPN, and network switch authentication.

- **[Samba Active Directory](https://github.com/samba-team/samba)** [![GitHub stars](https://img.shields.io/github/stars/samba-team/samba?style=social&color=white)](https://github.com/samba-team/samba/stargazers)  
  Full-featured open-source Active Directory Domain Controller implementing LDAP, Kerberos KDC, SMB/CIFS, Group Policy Objects (GPOs), and DNS.

- **[FreeIPA](https://github.com/freeipa/freeipa)** [![GitHub stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white)](https://github.com/freeipa/freeipa/stargazers)  
  Integrated Linux security and identity management domain uniting 389 Directory Server, MIT Kerberos, Dogtag PKI, DNS, sudo, and HBAC policies.

- **[OpenLDAP](https://github.com/openldap/openldap)** [![GitHub stars](https://img.shields.io/github/stars/openldap/openldap?style=social&color=white)](https://github.com/openldap/openldap/stargazers)  
  Foundational, high-performance open-source implementation of the Lightweight Directory Access Protocol (LDAPv3) supporting multi-master replication, custom schemas, and overlays.

- **[389 Directory Server](https://github.com/389ds/389-ds-base)** [![GitHub stars](https://img.shields.io/github/stars/389ds/389-ds-base?style=social&color=white)](https://github.com/389ds/389-ds-base/stargazers)  
  Enterprise-grade open-source LDAPv3 server (upstream for Red Hat Directory Server) offering multi-supplier replication, dynamic schema updates, and high concurrency.

- **[MidPoint (Evolveum)](https://github.com/Evolveum/midpoint)** [![GitHub stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  Comprehensive open-source Identity Governance and Administration (IGA) engine acting as a meta-directory to reconcile and synchronize identities across HR, LDAP, and apps.

- **[Apache Syncope](https://github.com/apache/syncope)** [![GitHub stars](https://img.shields.io/github/stars/apache/syncope?style=social&color=white)](https://github.com/apache/syncope/stargazers)  
  Open-source enterprise digital identity manager providing centralized directory synchronization, role provisioning, and connectors for LDAP, Active Directory, and SQL.

- **[Apache Directory Server (ApacheDS)](https://github.com/apache/directory-server)** [![GitHub stars](https://img.shields.io/github/stars/apache/directory-server?style=social&color=white)](https://github.com/apache/directory-server/stargazers)  
  Extensible, embeddable open-source LDAPv3 and Kerberos server written in Java, paired with Apache Directory Studio for visual schema and entry browsing.

- **[SSSD (System Security Services Daemon)](https://github.com/SSSD/sssd)** [![GitHub stars](https://img.shields.io/github/stars/SSSD/sssd?style=social&color=white)](https://github.com/SSSD/sssd/stargazers)  
  Essential Linux client daemon connecting hosts to central LDAP, FreeIPA, and Active Directory domains with offline credential caching and sudo/SSH key lookup.

- **[OpenDJ (Open Identity Platform)](https://github.com/OpenIdentityPlatform/OpenDJ)** [![GitHub stars](https://img.shields.io/github/stars/OpenIdentityPlatform/OpenDJ?style=social&color=white)](https://github.com/OpenIdentityPlatform/OpenDJ/stargazers)  
  Community-maintained open-source LDAPv3 directory server fork featuring REST-to-LDAP gateways, multi-master replication, and high-throughput read/write scaling.

- **[Gluu Server / Janssen Project](https://github.com/JanssenProject/jans)** [![GitHub stars](https://img.shields.io/github/stars/JanssenProject/jans?style=social&color=white)](https://github.com/JanssenProject/jans/stargazers)  
  Cloud-native open-source IAM and digital identity platform supporting pluggable persistence backends, SCIM 2.0 user directories, and OAuth/OIDC federation.

- **[LemonLDAP::NG](https://github.com/LemonLDAPNG/lemonldap-ng)** [![GitHub stars](https://img.shields.io/github/stars/LemonLDAPNG/lemonldap-ng?style=social&color=white)](https://github.com/LemonLDAPNG/lemonldap-ng/stargazers)  
  Mature open-source WebSSO, access management, and identity federation portal backed by LDAP, SQL, or Active Directory user stores.

### ✨ Additional Strong Open-Source Options

- **[Apache Directory Studio](https://github.com/apache/directory-studio)** [![GitHub stars](https://img.shields.io/github/stars/apache/directory-studio?style=social&color=white)](https://github.com/apache/directory-studio/stargazers) for a cross-platform desktop LDAP browser, schema editor, and LDIF management tool.
- **[LAM (LDAP Account Manager)](https://github.com/LDAPAccountManager/lam)** [![GitHub stars](https://img.shields.io/github/stars/LDAPAccountManager/lam?style=social&color=white)](https://github.com/LDAPAccountManager/lam/stargazers) for a web-based frontend to manage users, groups, Samba/Posix accounts, and self-service password resets in OpenLDAP.
- **[phpLDAPadmin](https://github.com/leenooks/phpLDAPadmin)** [![GitHub stars](https://img.shields.io/github/stars/leenooks/phpLDAPadmin?style=social&color=white)](https://github.com/leenooks/phpLDAPadmin/stargazers) for a classic, lightweight web administration interface for inspecting and editing LDAP directory trees.
- **[PWM](https://github.com/pwm-project/pwm)** [![GitHub stars](https://img.shields.io/github/stars/pwm-project/pwm?style=social&color=white)](https://github.com/pwm-project/pwm/stargazers) for an open-source self-service password reset, challenge-response, and user activation portal for LDAP directories.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Universal-Identity-Directory&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Universal-Identity-Directory&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Universal Identity Directory**! If this curated directory helped you evaluate cloud IAM platforms or self-hosted LDAP/SCIM solutions, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects
- 📣 **Sharing** it with your engineering and security teams

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — **Buy me a coffee / Sponsor on GitHub**
