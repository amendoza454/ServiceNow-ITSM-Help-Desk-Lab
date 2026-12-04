# ServiceNow ITSM & Help Desk Lab

## Project Overview

This project simulates an enterprise IT service management (ITSM) environment for Northstar Medical Group (NMG), a fictional healthcare organization.

Using a ServiceNow Personal Developer Instance (PDI) alongside an existing Windows Active Directory environment hosted in Oracle VirtualBox, this lab establishes the infrastructure necessary to simulate real-world Tier 1 IT help desk operations.

The project focuses on organizational configuration, user administration, role-based access control (RBAC), configuration management, incident management, and technical troubleshooting.

---

## Project Objectives

* Configure an enterprise organizational structure within ServiceNow.
* Provision employee and IT technician accounts.
* Implement group-based role assignment and least-privilege access.
* Configure a dedicated IT Help Desk assignment group.
* Verify technician access to Service Operations Workspace.
* Register Windows infrastructure within the Configuration Management Database (CMDB).
* Establish an environment for hands-on incident management and troubleshooting.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| ServiceNow PDI | IT service management platform |
| Service Operations Workspace | Technician workspace and incident management |
| ServiceNow CMDB | Configuration item management |
| Active Directory Domain Services | Identity and access management |
| Windows Server 2019 | Domain controller |
| Windows 11 Pro | Enterprise client workstation |
| Oracle VirtualBox | Virtual infrastructure |
| Group Policy | Centralized workstation management |
| DNS | Domain name resolution |
| GitHub | Technical documentation |

---

## Lab Architecture

The lab consists of a cloud-hosted ServiceNow instance and a local virtualized Windows domain environment.

```text
             ServiceNow PDI
                    |
          Service Operations Workspace
                    |
             NMG IT Help Desk
                    |
        Incident Management / CMDB
                    |
         Manual Operational Integration
                    |
        Oracle VirtualBox Environment
                    |
         Internal Network: NMG-Lan
                    |
          +---------+---------+
          |                   |
      NMG-DC01            NMG-WS01
   Windows Server 2019   Windows 11 Pro
   AD DS / DNS / GPO     Domain Workstation
          |                   |
          +---------+---------+
                    |
                 NMG.com
```

ServiceNow and the Windows environment are operationally connected through manually registered configuration items and simulated incident workflows. Automated discovery, directory synchronization, and MID Server integration are outside the current project scope.

### Infrastructure Specifications

| Configuration | NMG-DC01 | NMG-WS01 |
|---|---|---|
| Device Type | Domain Controller | Workstation |
| Operating System | Windows Server 2019 | Windows 11 Pro |
| Architecture | 64-bit | 64-bit |
| RAM | 4 GB | 4 GB |
| Virtual Processors | 2 | 2 |
| Virtual Disk | 40 GB | 64 GB |
| Domain | NMG.com | NMG.com |
| Hypervisor | Oracle VirtualBox | Oracle VirtualBox |
| Network | NMG-Lan / NAT | NMG-Lan / NAT |

---

# Phase 1 - ServiceNow Infrastructure Configuration

## 1. Company Configuration

Created Northstar Medical Group as a company record within ServiceNow to establish the organizational identity of the simulated enterprise.

This company record provides an organizational reference for infrastructure configuration items and other ServiceNow records.

![Company Record](Screenshots/Infrastructure/01_Company_Record.webp)

---

## 2. Organizational Department Structure

Created four departments to represent the existing organizational structure within the Active Directory environment.

| Department | Function |
|---|---|
| NMG - HR | Human Resources |
| NMG - Finance | Financial Operations |
| NMG - IT | Information Technology |
| NMG - Operations | Business Operations |

This structure supports employee organization and provides departmental context for future incident management scenarios.

![Organizational Departments](Screenshots/Infrastructure/02_Organizational_Departments.webp)

---

## 3. Employee User Provisioning

Created employee user records within ServiceNow to represent personnel across Northstar Medical Group.

These accounts provide caller identities for simulated help desk incidents and allow incidents to be associated with individual employees.

![Employee User Records](Screenshots/Infrastructure/03_Employee_User_Records.webp)

### Department Assignment

Associated employee accounts with their respective organizational departments to maintain a structured user directory.

![Employee Department Assignment](Screenshots/Infrastructure/04_Employee_Department_Assignment.webp)

---

## 4. IT Help Desk Assignment Group

Created a dedicated assignment group named NMG- IT Help Desk.

The group represents the Tier 1 technical support team responsible for:

* Incident management
* End-user technical support
* Windows workstation troubleshooting
* Account and access-related issues
* Network connectivity troubleshooting
* Incident escalation

![IT Help Desk Group](Screenshots/Infrastructure/05_IT_Help_Desk_Group.webp)

---

## 5. Role-Based Access Control (RBAC)

Assigned the ServiceNow `itil` role to the IT Help Desk group rather than relying on individual role assignments.

This approach demonstrates group-based access management and simplifies technician provisioning.

The `itil` role provides access to core IT service management functionality, subject to the instance's configured access controls.

![ITIL Group Role](Screenshots/Infrastructure/06_IT_Help_Desk_ITIL_Role.webp)

---

## 6. IT Help Desk Technician Account

Created a dedicated technician account separate from the default System Administrator account.

| Attribute | Configuration |
|---|---|
| User ID | amendoza |
| Job Title | IT Help Desk Technician |
| Department | NMG - IT |
| Assignment Group | NMG- IT Help Desk |
| Primary ITSM Role | itil |

Separating administrative and technician responsibilities supports the principle of least privilege.

![Technician Account](Screenshots/Infrastructure/07_Technician_Account.webp)

### Group Membership

Added the technician account to the NMG- IT Help Desk assignment group.

![Help Desk Group Membership](Screenshots/Infrastructure/08_Help_Desk_Group_Membership.webp)

### Inherited Role Verification

Verified that the technician account successfully inherited the active `itil` role through group membership.

This confirms that group-based role assignment is functioning as intended.

![Technician Inherited Roles](Screenshots/Infrastructure/09_Technician_Inherited_Roles.webp)

---

## 7. Service Operations Workspace Verification

Authenticated using the dedicated technician account and verified access to Service Operations Workspace.

The workspace provides a centralized interface for managing incidents, assigned work, and service desk operations.

![Technician Workspace](Screenshots/Infrastructure/09A_Technician_Workspace.webp)

### Incident Management Access

Verified that the technician account could access the incident management list.

This confirms that the account can access the incident interface using its assigned ITSM permissions.

![Technician Incident Access](Screenshots/Infrastructure/09B_Technician_Incident_Access.webp)

---

## 8. Configuration Management Database (CMDB)

Registered the existing Windows infrastructure as configuration items within the ServiceNow CMDB.

Configuration items allow technicians to associate incidents with affected infrastructure components and reference relevant system information during troubleshooting.

### Domain Controller - NMG-DC01

| Attribute | Configuration |
|---|---|
| CI Name | NMG-DC01 |
| CI Class | Windows Server |
| Company | Northstar Medical Group |
| Operating System | Windows Server 2019 |
| Domain | NMG.com |
| Internal IP Address | 192.168.50.10 |
| RAM | 4096 MB |

Primary infrastructure responsibilities:

* Active Directory Domain Services
* Domain authentication
* DNS services
* Group Policy management
* Departmental file shares

![Domain Controller CI](Screenshots/Infrastructure/10_Domain_Controller_CI.webp)

### Workstation - NMG-WS01

| Attribute | Configuration |
|---|---|
| CI Name | NMG-WS01 |
| CI Class | Computer |
| Company | Northstar Medical Group |
| Operating System | Windows 11 Pro (64-bit) |
| Domain | NMG.com |
| RAM | 4096 MB |

The workstation represents an enterprise endpoint used to simulate employee authentication, resource access, network connectivity, and Windows troubleshooting scenarios.

![Workstation CI](Screenshots/Infrastructure/11_Workstation_CI.webp)

### CMDB Inventory Verification

Verified that both infrastructure configuration items are present within the ServiceNow computer inventory.

This establishes the configuration management foundation required to associate future incidents with affected devices.

![CMDB Inventory](Screenshots/Infrastructure/12_CMDB_Inventory.webp)

---

# Phase 2 - Incident Management & Troubleshooting

Status: Planned

The next phase of this project will focus on simulating enterprise help desk incidents using ServiceNow and the existing Windows infrastructure.

## Planned Troubleshooting Scenarios

| Scenario | Technical Area | Status |
|---|---|---|
| Active Directory account lockout | Identity Management | Planned |
| Password reset and authentication failure | Identity Management | Planned |
| DNS resolution failure | Networking | Planned |
| Network connectivity failure | Networking | Planned |
| Shared drive access denied | File Permissions | Planned |
| Printer unavailable or offline | Peripheral Support | Planned |
| Group Policy application failure | Windows Administration | Planned |
| Slow workstation performance | Endpoint Support | Planned |

## Incident Management Workflow

Each simulated incident will follow a structured troubleshooting process:

1. Incident identification and logging.
2. Caller and affected configuration item identification.
3. Impact and urgency assessment.
4. Assignment to the IT Help Desk.
5. Initial investigation and diagnostic questioning.
6. Technical troubleshooting.
7. Root cause identification.
8. Resolution and functionality verification.
9. Documentation of work notes and resolution details.
10. Incident resolution and closure.

---

# Phase 3 - Knowledge Management

Status: Planned

Knowledge base articles will be developed from completed troubleshooting scenarios to document repeatable technical solutions and support consistent incident resolution.

Planned documentation includes:

* Active Directory account lockout resolution
* DNS and network connectivity troubleshooting
* Shared drive permission troubleshooting
* Windows printer troubleshooting
* Workstation performance diagnostics

---

## Skills Demonstrated

### IT Service Management

* ServiceNow administration
* Organizational configuration
* User provisioning
* Assignment group configuration
* Service Operations Workspace navigation
* Incident management interface navigation
* Configuration management

### Identity and Access Management

* Role-based access control
* Group-based role inheritance
* Technician account provisioning
* Administrative and technician account separation
* Least-privilege access principles

### Windows Infrastructure

* Active Directory Domain Services
* Windows Server administration
* Windows endpoint management
* DNS infrastructure
* Group Policy
* Virtualized enterprise networking

### Technical Documentation

* Infrastructure documentation
* Configuration verification
* Screenshot-based evidence collection
* GitHub repository management

---

## Related Projects

This project extends my existing Active Directory and Windows infrastructure labs by introducing an enterprise IT service management platform.

Additional infrastructure and access management projects are available on my GitHub profile.

[View My GitHub Portfolio](https://github.com/amendoza454)

---

## Project Status

- [x] ServiceNow Personal Developer Instance configuration
- [x] Company and department configuration
- [x] Employee user provisioning
- [x] IT Help Desk assignment group
- [x] Group-based ITIL role assignment
- [x] Technician account configuration
- [x] Inherited role verification
- [x] Service Operations Workspace verification
- [x] Incident management access verification
- [x] Domain controller CI registration
- [x] Workstation CI registration
- [x] CMDB inventory verification
- [ ] Incident creation and assignment
- [ ] Incident prioritization and SLA management
- [ ] Hands-on troubleshooting scenarios
- [ ] Knowledge base article development
- [ ] Video walkthrough

---

## Disclaimer

Northstar Medical Group is a fictional organization created for educational purposes. All employee records, infrastructure configurations, and incident scenarios are part of a simulated lab environment.

No production systems, patient information, or real organizational data are used.

