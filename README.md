# Awesome-Universal-Identity-Directory

# Top Universal Identity Directory Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud Directories, LDAP/X.500 Servers, Active Directory Compatibility, SCIM User Stores & Unified Identity Graphs*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Universal Identity Directories**. These tools act as the central authoritative source of truth for workforce, customer, and machine identities—unifying user profiles, custom schemas, group hierarchies, credentials, and directory protocols (LDAP, Kerberos, RADIUS, OIDC, SAML, and SCIM 2.0) across on-premises and cloud environments.

**Examples** include Okta Universal Directory, JumpCloud, Microsoft Entra ID, PingDirectory, Google Cloud Identity, OneLogin, ForgeRock, Rippling, CyberArk Identity, and Foxpass (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted LDAPv3 servers, Active Directory domain controllers, modern Rust/Go identity directories, and Identity Governance & Administration (IGA) stores — ideal for IAM architects, systems administrators, DevOps engineers, and organizations building sovereign identity infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Okta Universal Directory](https://okta.com)**  
  Cloud-native identity directory storing unlimited users, devices, and custom attributes while synchronizing bi-directionally with HRIS systems, Active Directory, and SaaS apps.

- **[JumpCloud](https://jumpcloud.com)**  
  Open directory platform consolidating user and device management across LDAP, RADIUS, SSH, SAML/OIDC, and SCIM for macOS, Windows, and Linux fleets.

- **[Microsoft Entra ID](https://microsoft.com)**  
  Enterprise cloud identity and access directory providing Conditional Access, hybrid AD synchronization, B2B/B2C external identities, and unified app governance.

- **[PingDirectory](https://pingidentity.com)**  
  High-scale enterprise LDAP and JSON/SCIM user store engineered for hundreds of millions of identities, complex schemas, and multi-region active-active replication.

- **[Google Cloud Identity](https://google.com)**  
  Identity-as-a-Service (IDaaS) and Enterprise Mobility Management (EMM) directory managing users, groups, organizational units, and SSO across Google and third-party apps.

- **[OneLogin (One Identity)](https://oneidentity.com)**  
  Unified cloud directory and IAM platform featuring real-time Active Directory/LDAP connectors, Smart Hooks, and automated user lifecycle provisioning.

- **[ForgeRock Directory Services (Ping Identity)](https://forgerock.com)**  
  Distributed, cloud-ready LDAPv3 and REST identity directory built for massive consumer (CIAM) and workforce scale with fine-grained access control.

- **[Rippling](https://rippling.com)**  
  Workforce identity directory linking HR, IT, and Finance systems so employee profile updates automatically propagate across payroll, devices, and SaaS permissions.

- **[CyberArk Identity](https://cyberark.com)**  
  Identity security directory combining workforce SSO, adaptive MFA, directory services, and privileged access controls across human and machine accounts.

- **[Foxpass (by Splashtop)](https://foxpass.com)**  
  Cloud-hosted LDAP, RADIUS, and SSH key management directory built to synchronize with Google Workspace, Okta, and Entra ID for infrastructure authentication.

- **[AWS Directory Service](https://amazon.com)**  
  Managed cloud directory offering AWS Managed Microsoft AD and Simple AD for domain-joining EC2 instances, RDS databases, and enterprise workloads.

- **[SecureW2 Cloud RADIUS & Directory](https://securew2.com)**  
  Cloud-based PKI and identity directory service enabling certificate-driven 802.1X Wi-Fi/VPN authentication integrated with major cloud IdPs.

## Open-Source GitHub Projects

- **[OpenLDAP](https://github.com)**  
  Foundational, high-performance open-source implementation of the Lightweight Directory Access Protocol (LDAPv3) supporting multi-master replication, custom schemas, and overlays.

- **[389 Directory Server](https://github.com)**  
  Enterprise-grade open-source LDAPv3 server (upstream for Red Hat Directory Server) offering multi-supplier replication, dynamic schema updates, and high concurrency.

- **[FreeIPA](https://github.com)**  
  Integrated Linux security and identity management domain uniting 389 Directory Server, MIT Kerberos, Dogtag PKI, DNS, sudo, and HBAC policies.

- **[Samba Active Directory](https://github.com)**  
  Full-featured open-source Active Directory Domain Controller implementing LDAP, Kerberos KDC, SMB/CIFS, Group Policy Objects (GPOs), and DNS.

- **[Keycloak](https://github.com)**  
  Enterprise open-source Identity and Access Management (IAM) server featuring a built-in user directory, LDAP/Active Directory federation, OIDC/SAML, and fine-grained RBAC.

- **[Authentik](https://github.com)**  
  Flexible, modern open-source Identity Provider offering a unified user/group directory, built-in LDAP and RADIUS Outposts, and SCIM 2.0 provisioning.

- **[Kanidm](https://github.com)**  
  Modern, security-hardened identity management platform written in Rust providing a native directory, POSIX UID/GID accounts, SSH key distribution, RADIUS, and OAuth2/OIDC.

- **[LLDAP (Light LDAP)](https://github.com)**  
  Lightweight, opinionated authentication server written in Rust featuring a simplified LDAP interface, GraphQL API, and clean web UI for self-hosted environments.

- **[ZITADEL](https://github.com)**  
  Cloud-native open-source identity platform built on event sourcing with multi-tenant organizations, audit-ready user directories, and OIDC/SAML/OAuth2 support.

- **[Ory Kratos](https://github.com)**  
  Cloud-native, headless user management and identity directory powered by customizable JSON Schemas for user profiles, credentials, and multi-factor flows.

- **[Apache Directory Server (ApacheDS)](https://github.com)**  
  Extensible, embeddable open-source LDAPv3 and Kerberos server written in Java, paired with Apache Directory Studio for visual schema and entry browsing.

- **[OpenDJ (Open Identity Platform)](https://github.com)**  
  Community-maintained open-source LDAPv3 directory server fork featuring REST-to-LDAP gateways, multi-master replication, and high-throughput read/write scaling.

- **[MidPoint (Evolveum)](https://github.com)**  
  Comprehensive open-source Identity Governance and Administration (IGA) engine acting as a meta-directory to reconcile and synchronize identities across HR, LDAP, and apps.

- **[Apache Syncope](https://github.com)**  
  Open-source enterprise digital identity manager providing centralized directory synchronization, role provisioning, and connectors for LDAP, Active Directory, and SQL.

- **[Gluu Server / Janssen Project](https://github.com)**  
  Cloud-native open-source IAM and digital identity platform supporting pluggable persistence backends, SCIM 2.0 user directories, and OAuth/OIDC federation.

- **[Casdoor](https://github.com)**  
  UI-first open-source IAM and user directory platform built on Casbin with multi-organization hierarchies, LDAP sync, and OAuth/OIDC/SAML support.

- **[Logto](https://github.com)**  
  Open-source customer and workforce identity directory providing RBAC, multi-tenant organizations, Management APIs, and OIDC/OAuth 2.1 authentication.

- **[lemonldap-ng](https://github.com)**  
  Mature open-source WebSSO, access management, and identity federation portal backed by LDAP, SQL, or Active Directory user stores.

- **[FreeRADIUS](https://github.com)**  
  Industry-standard open-source RADIUS server bridging universal LDAP and Active Directory user directories to Wi-Fi (802.1X), VPN, and network switch authentication.

- **[SSSD (System Security Services Daemon)](https://github.com)**  
  Essential Linux client daemon connecting hosts to central LDAP, FreeIPA, and Active Directory domains with offline credential caching and sudo/SSH key lookup.

### Additional Strong Open-Source Options

- **[Apache Directory Studio](https://github.com)** for a cross-platform desktop LDAP browser, schema editor, and LDIF management tool.
- **[LAM (LDAP Account Manager)](https://github.com)** for a web-based frontend to manage users, groups, Samba/Posix accounts, and self-service password resets in OpenLDAP.
- **[phpLDAPadmin](https://github.com)** for a classic, lightweight web administration interface for inspecting and editing LDAP directory trees.
- **[PWM](https://github.com)** for an open-source self-service password reset, challenge-response, and user activation portal for LDAP directories.
- **[OpenFGA](https://github.com)** for pairing universal user directories with Zanzibar-style fine-grained relationship authorization graphs.
