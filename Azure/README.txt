
 Azure
------
 - Certification 
   AZ-900 Azure Fundamentals
   AZ-104 Azure Administrator -> we are going to cover these topics 
   AZ-400 Azure DevOps

   ROADMAP :

   Azure cloud + Azure DevOps + Generic DevOps
   
------------------------------------------------------------------------------

Day 1
*****
Azure Global Infrastructure 
 • Region (az1, az2, az3)

Resource Hierarchy 
-------------------

Tenant (Microsoft Entra ID)
  │
  └── Management Group (1..n)
        │
        └── Subscription (1..n)
              │
              └── Resource Group (1..n)
                    │
                    ├── Virtual Machine
                    ├── Virtual Network
                    ├── Storage Account
                    ├── SQL Database
                    └── Kubernetes Service (AKS)



Microsoft Entra ID (Tenant)
│
└── Root Management Group
    │
    ├── Management Group (Production)
    │   │
    │   ├── Subscription (Production-01)
    │   │   │
    │   │   ├── Resource Group (Application)
    │   │   │   ├── Virtual Machine
    │   │   │   ├── Virtual Network
    │   │   │   ├── Load Balancer
    │   │   │   └── Network Security Group
    │   │   │
    │   │   └── Resource Group (Database)
    │   │       ├── Azure SQL Database
    │   │       ├── Storage Account
    │   │       └── Key Vault
    │   │
    │   └── Subscription (Production-02)
    │       └── Resource Group
    │           └── Resources
    │
    └── Management Group (Non-Production)
        │
        ├── Subscription (Development)
        │   └── Resource Group
        │       ├── Virtual Machine
        │       └── Storage Account
        │
        └── Subscription (Staging)
            └── Resource Group
                ├── Virtual Machine
                └── Azure Kubernetes Service
                    
--------------------------------------------------------------
