
PROJECT 03
Enterprise Active Directory, Hybrid Identity,
File Services & Azure Governance

1. Azure Infrastructure
   Resource Group → VNet → Subnets → NSG
                         ↓
2. Active Directory
   Domain Controller VM → AD DS → DNS
                         ↓
3. Domain Management
   AD Users → Organizational Units → Security Groups
                         ↓
4. Domain Join & Group Policy
   Client/Member VM → Domain Join → GPO
                         ↓
5. File Services
   File Server VM → SMB Share → NTFS Permissions
                         ↓
6. Access Management
   AGDLP Model → Sales User → Sales Security Group
                         ↓
7. Hybrid Identity
   Microsoft Entra Connect Sync → Entra ID
                         ↓
8. Azure RBAC
   Role Assignment → Scope → Access Verification
                         ↓
9. Azure Governance
   Governance Configuration → Policy/Controls
                         ↓
10. Final Testing
    Authentication → Authorization → File Access
    → Hybrid Sync → Governance Verification


