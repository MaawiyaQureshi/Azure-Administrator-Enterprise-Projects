# Project 02 – Enterprise Network Connectivity & Multi-Region Traffic Management

## Project Overview

This project demonstrates the design of an enterprise Azure network infrastructure connecting multiple Azure regions and a simulated office network using Virtual Network Peering, Site-to-Site VPN and Point-to-Site VPN.

The infrastructure follows a Hub-and-Spoke networking approach, enabling secure communication between the primary Azure region, disaster recovery region, office network and remote employees.

## Architecture Overview

**Primary Region:** Central India  
**Disaster Recovery Region:** South India  
**Simulated Office Network:** Central India

### Network Architecture

| Network | Address Space | Purpose |
|---|---|---|
| Hub VNet | 10.20.0.0/16 | Primary Azure network |
| DR VNet | 10.30.0.0/16 | Disaster Recovery network |
| Office VNet | 10.40.0.0/16 | Simulated corporate office network |
| P2S Client Pool | 172.16.100.0/24 | Remote employee VPN clients |

## 1. Azure Hub Network Infrastructure

- Resource Group: `rg-network-enterprise-02`
- VNet: `vnet-enterprise-hub-01`
- Region: Central India
- Address Space: `10.20.0.0/16`

### Subnets

- `snet-shared-01` – 10.20.1.0/24
- `snet-workload-01` – 10.20.2.0/24
- `snet-management-01` – 10.20.3.0/24
- `AzureBastionSubnet` – 10.20.4.0/26
- `GatewaySubnet` – 10.20.5.0/27

## 2. Disaster Recovery Network

- VNet: `vnet-enterprise-dr-01`
- Region: South India
- Address Space: `10.30.0.0/16`

### Subnets

- `snet-shared-dr-01` – 10.30.1.0/24
- `snet-workload-dr-01` – 10.30.2.0/24
- `snet-management-dr-01` – 10.30.3.0/24

### Network Peering

- `peer-hub-to-dr`
- `peer-dr-to-hub`

Global VNet Peering provides private connectivity between the Central India Hub VNet and South India DR VNet.

## 3. Windows Server Infrastructure

Windows Server 2022 Datacenter Azure Edition virtual machines are deployed in both regions.

| Virtual Machine | Region | Purpose |
|---|---|---|
| `vm-hub-web-01` | Central India | Primary Web Server |
| `vm-dr-web-01` | South India | DR Web Server |

### Configuration

- Private IP connectivity
- No direct Public IP exposure on workload VMs
- Azure Bastion for remote administration
- IIS Web Server installation
- Primary and DR web application hosting

### Application Testing

Primary Web Server:
- Enterprise Application
- Hosted in Central India

DR Web Server:
- Enterprise Application
- Hosted in South India

## 4. Network Security Configuration

Network Security Groups are configured to control communication between workloads.

### NSGs

- `nsg-hub-workload-01`
- `nsg-dr-workload-01`

### Security Configuration

- HTTP TCP/80 communication between approved network ranges
- ICMP traffic for connectivity testing
- RDP administration through Azure Bastion
- Windows Defender Firewall inbound rules
- Restricted direct public access to workload VMs

## 5. Office Network Simulation

A separate Azure VNet represents a corporate office network.

### Office Network

- VNet: `vnet-office-sim-01`
- Address Space: `10.40.0.0/16`
- Subnet: `snet-office-server-01`
- Subnet Range: `10.40.1.0/24`

### Office VPN Server

- VM: `vm-office-rras-01`
- Operating System: Windows Server 2022
- Public IP: `pip-office-rras-01`
- NIC IP Forwarding: Enabled

Windows Server RRAS provides the simulated office-side VPN endpoint for the Site-to-Site connectivity architecture.

## 6. Site-to-Site VPN (S2S)

Site-to-Site VPN provides network-to-network connectivity between the simulated office environment and Azure Hub VNet.

### Planned/Configured Components

- Azure Virtual Network Gateway
- GatewaySubnet
- VPN Gateway Public IP
- Local Network Gateway
- S2S VPN Connection
- IPsec/IKE configuration
- Shared Key authentication

### Network Flow

Office Network → RRAS Server → IPsec VPN Tunnel → Azure VPN Gateway → Hub VNet

## 7. Point-to-Site VPN (P2S)

Point-to-Site VPN enables individual remote employees to connect securely to the Azure environment.

### Configuration Components

- Azure VPN Gateway
- Azure VPN Client
- OpenVPN (SSL)
- Microsoft Entra ID Authentication
- P2S Address Pool: `172.16.100.0/24`

### Network Flow

Employee Laptop → Azure VPN Client → Microsoft Entra ID Authentication → OpenVPN Tunnel → Azure VPN Gateway → Hub VNet

## 8. Hub-to-DR Gateway Transit

Hub VNet acts as the central networking hub, allowing the DR VNet to use the Hub VPN Gateway for remote network connectivity.

### Peering Configuration

**Hub to DR:**
- Allow Virtual Network Access
- Allow Forwarded Traffic
- Allow Gateway Transit

**DR to Hub:**
- Allow Virtual Network Access
- Allow Forwarded Traffic
- Use Remote Gateways

Routing, NSG and Windows Firewall configurations control the permitted traffic between networks.

## 9. Connectivity & Validation

The network architecture includes the following validation scenarios:

- Cross-region private IP connectivity
- Hub-to-DR ICMP testing
- Cross-region IIS HTTP connectivity
- Office-to-Hub connectivity through S2S VPN
- Remote employee connectivity through P2S VPN
- Hub-to-DR connectivity through Gateway Transit
- Network security and firewall rule validation

### PowerShell Testing Commands

Check HTTP connectivity:

```powershell
Test-NetConnection <PRIVATE-IP> -Port 80
```

Check ICMP connectivity:

```powershell
ping <PRIVATE-IP>
```

Check network configuration:

```powershell
ipconfig /all
```

## 10. Technologies Used

- Microsoft Azure
- Azure Virtual Networks
- Azure Global VNet Peering
- Azure Virtual Machines
- Windows Server 2022
- Azure Bastion
- Network Security Groups
- Windows Defender Firewall
- Internet Information Services (IIS)
- Azure VPN Gateway
- Site-to-Site VPN
- Point-to-Site VPN
- Windows Server RRAS
- Microsoft Entra ID
- OpenVPN
- IPsec/IKE

## 11. Enterprise Use Case

This architecture represents an organization operating its primary application infrastructure in Central India, maintaining a disaster recovery environment in South India, connecting its corporate office through Site-to-Site VPN and providing secure remote access to employees through Point-to-Site VPN.

The Hub-and-Spoke networking model centralizes VPN connectivity and provides controlled communication between Azure regions and remote networks.

## 12. Cost Optimization

- Use VM Stop (Deallocate) when workloads are not required.
- Monitor hourly charges for Azure VPN Gateway and Azure Bastion.
- Avoid unnecessary Public IP resources.
- Use appropriate VM sizes for lab workloads.
- Review Azure Cost Management regularly.

## Project Outcome

An enterprise-style Azure multi-region network architecture demonstrating private network connectivity, centralized VPN access, Windows Server workload hosting, network security and Hub-and-Spoke connectivity.

---

**Repository:** Azure Administrator – Enterprise Projects  
**Project:** 02 – Network Connectivity & Multi-Region Traffic Management  
**Author:** Maawiya Qureshi
