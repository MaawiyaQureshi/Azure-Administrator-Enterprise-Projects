# Project 01 – Enterprise Web Application Infrastructure on Microsoft Azure

## Project Overview

Designed and implemented an enterprise-style Employee Management Portal infrastructure using Microsoft Azure.

The project demonstrates secure application hosting, network segmentation, traffic management, private storage connectivity, identity-based authentication, and centralized monitoring.

## Business Scenario

An organization requires a secure Employee Management Portal hosted on Azure. Employees should access the application through a centralized application entry point, while administrators require secure VM access and the application servers need private access to document storage.

## Azure Services Used

- Azure Virtual Network (VNet)
- Subnets and Network Security Groups (NSG)
- Azure Virtual Machines
- Internet Information Services (IIS)
- Azure Application Gateway (Standard_v2)
- Azure Bastion
- Azure NAT Gateway
- Azure Storage Account
- Azure Blob Storage
- Azure Private Endpoint
- Azure Private DNS Zone
- Microsoft Entra Managed Identity
- Azure RBAC
- Azure Monitor
- Log Analytics Workspace
- Azure Monitor Agent
- Data Collection Rules
- Azure Monitor Alerts

## Resource Configuration

**Subscription:** Maawiya-Cloud  
**Resource Group:** rg-emp-prod-01  
**Region:** Central India

### Network Architecture

Virtual Network: `vnet-emp-prod-01`  
Address Space: `10.10.0.0/16`

| Subnet | Address Range |
|---|---|
| snet-appgw-01 | 10.10.1.0/24 |
| snet-web-01 | 10.10.2.0/24 |
| AzureBastionSubnet | 10.10.3.0/26 |
| snet-privateendpoint-01 | 10.10.4.0/24 |

### Virtual Machines

**VM-01:** vm-emp-web-01  
Private IP: 10.10.2.4  
Operating System: Windows Server 2025  
Web Server: IIS

**VM-02:** vm-emp-web-02  
Private IP: 10.10.2.5  
Web Server: IIS

Both virtual machines host the Employee Management Portal application.

### Application Gateway

Resource: `agw-emp-prod-01`  
SKU: Standard_v2

Configured components:
- Frontend Public IP
- Backend Pool: pool-emp-web-01
- HTTP Listener: listener-emp-http-01
- HTTPS Listener: listener-emp-https-01
- Backend Settings: setting-emp-http-01
- Routing Rules: rule-emp-web-01 and rule-emp-https-01
- Self-signed HTTPS certificate

HTTPS traffic is terminated at the Application Gateway and forwarded to backend IIS servers using HTTP.

### Network Security

Network Security Group: `nsg-web-01`

Configured inbound rules:
- Allow HTTP traffic from Application Gateway subnet.
- Allow RDP traffic from the designated Bastion subnet.

Azure Bastion is used for administrative VM access without requiring direct public IP addresses on the application VMs.

### NAT Gateway

Resource: `nat-emp-prod-01`

Associated with: `snet-web-01`

Purpose:
Provides controlled outbound internet connectivity for resources in the associated subnet.

### Storage and Private Connectivity

Storage Account: `stempportal01`  
Container: `employee-documents`  
Performance: Standard  
Redundancy: LRS  
Access Tier: Hot

Private Endpoint: `pe-emp-storage-01`  
Private IP: `10.10.4.4`

Private DNS Zone:
`privatelink.blob.core.windows.net`

DNS A Record:
`stempportal01` → `10.10.4.4`

Public Network Access was disabled after private connectivity was configured and tested.

### Identity and Access Management

System-assigned Managed Identity was enabled on `vm-emp-web-01`.

RBAC Role:
`Storage Blob Data Contributor`

The VM uses its Managed Identity to authenticate to Azure Storage without requiring personal account credentials.

### Azure Monitor Configuration

Log Analytics Workspace:
`law-emp-prod-01`

Data Collection Rule:
`dcr-emp-vm-01`

Azure Monitor Agent:
`AzureMonitorWindowsAgent`

Windows Event Logs were configured for Application and System Error and Warning events.

Heartbeat records from VM-01 were successfully observed in Log Analytics.

Windows Event ingestion was not conclusively verified during the lab and remains a validation item.

### Azure Monitor Alerts

The following alert rules were created:

1. `alert-emp-vm-down-01`
2. `alert-emp-storage-transactions-01`

These provide monitoring coverage for VM availability and Storage Account transaction metrics.

## Validation Performed

| Test | Result |
|---|---|
| IIS web application deployment | Successful |
| Application Gateway backend health | Verified healthy during testing |
| HTTP/HTTPS application access | Successful |
| Azure Bastion VM access | Successful |
| Blob container upload | Successful |
| Managed Identity authentication | Successful |
| Blob access using Managed Identity | Successful |
| Private DNS resolution | Successful |
| Private IP resolution | 10.10.4.4 |
| TCP connectivity on port 443 | Successful |
| Blob access after disabling public network access | Successful |
| Azure Monitor Agent deployment | Successful |
| Log Analytics Heartbeat | Successful |
| Windows Event Log ingestion | Pending final verification |

## Key Learning Outcomes

- Designed subnet-based Azure network architecture.
- Implemented Layer 7 traffic routing using Application Gateway.
- Configured secure administrative access using Azure Bastion.
- Implemented outbound connectivity through NAT Gateway.
- Hosted an IIS-based web application on Azure VMs.
- Configured private Blob Storage connectivity using Private Endpoint and Private DNS.
- Implemented passwordless VM authentication using Managed Identity.
- Applied least-privilege access concepts using Azure RBAC.
- Configured Azure Monitor Agent and Data Collection Rules.
- Created Azure Monitor alert rules.

## Cost Optimization

- Deallocate virtual machines when not required.
- Stop or remove paid resources when the lab is not in use.
- Review Application Gateway and NAT Gateway running costs.
- Review Log Analytics ingestion and retention costs.
- Remove temporary resources after testing where appropriate.

## Project Status

Core infrastructure implementation and private storage connectivity tests completed.

Monitoring configuration implemented. Final Windows Event ingestion verification and post-deployment cost review remain validation items.

**Project Type:** Hands-on Azure Administrator Enterprise Lab  
**Cloud Platform:** Microsoft Azure  
**Region:** Central India
