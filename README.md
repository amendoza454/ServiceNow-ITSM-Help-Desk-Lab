# ServiceNow ITSM & Help Desk Lab

## Project Overview

This project simulates an enterprise IT Service Desk environment for Northstar Medical Group (NMG), a fictional healthcare organization.

Using a ServiceNow Personal Developer Instance (PDI) alongside an existing Active Directory virtual lab, I configured an organizational structure, employee accounts, role-based access control (RBAC), an IT Help Desk assignment group, and a Configuration Management Database (CMDB) inventory.

The objective is to develop practical experience with enterprise IT support, incident management, technical troubleshooting, access management, and IT Service Management (ITSM).

---

## Technologies Used

* ServiceNow Personal Developer Instance (PDI)
* Service Operations Workspace (SOW)
* IT Service Management (ITSM)
* Configuration Management Database (CMDB)
* Active Directory Domain Services (AD DS)
* Windows Server 2019
* Windows 11 Pro
* Oracle VirtualBox
* Role-Based Access Control (RBAC)
* Group Policy (GPO)
* DNS

---

## Lab Environment

| Component | Configuration |
|---|---|
| Organization | Northstar Medical Group |
| Active Directory Domain | NMG.com |
| Domain Controller | NMG-DC01 |
| Workstation | NMG-WS01 |
| Domain Controller IP | 192.168.50.10 |
| Virtualization Platform | Oracle VirtualBox |
| Internal Network | NMG-Lan |
| Ticketing Platform | ServiceNow |
| Assignment Group | NMG- IT Help Desk |
| Technician Role | ITIL |

ServiceNow and the Active Directory environment operate independently. Configuration items and employee records are manually maintained in ServiceNow to simulate an enterprise IT support environment.

---

# Phase 1 — ServiceNow Infrastructure Configuration

## 1. Company Record

Created Northstar Medical Group as the primary organizational record within ServiceNow.

This record provides a centralized company reference for organizational resources and configuration items.

![Company Record](Screenshots/Infrastructure/01_Company_Record.png)

---

## 2. Organizational Departments

Created four organizational departments to represent the existing Active Directory environment:

* Human Resources
* Finance
* Information Technology
* Operations

This structure supports employee organization and departmental identification during incident management.

![Organizational Departments](Screenshots/Infrastructure/02_Organizational_Departments.png)

---

## 3. Employee User Records

Created employee user records within ServiceNow to represent personnel across Northstar Medical Group.

These records allow employees to be identified as callers when incidents are submitted.

![Employee User Records](Screenshots/Infrastructure/03_Employee_User_Records.png)

---

## 4. Employee Department Assignment

Associated employee accounts with their respective organizational departments.

Department assignments provide additional organizational context when identifying affected users and assessing incidents.

![Employee Department Assignment](Screenshots/Infrastructure/04_Employee_Department_Assignment.png)

---

## 5. IT Help Desk Assignment Group

Created a dedicated assignment group named NMG- IT Help Desk.

The group is responsible for:

* Tier 1 technical support
* Incident management
* Windows workstation troubleshooting
* Account and access troubleshooting
* Network connectivity troubleshooting
* Incident escalation

![IT Help Desk Group](Screenshots/Infrastructure/05_IT_Help_Desk_Group.png)

---

## 6. ITIL Role Configuration

Assigned the ITIL role to the IT Help Desk group.

Rather than assigning permissions individually, group-based role assignment was used to support centralized access management and role-based access control.

![ITIL Group Role](Screenshots/Infrastructure/06_IT_Help_Desk_ITIL_Role.png)

---

## 7. IT Help Desk Technician Account

Created a dedicated technician account separate from the ServiceNow System Administrator account.

| Field | Configuration |
|---|---|
| User ID | amendoza |
| Job Title | IT Help Desk Technician |
| Department | NMG - IT |
| Account Status | Active |
| Primary Role | ITIL |

Separating administrative and technician accounts supports the principle of least privilege.

![Technician Account](Screenshots/Infrastructure/07_Technician_Account.png)

---

## 8. Help Desk Group Membership

Added the technician account to the NMG- IT Help Desk assignment group.

This allows the technician to inherit group-based permissions and receive incidents assigned to the Help Desk.

![Help Desk Group Membership](Screenshots/Infrastructure/08_Help_Desk_Group_Membership.png)

---

## 9. Inherited Role Verification

Verified that the technician account successfully inherited the ITIL role through group membership.

The role was confirmed as active with inheritance enabled.

This demonstrates successful implementation of group-based access control.

![Technician Inherited Roles](Screenshots/Infrastructure/09_Technician_Inherited_Roles.png)

---

## 9A. Service Operations Workspace

Accessed the Service Operations Workspace using the technician account.

The workspace provides a centralized interface for managing:

* Assigned incidents
* Team workloads
* Incident SLAs
* Requests
* Tasks
* Operational activities

![Technician Workspace](Screenshots/Infrastructure/09A_Technician_Workspace.png)

---

## 9B. Technician Incident Access Verification

Verified that the technician account could access the incident management interface.

This confirmed that the technician's inherited permissions provided access to incident records without requiring the System Administrator account.

![Technician Incident Access](Screenshots/Infrastructure/09B_Technician_Incident_Access.png)

---

# Phase 2 — Configuration Management Database (CMDB)

## 10. Domain Controller Configuration Item

Manually registered the existing Windows Server virtual machine as a configuration item (CI) within the ServiceNow CMDB.

### Server Specifications

| Component | Configuration |
|---|---|
| Hostname | NMG-DC01 |
| CI Class | Windows Server |
| Operating System | Windows Server 2019 (64-bit) |
| Domain | NMG.com |
| IP Address | 192.168.50.10 |
| RAM | 4096 MB |
| Virtual Processors | 2 |
| Virtual Disk | 40 GB |
| Network Adapter 1 | NAT |
| Network Adapter 2 | Internal Network (NMG-Lan) |

### Server Responsibilities

* Active Directory Domain Services
* Domain authentication
* DNS services
* Group Policy management
* Security group management
* Shared folder access management

![Domain Controller CI](Screenshots/Infrastructure/10_Domain_Controller_CI.png)

---

## 11. Workstation Configuration Item

Registered the domain-joined Windows 11 virtual machine as a computer configuration item within ServiceNow.

### Workstation Specifications

| Component | Configuration |
|---|---|
| Hostname | NMG-WS01 |
| CI Class | Computer |
| Operating System | Windows 11 Pro (64-bit) |
| Domain | NMG.com |
| RAM | 4096 MB |
| Virtual Processors | 2 |
| Virtual Disk | 64 GB |
| TPM | 2.0 |
| Secure Boot | Enabled |
| Network Adapter 1 | NAT |
| Network Adapter 2 | Internal Network (NMG-Lan) |

The workstation serves as the primary endpoint for simulated employee incidents and hands-on technical troubleshooting.

![Workstation CI](Screenshots/Infrastructure/11_Workstation_CI.png)

---

## 12. CMDB Inventory Verification

Verified that both infrastructure configuration items were successfully registered within ServiceNow.

The CMDB inventory contains:

* NMG-DC01 — Windows Server Domain Controller
* NMG-WS01 — Windows 11 Workstation

These configuration items can be referenced during incident management to identify affected infrastructure.

![CMDB Inventory](Screenshots/Infrastructure/12_CMDB_Inventory.png)

---

# Lab Architecture

```text
Northstar Medical Group
|
+-- ServiceNow PDI (Cloud)
|   |
|   +-- Company Record
|   +-- Organizational Departments
|   +-- Employee User Records
|   +-- IT Help Desk Assignment Group
|   |   |
|   |   +-- ITIL Role
|   |   +-- Help Desk Technician
|   |
|   +-- Service Operations Workspace
|   |
|   +-- CMDB
|       |
|       +-- NMG-DC01
|       +-- NMG-WS01
|
+-- Oracle VirtualBox
    |
    +-- NMG-Lan
        |
        +-- NMG-DC01
        |   Windows Server 2019
        |   192.168.50.10
        |   AD DS / DNS / GPO / SMB
        |
        +-- NMG-WS01
            Windows 11 Pro
            Domain: NMG.com
```

ServiceNow provides the ITSM and incident documentation environment, while VirtualBox provides the infrastructure used to perform technical troubleshooting.

No automated synchronization or discovery integration is currently configured between the two environments.

---

# Phase 3 — Incident Management & Troubleshooting

The next phase of this project focuses on simulated enterprise help desk incidents using ServiceNow and the existing Windows infrastructure.

## Planned Troubleshooting Scenarios

| Scenario | Technical Focus | Status |
|---|---|---|
| Account Lockout | Active Directory / Authentication | Planned |
| Password Reset | Active Directory / Identity Management | Planned |
| DNS Resolution Failure | DNS / Networking | Planned |
| Shared Drive Access Denied | NTFS / SMB / RBAC | Planned |
| Printer Not Responding | Print Spooler / Drivers | Planned |
| Group Policy Failure | GPO / Windows Administration | Planned |
| Network Connectivity Failure | TCP/IP / DHCP | Planned |
| Slow Workstation | Windows Performance | Planned |
| Application Failure | Windows Troubleshooting | Planned |

## Incident Management Workflow

1. Receive and document the reported issue.
2. Identify the affected employee and configuration item.
3. Categorize the incident.
4. Determine impact, urgency, and priority.
5. Assign the incident to the IT Help Desk.
6. Gather information and perform diagnostics.
7. Identify the root cause when possible.
8. Implement an appropriate resolution.
9. Verify functionality with the affected user.
10. Document work notes and resolution details.
11. Resolve the incident.

Each completed scenario will include technical documentation and supporting screenshots.

---

# Skills Demonstrated

* ServiceNow administration fundamentals
* IT Service Management (ITSM)
* Organizational structure configuration
* User account provisioning
* Role-Based Access Control (RBAC)
* Group-based permission inheritance
* Least privilege implementation
* Assignment group configuration
* Service Operations Workspace navigation
* Configuration Management Database (CMDB)
* Configuration item registration
* Infrastructure inventory management
* Technical documentation

---

# Related Projects

This project builds upon my previous Active Directory and Windows infrastructure labs, which cover:

* Employee onboarding
* Active Directory administration
* Organizational units and security groups
* Domain-joined workstation deployment
* Group Policy configuration
* NTFS and shared folder permissions
* Network drive mapping
* Windows and network troubleshooting

Additional projects are available on my [GitHub profile](https://github.com/amendoza454).

---

# Project Status

- [x] ServiceNow PDI deployment
- [x] Company configuration
- [x] Organizational department creation
- [x] Employee user provisioning
- [x] IT Help Desk assignment group
- [x] ITIL role configuration
- [x] Technician account creation
- [x] Group membership configuration
- [x] Inherited permission verification
- [x] Service Operations Workspace access
- [x] Technician incident access verification
- [x] Domain controller CI registration
- [x] Workstation CI registration
- [x] CMDB inventory verification
- [ ] Incident creation and assignment
- [ ] Impact, urgency, and priority management
- [ ] SLA monitoring
- [ ] Hands-on incident troubleshooting
- [ ] Incident resolution documentation
- [ ] Knowledge base article creation
- [ ] Video walkthrough

---

## Disclaimer

Northstar Medical Group is a fictional organization created for educational purposes. All employee records, infrastructure configurations, and incident scenarios are part of a simulated IT lab environment.

---

## Author

Adrian Mendoza

[GitHub Portfolio](https://github.com/amendoza454)
