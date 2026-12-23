# 🐧 Backup Linux File Server

**Project 03 | Home Lab Portfolio**

**Completed:** November 2026

**Focus Areas:** Linux Administration | Active Directory Integration | Identity and Access Management | File Server Redundancy | Infrastructure Security

---

## Project Overview

This project expanded my existing **Backrooms.local Small Office Project | Active Directory Home Lab** by introducing an Ubuntu-based backup file server into a simulated Windows domain environment.

The objective was to provide an alternative source of shared company files during planned maintenance of the primary TrueNAS file server while maintaining department-based access controls and least-privilege permissions.

The project involved integrating Linux with an existing Windows Active Directory infrastructure, configuring centralized authentication, implementing Linux filesystem permissions, and enabling cross-platform file sharing through Samba.

This project also provided an opportunity to develop practical Linux administration skills while preparing for the LPI Linux Essentials examination.

| Project Component | Scope |
|---|---|
| Implementation phases | 4 |
| File servers | 2 |
| Domain users | 8 |
| Departmental and public resource folders | 6 |
| Centralized Active Directory domains | 1 |
| Client and server integration | Windows and Linux |

---

## Table of Contents

- [Project Objectives](#project-objectives)
- [Simulated Business Scenario](#simulated-business-scenario)
- [Infrastructure Architecture](#infrastructure-architecture)
- [Technologies Used](#technologies-used)
- [Phase 1: Ubuntu Deployment and File Migration](#phase-1-ubuntu-deployment-and-file-migration)
- [Phase 2: Networking and Active Directory Integration](#phase-2-networking-and-active-directory-integration)
- [Phase 3: Linux Permissions and Access Management](#phase-3-linux-permissions-and-access-management)
- [Phase 4: Samba Configuration and Windows Integration](#phase-4-samba-configuration-and-windows-integration)
- [Testing and Validation](#testing-and-validation)
- [Security Considerations](#security-considerations)
- [Skills Demonstrated](#skills-demonstrated)
- [Future Improvements](#future-improvements)
- [Project Methodology](#project-methodology)
- [Project Conclusion](#project-conclusion)
- [Infrastructure Expansion](#infrastructure-expansion)

---

## Project Objectives

- Deploy an Ubuntu-based secondary file server using Microsoft Hyper-V.
- Recreate the existing company shared folder structure.
- Populate the file server with simulated company documents.
- Integrate Ubuntu with the existing Backrooms.local Active Directory domain.
- Configure centralized domain authentication.
- Implement department-based Linux filesystem permissions.
- Configure group ownership inheritance using setgid.
- Publish company resources through Samba.
- Validate authorized and unauthorized access from Windows and Linux.
- Provide an alternative file server during planned NAS maintenance.
- Develop practical cross-platform systems administration skills.

---

## Simulated Business Scenario

To establish a realistic workplace scenario, I used the internal mail server deployed during my previous Backrooms.local Small Office Project to simulate an email exchange between two IT department employees.

### Maintenance Notification

Marvin Leigh reported that the primary NAS required maintenance and identified a potential operational issue: without a secondary file server, employees would temporarily lose access to shared company resources.

### Proposed Solution

Ivan Beck approved the deployment of a spare Ubuntu machine as a secondary file server.

The proposed solution required the Ubuntu system to:

- Join the existing Backrooms.local domain.
- Recreate the existing shared folder structure.
- Maintain the intended departmental access permissions.
- Provide employees with an alternative location for accessing company resources.

This simulated assignment established the operational requirements for the project and provided a business-driven reason for introducing Linux into the existing infrastructure.

![Simulated internal email correspondence](Screenshots/IMG_5094.png)

*Figure 1: Simulated internal email correspondence establishing the business requirements for the secondary file server.*

---

## Infrastructure Architecture

The Ubuntu file server was integrated into the existing Backrooms.local infrastructure, utilizing Active Directory for centralized identity management and Samba for Windows-compatible file sharing.

### Logical Infrastructure Diagram

![Logical infrastructure diagram](Diagrams/01-logical-infrastructure.png)

### Infrastructure Components

| Component | Role |
|---|---|
| Windows Server 2022 | Existing domain controller and centralized identity infrastructure |
| Active Directory | Domain users, computers, and security groups |
| Physical TrueNAS Server | Primary company file server |
| Ubuntu Virtual Machine | Secondary company file server |
| Microsoft Hyper-V | Virtualization platform |
| Windows Clients | Departmental resource access and validation |
| Samba | SMB-compatible file sharing |
| Kerberos and Winbind | Domain authentication and identity integration |

> The secondary Ubuntu server provides an alternative SMB endpoint for accessing recreated company resources. Automated replication, continuous synchronization, and automatic failover were not implemented as part of this project.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Secondary file server operating system |
| Microsoft Hyper-V | Virtual machine deployment |
| Windows Server | Existing domain infrastructure |
| Active Directory Domain Services | Centralized identity management |
| DNS | Domain name resolution |
| Kerberos | Domain authentication |
| Samba | Cross-platform file sharing |
| Winbind | Active Directory user and group resolution |
| Name Service Switch (NSS) | Linux identity lookup integration |
| Pluggable Authentication Modules (PAM) | Domain user authentication within Linux |
| POSIX Permissions | Filesystem access control |
| Setgid | Group ownership inheritance |
| SMB | Network file access |
| Bash | Command-line administration |
| Windows | Client-side access validation |
| APT | Linux package management |

---

## Phase 1: Ubuntu Deployment and File Migration

### Virtual Machine Deployment

I deployed an Ubuntu virtual machine using Microsoft Hyper-V to serve as the secondary file server within the existing simulated office environment.

The initial implementation focused on recreating the company folder hierarchy and populating the new server with simulated company documents.

### Directory Structure

The existing company folder hierarchy was recreated under `/srv/Company-Shared`.

```text
/srv/Company-Shared/
│
├── Public/
│
├── IT-Department/
│
└── Main-Office/
    │
    ├── Finances/
    ├── Operations/
    ├── Human-Resources/
    └── Management/
```

### Directory Hierarchy Diagram

![Directory hierarchy diagram](Diagrams/02-directory-hierarchy.png)

Directory creation was performed using `mkdir -p` and Bash brace expansion.

The following commands illustrate the directory creation process:

```bash
sudo mkdir -p /srv/Company-Shared/{Public,IT-Department}

sudo mkdir -p /srv/Company-Shared/Main-Office/{Finances,Operations,Human-Resources,Management}
```

![Linux directory structure creation](Screenshots/IMG_5095.png)

*Figure 2: Creation of the company directory structure using Linux command-line utilities.*

### Mock Company File Migration

Simulated company documents were extracted from a compressed archive using `unzip`.

The extracted documents were then copied into their corresponding departmental directories using recursive copy operations and wildcards.

![Mock company file extraction](Screenshots/IMG_5096.png)

*Figure 3: Extraction of simulated company documents from a compressed archive.*

Following the migration, I used recursive directory listings to verify that the company folder hierarchy and its corresponding files were present on the Ubuntu server.

![Company file migration and verification](Screenshots/IMG_5097.png)

*Figure 4: Migration and verification of simulated company files within the recreated directory structure.*

### Linux Commands Practiced

| Command | Purpose |
|---|---|
| `mkdir -p` | Create nested directories |
| `unzip` | Extract compressed archives |
| `cp -r` | Recursively copy files and directories |
| `ls -lR` | Recursively inspect files and directories |
| `cd` | Navigate the filesystem |
| `pwd` | Display the current working directory |
| `sudo` | Execute privileged operations |

### Phase 1 Outcome

- Ubuntu virtual machine deployed.
- Company directory structure recreated.
- Mock company documents extracted and migrated.
- Directory structure and file placement verified.

---

## Phase 2: Networking and Active Directory Integration

### Network Configuration

The Ubuntu virtual machine was configured with two Hyper-V network adapters to provide connectivity to both the internal Backrooms.local environment and the internet.

![Network configuration diagram](Diagrams/03-network-configuration.png)

Network interfaces, connectivity, and DNS resolution were inspected using Linux networking utilities.

| Command | Purpose |
|---|---|
| `ip addr` | Inspect network interfaces and IP addresses |
| `ifconfig` | Inspect network interface configuration |
| `nmcli` | Inspect NetworkManager configuration |
| `ping` | Validate network connectivity |
| `nslookup` | Verify DNS name resolution |

### Kerberos Authentication

Kerberos, Samba, and Winbind were installed using the APT package manager.

The Kerberos configuration was modified to support authentication against the existing Active Directory domain.

Configuration file:

```text
/etc/krb5.conf
```

Kerberos authentication was validated using:

| Command | Purpose |
|---|---|
| `kinit` | Request a Kerberos authentication ticket |
| `klist` | Display and verify Kerberos tickets |

![Kerberos configuration](Screenshots/IMG_5103.png)

*Figure 5: Kerberos configuration supporting integration with the Backrooms.local Active Directory domain.*

### Samba Domain Configuration

Samba was configured with domain member settings and identity mapping configuration.

Configuration file:

```text
/etc/samba/smb.conf
```

The Samba configuration was validated using:

```bash
testparm
```

![Kerberos and Samba configuration validation](Screenshots/IMG_5104.png)

*Figure 6: Kerberos authentication and Samba configuration validation.*

### Active Directory Domain Join

The Ubuntu server was joined to the existing Backrooms.local domain using:

```bash
sudo net ads join -U Administrator
```

Successful domain membership was confirmed by verifying the newly created BACKROOMS-IT computer account in Active Directory Users and Computers.

| Domain Integration Component | Configuration |
|---|---|
| Active Directory domain | Backrooms.local |
| NetBIOS domain | BACKROOMS |
| Ubuntu computer account | BACKROOMS-IT |
| Authentication integration | Kerberos |
| Domain identity resolution | Winbind |

![Ubuntu computer account in Active Directory](Screenshots/IMG_5105.png)

*Figure 7: Verification of the BACKROOMS-IT computer account within Active Directory Users and Computers.*

### Domain User and Group Resolution

Linux identity lookup was configured through NSS and Winbind.

The Name Service Switch configuration was modified to support domain identity resolution.

```text
/etc/nsswitch.conf
```

Winbind services were restarted, and existing domain users were inspected to verify that their identities and security group memberships could be resolved within Linux.

```bash
id Marvin
id Clark
```

### Linux Domain User Authentication

PAM integration was enabled to support authentication using existing Active Directory accounts.

A successful authentication test was performed using the Marvin domain account.

```bash
su Marvin
whoami
pwd
```

![Domain join and Linux user authentication](Screenshots/IMG_5106.png)

*Figure 8: Domain integration, user and group resolution, and successful authentication using an existing Active Directory account.*

### Centralized Identity Integration

![Centralized identity integration diagram](Diagrams/04-centralized-identity-integration.png)

### Phase 2 Outcome

- Dual network adapter configuration implemented.
- Internal network connectivity and domain DNS resolution validated.
- Kerberos authentication configured.
- Samba domain member configuration validated.
- Ubuntu successfully joined to Backrooms.local.
- Active Directory computer account verified.
- Domain user and security group resolution established.
- Linux domain user authentication successfully tested.

---

## Phase 3: Linux Permissions and Access Management

### Group-Based Access Control

Existing Active Directory security groups were used to implement department-based access permissions within the Linux filesystem.

The objective was to mirror the intended access control design established during the previous Backrooms.local Small Office Project.

Group ownership and Linux filesystem permissions were configured to restrict access to authorized departmental users.

### Departmental Access Model

| User Category | Intended Resource Access |
|---|---|
| All Domain Users | Public |
| Main Office Users | Public, Finances, Operations |
| Authorized HR and Management Users | Public, Finances, Operations, Human Resources, Management |
| IT Department Users | Public, IT Department |

HR and Management users represent an authorized subset of Main Office personnel.

### Directory Group Ownership

The intended departmental group assignments were structured as follows:

| Directory | Associated Security Group |
|---|---|
| Public | SG-Public-RW |
| IT-Department | SG-ITDept-RW |
| Finances | Main Office End Users |
| Operations | Main Office End Users |
| Human-Resources | SG-HRManagement-RW |
| Management | SG-HRManagement-RW |

Parent directory permissions must also permit authorized users to traverse the required directory paths.

Group ownership was configured using `chgrp`, while filesystem permissions were configured using `chmod`.

![Linux directory group ownership configuration](Screenshots/IMG_5114.png)

*Figure 9: Configuration of domain-based group ownership within the Linux directory structure.*

![Departmental group ownership assignments](Screenshots/IMG_5115.png)

*Figure 10: Application and inspection of departmental group ownership assignments.*

### Understanding Linux Permission Notation

Linux filesystem permissions can be represented using symbolic and numeric notation.

Symbolic notation uses characters to represent permissions assigned to the owner, group, and other users.

Numeric notation, also referred to as octal notation, represents permission combinations using numeric values.

### Symbolic Permission Breakdown

The following example represents a directory with full owner and group permissions, no permissions for others, and setgid enabled.

```text
 d     rwx     rws     ---
 │      │       │       │
 │      │       │       └── Others
 │      │       └────────── Group
 │      └────────────────── Owner
 └───────────────────────── File Type
```

| Component | Meaning |
|---|---|
| `d` | Directory |
| `rwx` | Owner has read, write, and execute permissions |
| `rws` | Group has read, write, and execute permissions with setgid enabled |
| `---` | Other users have no permissions |

### Linux Permission Reference Chart

| Symbol | Numeric Value | Permission | Directory Behavior |
|---|---:|---|---|
| `r` | 4 | Read | List directory entries |
| `w` | 2 | Write | Modify directory entries, subject to required traversal permissions |
| `x` | 1 | Execute | Traverse or access the directory |
| `-` | 0 | No permission | Corresponding access is not granted |
| `s` | Special | Setgid with execute in the group position | Enables group ownership inheritance on directories |

### Octal Permission Reference Chart

| Octal Value | Symbolic Notation | Read | Write | Execute |
|---:|:---:|:---:|:---:|:---:|
| 0 | `---` | ❌ | ❌ | ❌ |
| 1 | `--x` | ❌ | ❌ | ✅ |
| 2 | `-w-` | ❌ | ✅ | ❌ |
| 3 | `-wx` | ❌ | ✅ | ✅ |
| 4 | `r--` | ✅ | ❌ | ❌ |
| 5 | `r-x` | ✅ | ❌ | ✅ |
| 6 | `rw-` | ✅ | ✅ | ❌ |
| 7 | `rwx` | ✅ | ✅ | ✅ |

### Special Permission Bits

Linux supports additional permission bits that modify standard filesystem permission behavior.

| Special Permission | Octal Value | Symbolic Indicator | Purpose |
|---|---:|---|---|
| Setuid | 4 | `s` or `S` in owner execute position | Allows eligible executable files to run with the file owner's effective identity |
| Setgid | 2 | `s` or `S` in group execute position | Enables group inheritance on directories and group identity behavior on eligible executables |
| Sticky Bit | 1 | `t` or `T` in others execute position | Restricts deletion and renaming within shared writable directories |

Setgid was the special permission bit relevant to this project's departmental directory structure.

### Project-Specific Permission Configuration

The directory permission mode used during this project included `2770`.

```text
 2      7      7      0
 │      │      │      │
 │      │      │      └── Others: No Access
 │      │      └───────── Group: Read, Write, Execute
 │      └──────────────── Owner: Read, Write, Execute
 └─────────────────────── Setgid Enabled
```

Equivalent directory permission representation:

```text
drwxrws---
```

| Permission Category | Read | Write | Execute |
|---|:---:|:---:|:---:|
| Owner | ✅ | ✅ | ✅ |
| Assigned Group | ✅ | ✅ | ✅ |
| Others | ❌ | ❌ | ❌ |

| Permission Component | Value |
|---|---|
| Special permission | Setgid |
| Owner permissions | 7 |
| Group permissions | 7 |
| Other permissions | 0 |
| Combined octal mode | `2770` |
| Symbolic directory representation | `drwxrws---` |

The numeric value `7` represents the combination of read, write, and execute permissions.

```text
Read + Write + Execute

  4  +   2   +    1    = 7
```

The leading `2` enables the setgid permission bit.

![Linux permissions and setgid configuration](Screenshots/IMG_5116.png)

*Figure 11: Configuration and inspection of Linux filesystem permissions and setgid behavior.*

### Departmental Access Control Matrix

The following matrix represents the intended departmental access model implemented within the Ubuntu file server.

| Resource | Standard Main Office Users | Authorized HR / Management Users | IT Department Users |
|---|:---:|:---:|:---:|
| Public | ✅ | ✅ | ✅ |
| IT Department | ❌ | ❌ | ✅ |
| Finances | ✅ | ✅ | ❌ |
| Operations | ✅ | ✅ | ❌ |
| Human Resources | ❌ | ✅ | ❌ |
| Management | ❌ | ✅ | ❌ |

**Legend:**

- ✅ Authorized access
- ❌ Restricted access

This access model was designed to enforce departmental separation while allowing all domain users to access common company resources.

The matrix represents the intended access policy. Representative access combinations were tested during implementation.

### Setgid Group Ownership Inheritance

Setgid was implemented to ensure that newly created files inherit the group ownership of their parent directory.

This supports consistent departmental group ownership when multiple authorized users create files within the same shared directory.

![Setgid group ownership inheritance diagram](Diagrams/05-setgid-group-inheritance.png)

Setgid controls group ownership inheritance. The read, write, and execute permissions assigned to newly created files are also influenced by file creation settings, including the Samba configuration for files created over SMB.

### Linux User-Level Access Validation

Rather than relying exclusively on administrative configuration, I tested the permissions from the perspective of multiple Active Directory domain users.

Testing included both successful access to authorized directories and expected permission denials when attempting to access restricted resources.

![Main Office user permission validation](Screenshots/IMG_5117.png)

*Figure 12: User-level validation of departmental filesystem permissions.*

![HR and Management access validation](Screenshots/IMG_5118.png)

*Figure 13: Validation of access to restricted departmental resources using an authorized domain account.*

![IT Department access restrictions](Screenshots/IMG_5119.png)

*Figure 14: Validation of departmental separation and unauthorized access restrictions.*

### Linux Access Test Results

| User Category | Resource Tested | Result |
|---|---|---|
| Main Office User | Finances | ✅ Allowed |
| Main Office User | Human Resources | ❌ Denied as intended |
| Main Office User | IT Department | ❌ Denied as intended |
| Authorized HR / Management User | Management | ✅ Allowed |
| IT Department User | Public | ✅ Allowed |
| IT Department User | IT Department | ✅ Allowed |
| IT Department User | Finances | ❌ Denied as intended |
| IT Department User | Management | ❌ Denied as intended |

These results demonstrated that representative department-based access restrictions were being enforced by the Linux filesystem.

### Phase 3 Outcome

- Departmental group ownership configured.
- Linux filesystem permissions implemented.
- Symbolic and octal permission notation applied.
- Setgid group ownership inheritance configured.
- Authorized departmental access validated.
- Unauthorized access restrictions validated.
- Least-privilege access principles demonstrated.

---

## Phase 4: Samba Configuration and Windows Integration

### Publishing the Company Share

The Company-Shared directory was published through Samba, allowing Windows clients to access company resources hosted on the Ubuntu file server.

The existing Active Directory identities and departmental permissions were used to maintain centralized access management.

Samba configuration file:

```text
/etc/samba/smb.conf
```

Samba file and directory permission settings were configured to support the intended access behavior for files created over the network.

![Samba share configuration](Screenshots/IMG_5133.png)

*Figure 15: Samba configuration within the existing Hyper-V and Active Directory lab environment.*

### Windows Client Access Validation

Testing was conducted from Windows clients using existing Active Directory user accounts.

The purpose of these tests was to verify that the Linux filesystem permissions continued to enforce the intended departmental access restrictions when resources were accessed over SMB.

### Public Resource Access

An IT department user successfully accessed public company resources hosted on the Ubuntu server.

![Successful Windows access to public resources](Screenshots/IMG_5134.png)

*Figure 16: Successful access to public company documents from a Windows client.*

### IT Department Resource Access

The IT department user successfully accessed authorized IT department resources.

![Successful Windows access to IT Department resources](Screenshots/IMG_5135.png)

*Figure 17: Successful access to IT department documentation from a Windows client.*

### Unauthorized Resource Access

The IT department user attempted to access restricted Main Office resources.

Access was denied as intended, demonstrating that the departmental access restrictions were being enforced across the Windows and Linux environments.

![Windows unauthorized access denial](Screenshots/IMG_5136.png)

*Figure 18: Windows access denial when attempting to access unauthorized Main Office resources.*

### Cross-Platform File Creation and Inheritance

An authorized HR and Management user accessed the Management directory from a Windows client and created a new company document.

The newly created file was subsequently inspected directly from Ubuntu to verify that it inherited the expected domain group ownership and permissions.

![Windows file creation and Linux permission verification](Screenshots/IMG_5137.png)

*Figure 19: Creation of a new Management document from Windows and corresponding Linux-side verification.*

![Additional Samba configuration and validation](Screenshots/IMG_5138.png)

*Figure 20: Additional Samba configuration and cross-platform file creation validation.*

### Cross-Platform File Creation Workflow

![Cross-platform file creation workflow](Diagrams/06-cross-platform-file-creation.png)

### Windows Access Test Results

| User Category | Test | Result |
|---|---|---|
| IT Department User | Access Public resources | ✅ Passed |
| IT Department User | Access IT Department resources | ✅ Passed |
| IT Department User | Attempt unauthorized Main Office access | ✅ Denied as intended |
| Authorized HR / Management User | Access Management resources | ✅ Passed |
| Authorized HR / Management User | Create a new file over SMB | ✅ Passed |
| Server-Side Verification | Confirm inherited domain group ownership | ✅ Passed |
| Server-Side Verification | Confirm expected file permissions | ✅ Passed |

### Phase 4 Outcome

- Samba network share successfully published.
- Windows-to-Linux SMB connectivity established.
- Authorized Windows file access validated.
- Unauthorized Windows file access denied.
- Cross-platform file creation successfully tested.
- Expected group ownership and permissions verified from Ubuntu.

---

## Testing and Validation

The project was validated across the Ubuntu server, existing Active Directory infrastructure, and Windows clients.

| Validation Test | Result |
|---|:---:|
| Ubuntu virtual machine deployment | ✅ Passed |
| Directory structure creation | ✅ Passed |
| Mock company file migration | ✅ Passed |
| Internal network connectivity | ✅ Passed |
| Domain DNS resolution | ✅ Passed |
| Kerberos ticket issuance | ✅ Passed |
| Samba configuration validation | ✅ Passed |
| Active Directory domain join | ✅ Passed |
| Domain user and group resolution | ✅ Passed |
| Linux domain user authentication | ✅ Passed |
| Departmental group ownership | ✅ Passed |
| Linux filesystem permission configuration | ✅ Passed |
| Setgid configuration | ✅ Passed |
| Authorized Linux directory access | ✅ Passed |
| Unauthorized Linux access prevention | ✅ Passed |
| Samba share publication | ✅ Passed |
| Windows SMB connectivity | ✅ Passed |
| Authorized Windows file access | ✅ Passed |
| Unauthorized Windows access prevention | ✅ Passed |
| Windows file creation | ✅ Passed |
| Inherited group ownership verification | ✅ Passed |
| Expected file permission verification | ✅ Passed |

### End-to-End Authentication and Authorization

The completed implementation demonstrated the relationship between centralized identity management, domain authentication, network file sharing, and Linux filesystem authorization.

![End-to-end authentication and authorization diagram](Diagrams/07-authentication-and-authorization.png)

This logical workflow illustrates how Active Directory identities, authentication services, Samba, and Linux filesystem permissions work together to provide controlled access to company resources.

Successful access tests and expected permission denials demonstrated that the Ubuntu server was functioning within the existing Windows domain environment.

---

## Security Considerations

The project incorporated several fundamental infrastructure security principles applicable to mixed Windows and Linux environments.

### Centralized Identity Management

Existing Active Directory accounts and security groups were utilized to support centralized identity management rather than establishing an independent set of local accounts for departmental file access.

### Authentication and Authorization

Kerberos and Winbind supported domain integration, while Linux filesystem permissions enforced access to departmental resources.

### Principle of Least Privilege

Users were granted access to resources relevant to their assigned departmental responsibilities.

Restricted Human Resources and Management resources were limited to appropriately authorized users.

### Departmental Separation

Main Office and IT Department resources were separated through group-based permissions.

Public resources remained available to all domain users.

### Group Ownership Inheritance

Setgid was implemented to maintain consistent departmental group ownership for newly created files.

### Cross-Platform Access Enforcement

Access restrictions were tested directly within Linux and from Windows clients accessing the Samba network share.

Both successful access and expected permission denials were included in the validation process.

### Permission Configuration Considerations

Directory and regular file permissions serve different purposes.

Directories require execute permissions for traversal, while ordinary documents generally do not require execute permissions.

A production implementation would further refine directory and regular file permission modes independently to avoid unnecessary executable permissions.

---

## Skills Demonstrated

### Linux Systems Administration

- Linux command-line administration.
- APT package management.
- Filesystem navigation.
- Directory creation and management.
- Archive extraction.
- Recursive file migration.
- Configuration file editing.
- Service management.
- Filesystem inspection and validation.

### Identity and Access Management

- Active Directory domain integration.
- Kerberos authentication.
- Winbind configuration.
- NSS integration.
- PAM integration.
- Domain user and group resolution.
- Security group-based authorization.
- Centralized identity management.

### Linux Filesystem Security

- POSIX filesystem permissions.
- Symbolic permission notation.
- Numeric and octal permission notation.
- Group ownership configuration.
- Setgid group ownership inheritance.
- Departmental access control.
- Least-privilege implementation.
- Authorized and unauthorized access testing.

### Networking and Cross-Platform Integration

- Hyper-V virtual network configuration.
- Network interface inspection.
- Network connectivity validation.
- DNS resolution.
- Samba configuration.
- SMB network file sharing.
- Windows and Linux interoperability.
- Cross-platform file creation and validation.

### Infrastructure Administration

- Virtual machine deployment.
- Secondary file server implementation.
- Infrastructure expansion.
- Business continuity planning.
- Technical troubleshooting.
- Functional testing and validation.
- Technical documentation.

---

## Future Improvements

Potential enhancements to the existing infrastructure include:

| Enhancement | Potential Benefit |
|---|---|
| Automated file synchronization | Maintain consistent company files across both servers |
| Scheduled backup procedures | Improve data protection and recoverability |
| Automated failover | Reduce manual intervention during service interruptions |
| Availability monitoring | Identify file server connectivity and service issues |
| Recovery testing | Validate restoration and continuity procedures |
| Refined directory and file permission policies | Improve permission consistency and reduce unnecessary access |
| Additional logging and auditing | Improve visibility into file access and administrative activity |

These enhancements represent potential future improvements and were not implemented as part of the completed project.

---

## Project Methodology

This project was a self-directed learning initiative designed to develop practical Linux administration, infrastructure integration, and identity and access management skills.

Throughout the project, I used technical documentation, online resources, and AI as a technical assistant and learning guide to support research, implementation, troubleshooting, project documentation, and progress tracking.

My contributions included infrastructure planning, design decisions, hands-on configuration, deployment, integration, testing, and validation.

I distinguish between work completed with AI guidance and components generated entirely by AI. Any fully AI-generated scripts, applications, or other components are explicitly identified within the relevant project documentation.

The explanatory diagrams and documentation were generated with AI assistance based on my project implementation and documented results.

---

## Project Conclusion

This project successfully expanded my existing Backrooms.local simulated small-office infrastructure by introducing an Ubuntu-based secondary file server.

Through Active Directory integration, Kerberos authentication, Winbind, Samba file sharing, and Linux group-based permissions, the secondary server provided an alternative location for accessing simulated company resources.

Successful testing from both Linux and Windows demonstrated that representative departmental access restrictions, centralized authentication, and group ownership inheritance were functioning as intended.

The project strengthened my practical understanding of Linux systems administration, centralized identity management, cross-platform infrastructure integration, and infrastructure security while reinforcing concepts covered in the LPI Linux Essentials examination.

It also established additional experience with identity integration and access management, providing a foundation for my next home lab project focused on extending the existing on-premises infrastructure into a hybrid cloud environment.

---

## Infrastructure Expansion

This project represents the third stage of my expanding home lab infrastructure.

![Infrastructure expansion diagram](Diagrams/08-infrastructure-expansion.png)

| Project | Primary Focus |
|---|---|
| 01 - Secure TrueNAS Home NAS Deployment | Storage infrastructure, secure access, and NAS administration |
| 02 - Backrooms.local Small Office Project \| Active Directory Home Lab | Centralized identity, Windows Server administration, and simulated office infrastructure |
| **03 - Backup Linux File Server** | **Linux administration, cross-platform integration, and file server redundancy** |
| 04 - Hybrid Cloud Identity and Access Management | Hybrid cloud identity, Microsoft Entra ID, authentication, and access management |

---

## Project Navigation

## Project Navigation

<p align="center">
<a href="https://github.com/whoami-tylerjackson01/Backrooms.local-Small-Office-AD-Home-Lab/blob/main/README.md">⬅ Previous Project: Backrooms.local Small Office Project | Active Directory Home Lab</a><br>
<a href="https://github.com/whoami-tylerjackson01/Hybrid-Cloud-Identity-and-Access-Management">Next Project: Hybrid Cloud Identity and Access Management ➡</a><br>
<a href="https://github.com/whoami-tylerjackson01/Hybrid-Cloud-Identity-and-Access-Management">⬅ Return to Main Portfolio</a>
</p>
