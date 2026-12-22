# Project 03 – Enterprise Active Directory, Hybrid Identity, File Services & Azure Governance

**Platform:** Microsoft Azure
**Category:** Enterprise Windows Server Administration & Hybrid Identity
**Environment:** Azure-hosted Windows Server lab
**Created by:** Maawiya Qureshi

---

## 1. Project Overview

This project demonstrates the design, implementation, configuration, and validation of an enterprise-style Active Directory infrastructure integrated with Microsoft Azure and Microsoft Entra ID.

The project covers centralized identity management, Windows domain administration, Group Policy configuration, enterprise file services, SMB network sharing, NTFS permissions, hybrid identity synchronization, Azure RBAC, and governance.

The implementation follows a seven-phase approach, from initial infrastructure deployment to end-to-end functional testing.

## 2. Project Objectives

- Deploy and configure Active Directory Domain Services (AD DS).
- Configure DNS and Domain Controller infrastructure.
- Implement Windows domain joining and Group Policy.
- Deploy an enterprise Windows File Server.
- Configure SMB network shares and NTFS permissions.
- Implement AD Security Groups using the AGDLP model.
- Configure Microsoft Entra Connect Sync.
- Implement Azure Role-Based Access Control (RBAC).
- Configure Azure governance and security controls.
- Validate user authentication, authorization, and department-level file access.

## 3. Architecture & Technology Stack

### Infrastructure

- Microsoft Azure Virtual MachinesProject 03 – Enterprise Active Directory, Hybrid Identity, File Services & Azure Governance

  **Platform:** Microsoft Azure\
  **Category:** Enterprise Windows Server Administration & Hybrid Identity\
  **Environment:** Azure-hosted Windows Server lab\
  **Created by:** Maawiya Qureshi
  ---
  ## 1. Project Overview
  This project demonstrates the design, implementation, configuration, and validation of an enterprise-style Active Directory infrastructure integrated with Microsoft Azure and Microsoft Entra ID.

  The project covers centralized identity management, Windows domain administration, Group Policy configuration, enterprise file services, SMB network sharing, NTFS permissions, hybrid identity synchronization, Azure RBAC, and governance.

  The implementation follows a seven-phase approach, from initial infrastructure deployment to end-to-end functional testing.
  ## 2. Project Objectives
  - Deploy and configure Active Directory Domain Services (AD DS).
  - Configure DNS and Domain Controller infrastructure.
  - Implement Windows domain joining and Group Policy.
  - Deploy an enterprise Windows File Server.
  - Configure SMB network shares and NTFS permissions.
  - Implement AD Security Groups using the AGDLP model.
  - Configure Microsoft Entra Connect Sync.
  - Implement Azure Role-Based Access Control (RBAC).
  - Configure Azure governance and security controls.
  - Validate user authentication, authorization, and department-level file access.
  ## 3. Architecture & Technology Stack
  ### Infrastructure
  - Microsoft Azure Virtual Machines
  - Azure Virtual Network
  - Azure Subnets
  - Network Security Groups
  - Azure Bastion
  ### Identity & Administration
  - Windows Server
  - Active Directory Domain Services
  - DNS
  - Active Directory Users and Computers (ADUC)
  - Group Policy Management
  - Microsoft Entra ID
  - Microsoft Entra Connect Sync
  - Password Hash Synchronization (PHS)
  ### File Services & Security
  - Windows File Server
  - SMB Network Sharing
  - NTFS Permissions
  - Share Permissions
  - Access-Based Enumeration
  - AGDLP Security Model
  ### Azure Governance
  - Azure RBAC
  - Azure Policy
  - Resource Tags
  - Resource Locks
  - Activity Log
  ## 4. Implementation Phases
  ### Phase 1 – Azure Infrastructure & Domain Controller Setup
  - Created Azure Resource Group.
  - Configured Azure Virtual Network and subnets.
  - Configured network security.
  - Deployed Windows Server Domain Controller VM.
  - Installed Active Directory Domain Services.
  - Configured DNS.
  - Promoted the server to Domain Controller.
  ### Phase 2 – Domain Join & Group Policy
  - Connected member systems to the Active Directory domain.
  - Configured domain joining.
  - Created and managed Group Policy Objects.
  - Configured and linked GPOs.
  - Tested Group Policy application on domain-joined systems.
  ### Phase 3 – Enterprise File Server & SMB Sharing
  - Deployed Windows File Server VM.
  - Configured file server infrastructure.
  - Created department-based network shares.
  - Configured Active Directory security groups.
  - Implemented AGDLP access management.
  - Configured Share and NTFS permissions.
  - Enabled Access-Based Enumeration.
  - Tested authorized and unauthorized file access.
  ### Phase 4 – Hybrid Identity with Microsoft Entra Connect Sync
  - Prepared the hybrid identity environment.
  - Configured Microsoft Entra Connect Sync.
  - Implemented Password Hash Synchronization (PHS).
  - Configured synchronization scope.
  - Validated synchronized identities in Microsoft Entra ID.
  - Reviewed synchronization health and errors.
  ### Phase 5 – Azure Role-Based Access Control (RBAC)
  - Reviewed Azure built-in RBAC roles.
  - Configured role assignments.
  - Evaluated scope-based access control.
  - Implemented least-privilege access.
  - Configured and tested custom RBAC roles where applicable.
  - Verified access permissions.
  ### Phase 6 – Azure Governance
  - Configured Azure governance controls.
  - Implemented resource tagging.
  - Reviewed Azure Policy configuration.
  - Configured resource locks.
  - Reviewed governance and compliance settings.
  - Validated administrative access and resource protection.
  ### Phase 7 – Final Testing & Documentation
  - Validated Active Directory functionality.
  - Tested domain authentication.
  - Verified Group Policy application.
  - Tested SMB network share connectivity.
  - Validated NTFS and Share permissions.
  - Tested department-level access restrictions.
  - Verified hybrid identity synchronization.
  - Validated Azure RBAC assignments.
  - Reviewed governance configurations.
  - Documented the complete implementation and test results.
  ## 5. Enterprise Access Management – AGDLP Model
  The project implements the AGDLP security model:

  **A → G → DL → P**
  - A – Accounts
  - G – Global Groups
  - DL – Domain Local Groups
  - P – Permissions

  Example: Sales Department Access
  1. Create a Sales user in Active Directory.
  2. Add the user to the Sales Global Security Group.
  3. Add the Sales Global Group to the Sales Domain Local Group.
  4. Assign the required NTFS and Share permissions to the Sales Domain Local Group.
  5. Authenticate using the Sales user account.
  6. Access the authorized Sales network folder.

  This provides centralized, group-based access management.
  ## 6. End-to-End Functional Testing
  ### Scenario: Sales User to Sales Folder Access
  **Objective:** Validate department-level access using Active Directory security groups and Windows File Server permissions.

  Testing sequence:
  1. Create a Sales user in Active Directory.
  2. Add the user to the Sales Global Group.
  3. Add the Global Group to the Sales Domain Local Group.
  4. Configure the required Share and NTFS permissions.
  5. Access the SMB network share using the Sales user credentials.
  6. Verify that the Sales user can access the authorized Sales folder.
  7. Test unauthorized department folder access.

  **Expected Result:**
  - Authorized Sales folder access should work.
  - Access to restricted folders should be denied.
  - Permissions should be controlled through AD Security Groups.
  ## 7. Security & Governance Considerations
  - Centralized identity administration.
  - Group-based access management.
  - Least-privilege access.
  - Controlled administrative connectivity.
  - Network security through NSGs and Windows Firewall.
  - Resource protection using Azure Locks.
  - Governance through Azure Policy and resource tagging.
  - Synchronization monitoring and identity validation.
  ## 8. Project Outcome
  Successfully implemented and documented an enterprise-style Windows Server and Azure hybrid infrastructure covering:
  - Active Directory Domain Services.
  - Domain Join and Group Policy.
  - Enterprise File Server and SMB Sharing.
  - AGDLP-based permissions management.
  - Microsoft Entra Connect Sync.
  - Azure RBAC.
  - Azure Governance.
  - End-to-end functional testing.

  The project demonstrates practical skills in Windows Server Administration, Active Directory, Hybrid Identity, Enterprise File Services, Azure Administration, Security, and Governance.
  ---
  **Project 03 – Enterprise Active Directory, Hybrid Identity, File Services & Azure Governance**

  **Created and Documented by: Maawiya Qureshi**
- Azure Virtual Network
- Azure Subnets
- Network Security Groups
- Azure Bastion

### Identity & Administration

- Windows Server
- Active Directory Domain Services
- DNS
- Active Directory Users and Computers (ADUC)
- Group Policy Management
- Microsoft Entra ID
- Microsoft Entra Connect Sync
- Password Hash Synchronization (PHS)

### File Services & Security

- Windows File Server
- SMB Network Sharing
- NTFS Permissions
- Share Permissions
- Access-Based Enumeration
- AGDLP Security Model

### Azure Governance

- Azure RBAC
- Azure Policy
- Resource Tags
- Resource Locks
- Activity Log

## 4. Implementation Phases

### Phase 1 – Azure Infrastructure & Domain Controller Setup

- Created Azure Resource Group.
- Configured Azure Virtual Network and subnets.
- Configured network security.
- Deployed Windows Server Domain Controller VM.
- Installed Active Directory Domain Services.
- Configured DNS.
- Promoted the server to Domain Controller.

### Phase 2 – Domain Join & Group Policy

- Connected member systems to the Active Directory domain.
- Configured domain joining.
- Created and managed Group Policy Objects.
- Configured and linked GPOs.
- Tested Group Policy application on domain-joined systems.

### Phase 3 – Enterprise File Server & SMB Sharing

- Deployed Windows File Server VM.
- Configured file server infrastructure.
- Created department-based network shares.
- Configured Active Directory security groups.
- Implemented AGDLP access management.
- Configured Share and NTFS permissions.
- Enabled Access-Based Enumeration.
- Tested authorized and unauthorized file access.

### Phase 4 – Hybrid Identity with Microsoft Entra Connect Sync

- Prepared the hybrid identity environment.
- Configured Microsoft Entra Connect Sync.
- Implemented Password Hash Synchronization (PHS).
- Configured synchronization scope.
- Validated synchronized identities in Microsoft Entra ID.
- Reviewed synchronization health and errors.

### Phase 5 – Azure Role-Based Access Control (RBAC)

- Reviewed Azure built-in RBAC roles.
- Configured role assignments.
- Evaluated scope-based access control.
- Implemented least-privilege access.
- Configured and tested custom RBAC roles where applicable.
- Verified access permissions.

### Phase 6 – Azure Governance

- Configured Azure governance controls.
- Implemented resource tagging.
- Reviewed Azure Policy configuration.
- Configured resource locks.
- Reviewed governance and compliance settings.
- Validated administrative access and resource protection.

### Phase 7 – Final Testing & Documentation

- Validated Active Directory functionality.
- Tested domain authentication.
- Verified Group Policy application.
- Tested SMB network share connectivity.
- Validated NTFS and Share permissions.
- Tested department-level access restrictions.
- Verified hybrid identity synchronization.
- Validated Azure RBAC assignments.
- Reviewed governance configurations.
- Documented the complete implementation and test results.

## 5. Enterprise Access Management – AGDLP Model

The project implements the AGDLP security model:

**A → G → DL → P**

- A – Accounts
- G – Global Groups
- DL – Domain Local Groups
- P – Permissions

Example: Sales Department Access

1. Create a Sales user in Active Directory.
2. Add the user to the Sales Global Security Group.
3. Add the Sales Global Group to the Sales Domain Local Group.
4. Assign the required NTFS and Share permissions to the Sales Domain Local Group.
5. Authenticate using the Sales user account.
6. Access the authorized Sales network folder.

This provides centralized, group-based access management.

## 6. End-to-End Functional Testing

### Scenario: Sales User to Sales Folder Access

**Objective:** Validate department-level access using Active Directory security groups and Windows File Server permissions.

Testing sequence:

1. Create a Sales user in Active Directory.
2. Add the user to the Sales Global Group.
3. Add the Global Group to the Sales Domain Local Group.
4. Configure the required Share and NTFS permissions.
5. Access the SMB network share using the Sales user credentials.
6. Verify that the Sales user can access the authorized Sales folder.
7. Test unauthorized department folder access.

**Expected Result:**

- Authorized Sales folder access should work.
- Access to restricted folders should be denied.
- Permissions should be controlled through AD Security Groups.

## 7. Security & Governance Considerations

- Centralized identity administration.
- Group-based access management.
- Least-privilege access.
- Controlled administrative connectivity.
- Network security through NSGs and Windows Firewall.
- Resource protection using Azure Locks.
- Governance through Azure Policy and resource tagging.
- Synchronization monitoring and identity validation.

## 8. Project Outcome

Successfully implemented and documented an enterprise-style Windows Server and Azure hybrid infrastructure covering:

- Active Directory Domain Services.
- Domain Join and Group Policy.
- Enterprise File Server and SMB Sharing.
- AGDLP-based permissions management.
- Microsoft Entra Connect Sync.
- Azure RBAC.
- Azure Governance.
- End-to-end functional testing.

The project demonstrates practical skills in Windows Server Administration, Active Directory, Hybrid Identity, Enterprise File Services, Azure Administration, Security, and Governance.

---

**Project 03 – Enterprise Active Directory, Hybrid Identity, File Services & Azure Governance**

**Created and Documented by: Maawiya Qureshi**
