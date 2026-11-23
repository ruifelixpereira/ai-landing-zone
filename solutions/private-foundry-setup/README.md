---
description: This set of templates demonstrates how to set up Azure AI Agent Service with virtual network isolation, private network links, and private Azure API Management (APIM) integration to connect the agent to your secure data.
page_type: sample
products:
- azure
- azure-resource-manager
urlFragment: network-secured-agent
languages:
- bicep
- json
---

# Microsoft Foundry: Network-Secured Standard Agent Setup

Deploy a Foundry account and project with customer-managed agent data stores, private endpoints, optional integration with an existing Azure API Management (APIM) service, Application Insights tracing, and an optional private Windows jumpbox.

---
## Overview
This infrastructure-as-code (IaC) solution deploys a network-secured Azure AI agent environment with private networking and role-based access control (RBAC). Use [main.bicep](./main.bicep) with [main.bicepparam.template](./main.bicepparam.template) to create a new virtual network or deploy into an existing one.

The standard setup uses **custom VNet support with subnet delegation** and system-assigned managed identities. Storage, Cosmos DB, and AI Search can be created by the template or supplied as existing resources. APIM is optional and must already exist.

> **Scope:** Private endpoints do not by themselves enforce outbound filtering. This template does not deploy an Azure Firewall, custom outbound routes, or Azure Monitor Private Link Scope (AMPLS). Newly created Application Insights resources have public ingestion and query enabled. Adding an APIM private endpoint does not disable public access on the existing APIM service or configure agent tools.

> **Model deployment:** The model deployment resource in [ai-account-identity.bicep](./modules-network-secured/ai-account-identity.bicep) is currently commented out. The model parameters are accepted but do not deploy a model. Deploy a supported model separately before using agents.

---

## When to Use This Template

Use this template when you need:
- **Private access to agent data services** — Foundry and newly created Storage, Cosmos DB, and AI Search resources have public network access disabled
- **BYO VNet control** — You manage your own virtual network, subnets, and network security groups
- **Standard agent setup with BYO resources** — Customer-managed Storage, Cosmos DB, and AI Search for data residency and compliance
- **Private APIM integration** — Connect your existing Azure API Management service to the agent environment
- **System Assigned Managed Identity** — Simplified identity management with platform-managed credentials

## Prerequisites

1. **Active Azure subscription with appropriate permissions**
   - Resource deployment permissions, such as **Contributor**, at every resource group targeted by the deployment.
   - **Owner** or **Role Based Access Control Administrator**, alongside deployment permissions, to create role assignments on the dependent resources.
   - Appropriate Foundry data-plane roles for users who will create and use agents after deployment.

1. **Register Resource Providers**

   Make sure you have an active Azure subscription that allows registering resource providers. For example, subnet delegation requires the Microsoft.App provider to be registered in your subscription. If it's not already registered, run the commands below:

   ```bash
   az provider register --namespace 'Microsoft.KeyVault'
   az provider register --namespace 'Microsoft.CognitiveServices'
   az provider register --namespace 'Microsoft.DocumentDB'
   az provider register --namespace 'Microsoft.Storage'
   az provider register --namespace 'Microsoft.Search'
   az provider register --namespace 'Microsoft.Network'
   az provider register --namespace 'Microsoft.App'
   az provider register --namespace 'Microsoft.ContainerService'
   az provider register --namespace 'Microsoft.ApiManagement'
   az provider register --namespace 'Microsoft.Insights'
   az provider register --namespace 'Microsoft.OperationalInsights'
   az provider register --namespace 'Microsoft.Compute'
   ```

1. Network administrator permissions (if operating in a restricted or enterprise environment)

1. Sufficient quota and service availability in the target Azure region. Model quota is needed for the separate model deployment; VM quota is needed if the jumpbox is enabled.
1. Azure CLI with Bicep support, installed and signed in on your local workstation or deployment pipeline server.
1. A private access path and DNS resolution for using the deployed Foundry project, such as a jumpbox, VPN, or ExpressRoute.

---

## Pre-Deployment Steps

### Networking Requirements
1. Review network requirements and plan Virtual Network address space (e.g., 192.168.0.0/16 or an alternative non-overlapping address space)

2. Two subnets are needed as well:  
    - **Agent Subnet** (e.g., 192.168.0.0/24): Hosts Agent client for Agent workloads, delegated to Microsoft.App/environments. The recommended size should be /24 for this delegated subnet. 
    - **Private endpoint Subnet** (e.g. 192.168.1.0/24): Hosts private endpoints 
    - Use non-overlapping private address ranges that meet the [Foundry networking requirements](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/configure-private-link?tabs=azure-portal&pivots=fdp-project). Check regional support before choosing a 10.x.x.x address range.
  
  > **Notes:** 
  - If you do not provide an existing virtual network, the template creates a new VNet and the required subnets. For an existing VNet, the template creates or updates the named subnets; it does not merely reference them.
  - The main deployment creates the project capability host after its service connections, private endpoints, and prerequisite role assignments. A separate project capability host deployment is not required.
  - You must ensure the subnet is exclusively delegated to __Microsoft.App/environments__ and cannot be used by any other Azure resources.
  

### Limitations / Known Issues

1. The delegated agent subnet must be exclusively used by a single Foundry account. It cannot be shared across accounts.
2. The Foundry resource and the virtual network must be in the same Azure region. BYO resources (Storage, Cosmos DB, AI Search) may be in different regions.
3. For the virtual network IP range, you may use any Private Class A, B or C IP range. Private Class A IP address ranges (10.x.x.x) are only supported in the following regions: **Australia East, Brazil South, Canada East, East US, East US 2, France Central, Germany West Central, Italy North, Japan East, South Africa North, South Central US, South India, Spain Central, Sweden Central, UAE North, UK South, West US, West US 3.** Use Class B (172.16.x.x) or C (192.168.x.x) ranges for other regions. You may not use any other IP range that overlaps to the list above or uses public IP ranges. 
4. This template does **not** configure tools (MCP servers, OpenAPI tools, Azure Functions, A2A) behind the VNet.
5. Managed virtual networking and user-assigned managed identities are not configurable through this template.
6. All projects within the same Foundry account share model deployments. Per-project model isolation is not supported.
7. Cosmos DB is deployed as single-region. Multi-region replication must be configured manually post-deployment.

### Account Deletion Prerequisites and Cleanup Guidance

Before deleting an **Account** resource, it is essential to first delete the associated **Account Capability Host**. Failure to do so may result in residual dependencies—such as subnets and other provisioned resources (e.g., ACA applications)—remaining linked to the capability host. This can lead to errors such as **"Subnet already in use"** when attempting to reuse the same subnet in a different account deployment.

**Cleanup Options**

**1. Full Account Removal**: To completely remove an account, you must delete and purge the account. Simply deleting the account is not sufficient, you must purge so that deletion of the associated capability host is triggered. The service will automatically handle the removal of the capability host and any linked resources in the background. To purge the account, use the following [link](https://learn.microsoft.com/en-us/azure/ai-services/recover-purge-resources?tabs=azure-portal#purge-a-deleted-resource). Please allow approximately max of 20 minutes for all resources to be fully unlinked from the account.
 
**2. Retain Account, Remove Capability Host**: After deleting the project capability host, use [deleteCapHost.sh](./deleteCapHost.sh) to request deletion of the account capability host. The script requires Azure CLI authentication, `curl`, and `jq`; it prompts for subscription, resource group, account, and capability host names. It targets the account capability host endpoint, not the project endpoint. Allow time for linked resources to be released and verify completion in Azure. This folder does not include an account capability host recreation script.


> **Important**: Before deleting the account capability host, ensure that the **project capability host** is deleted.



### Template Customization

Note: If not provided, the following resources will be created automatically for you:
- VNet and two subnets
- Azure Cosmos DB for NoSQL  
- Azure AI Search
- Azure Storage
- Workspace-based Application Insights and a Log Analytics workspace

**Private APIM Integration (Optional):** This template supports connecting an **existing Azure API Management service** behind a private endpoint. APIM is not created by this template — you must provide the ARM Resource ID of an existing APIM instance via the `apiManagementResourceId` parameter. When provided, a private endpoint and DNS zone for APIM (`privatelink.azure-api.net`) are created within your VNet.

#### Parameters

| Parameter | Description | Default | Required |
|-----------|-------------|---------|----------|
| `location` | Azure region for deployment; the parameter template selects `swedencentral` | `eastus` | No |
| `aiServices` | Base name for the AI Services resource | `aiservices` | No |
| `uniqueSuffix` | Four-character suffix used in resource names. Defaults to a stable value based on the resource group; set explicitly to reuse an existing deployment suffix. | Stable resource group hash | No |
| `firstProjectName` | Name for the Foundry project | `project` | No |
| `projectDescription` | Description of the Foundry project | `A project for the AI Foundry account with network secured deployed Agent` | No |
| `displayName` | Project display name | `network secured agent project` | No |
| `projectCapHost` | Project capability host name | `caphostproj` | No |
| `modelName` | Model name; currently unused because model deployment is disabled | `gpt-4.1` | No |
| `modelFormat` | Model provider; currently unused | `OpenAI` | No |
| `modelVersion` | Model version; currently unused | `2025-04-14` | No |
| `modelSkuName` | Model deployment SKU; currently unused | `GlobalStandard` | No |
| `modelCapacity` | Model deployment capacity; currently unused | `30` | No |
| `vnetName` | Virtual Network name | `agent-vnet-test` | No |
| `agentSubnetName` | Subnet name for agent workloads | `agent-subnet` | No |
| `agentSubnetPrefix` | Address prefix for agent subnet | `''` (derived from VNet; `192.168.0.0/24` for default new VNet) | No |
| `peSubnetName` | Subnet name for private endpoints | `pe-subnet` | No |
| `peSubnetPrefix` | Address prefix for PE subnet | `''` (derived from VNet; `192.168.1.0/24` for default new VNet) | No |
| `existingVnetResourceId` | Full ARM Resource ID of an existing VNet | `''` (creates new) | No |
| `vnetAddressPrefix` | Address space for new VNet | `''` (resolves to `192.168.0.0/16`) | No |
| `enableJumpbox` | Create a private Windows jumpbox VM without a public IP. | `false` | No |
| `enableBastion` | Create Azure Bastion and `AzureBastionSubnet` only when `enableJumpbox=true`. | `true` | No |
| `bastionSubnetPrefix` | Address prefix for `AzureBastionSubnet`; must be /26 or larger. | `''` (derived from VNet) | No; set explicitly to avoid overlap |
| `jumpboxSubnetName` | Subnet name for the Windows jumpbox VM. | `jumpbox-subnet` | No |
| `jumpboxSubnetPrefix` | Address prefix for the Windows jumpbox subnet. | `''` (derived from VNet) | No; set explicitly to avoid overlap |
| `jumpboxVmName` | Optional Windows jumpbox VM name. | Generated from account name | No |
| `jumpboxVmSize` | Windows jumpbox VM size. | `Standard_B2s` | No |
| `jumpboxAdminUsername` | Admin username for the Windows jumpbox VM. | `azureuser` | No |
| `jumpboxAdminPassword` | Secure admin password for the Windows jumpbox VM. Supply at deployment time; do not commit it. | `''` | Required when `enableJumpbox=true` |
| `jumpboxRdpSourceAddressPrefix` | Source address prefix allowed to RDP to the jumpbox when Bastion is disabled. | `VirtualNetwork` | No |
| `bastionName` | Optional Azure Bastion host name. | Generated from account name | No |
| `bastionSku` | Azure Bastion SKU. | `Basic` | No |
| `bastionPublicIpName` | Optional Standard public IP name for Azure Bastion. | Generated from account name | No |
| `jumpboxNsgName` | Optional jumpbox network security group name. | Generated from account name | No |
| `jumpboxNicName` | Optional jumpbox network interface name. | Generated from account name | No |
| `jumpboxWindowsImageSku` | Windows Server image SKU for the jumpbox. | `2022-datacenter-azure-edition` | No |
| `jumpboxOsDiskSku` | OS disk storage SKU for the jumpbox. | `StandardSSD_LRS` | No |
| `aiSearchResourceId` | ARM Resource ID of existing AI Search | `''` (creates new) | No |
| `azureStorageAccountResourceId` | ARM Resource ID of existing Storage account | `''` (creates new) | No |
| `azureCosmosDBAccountResourceId` | ARM Resource ID of existing Cosmos DB | `''` (creates new) | No |
| `apiManagementResourceId` | ARM Resource ID of existing API Management service | `''` (no APIM) | No |
| `newOrExistingApplicationInsights` | Create a new Application Insights resource or connect an existing one. If `applicationInsightsResourceId` is provided, the existing resource is used. | `new` | No |
| `applicationInsightsName` | Name of the Application Insights resource to create, or to reference in the current resource group when no resource ID is provided. | `appi-<accountName>` | No |
| `applicationInsightsResourceId` | ARM Resource ID of an existing Application Insights resource for Foundry tracing. | `''` (creates new) | No |
| `logAnalyticsWorkspaceName` | Name of the Log Analytics workspace to create for new workspace-based Application Insights. | `log-<accountName>` | No |
| `applicationInsightsRetentionInDays` | Retention in days for the new Log Analytics workspace and Application Insights component. | `90` | No |
| `existingDnsZones` | Map of DNS zone names to full ARM resource IDs | All empty (creates new) | No |
| `dnsZoneNames` | DNS zone names passed to existing-resource validation | Seven zones listed under Private DNS Zones | No |

Defaults above are from [main.bicep](./main.bicep). The parameter template overrides several names and network prefixes. Account and project names are lowercased and have `uniqueSuffix` appended.

#### BYO Resource Details

1. **Use Existing Virtual Network and Subnets**

Set `existingVnetResourceId` to the full VNet resource ID and choose explicit subnet names and prefixes that fit its address space:

```bicep
param existingVnetResourceId = '/subscriptions/<subscription-id>/resourceGroups/<network-rg>/providers/Microsoft.Network/virtualNetworks/<vnet-name>'
param agentSubnetName = 'agent-subnet'
param agentSubnetPrefix = '192.168.0.0/24'
param peSubnetName = 'pe-subnet'
param peSubnetPrefix = '192.168.1.0/24'
```

The existing-VNet module writes the named subnet resources, including address prefixes and delegations. Review existing subnet configuration before deployment; do not assume NSGs, route tables, or other subnet properties will be preserved. If prefixes are empty, the module derives them from the VNet's first address prefix without checking for occupied ranges.

To reuse private DNS zones, edit the corresponding entries in the full `existingDnsZones` map in your parameter file. Use full resource IDs, for example:

```bicep
// Entry inside existingDnsZones:
'privatelink.services.ai.azure.com': '/subscriptions/<dns-subscription-id>/resourceGroups/<dns-rg>/providers/Microsoft.Network/privateDnsZones/privatelink.services.ai.azure.com'
```

💡 **Cross-Subscription DNS Zones**: Existing DNS zones can be in any subscription as long as each non-empty `existingDnsZones` value is the full private DNS zone resource ID and the deployment identity has permission to create virtual network links in that DNS zone scope.

⚠️ **Important**: Empty `existingDnsZones` values create new DNS zones in the current deployment resource group. Existing zones are referenced individually from their full resource IDs.

⚠️ **Migration note**: Earlier versions accepted resource group names as `existingDnsZones` values. Update those values to full private DNS zone resource IDs before deploying this version.


2. **Use an existing Azure Cosmos DB for NoSQL**

Set `azureCosmosDBAccountResourceId` to the full resource ID:

```bicep
param azureCosmosDBAccountResourceId = '/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.DocumentDB/databaseAccounts/<account-name>'
```

> **⚠️ Important: Cosmos DB Connection Requirements**
>
> When creating the Cosmos DB connection (e.g., via REST API or ARM), ensure the following:
> - The `authType` **must** be set to `AAD`. This is the only supported authentication type for the Cosmos DB connection used by the Agent Service.
> - The `metadata` section **must** include the `ResourceId` property, set to the full Azure Resource ID of your Cosmos DB account. The Agent Service relies on this property to correctly identify and connect to your Cosmos DB resource. Omitting `ResourceId` from the metadata will cause the connection to fail.
>
> Example connection properties:
> ```json
> {
>   "category": "CosmosDB",
>   "authType": "AAD",
>   "metadata": {
>     "ApiType": "Azure",
>     "ResourceId": "/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DocumentDB/databaseAccounts/{cosmosDbAccountName}",
>     "location": "{region}"
>   }
> }
> ```


3. **Use an existing Azure AI Search resource**

```bicep
param aiSearchResourceId = '/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Search/searchServices/<search-service-name>'
```


4. **Use an existing Azure Storage account**

```bicep
param azureStorageAccountResourceId = '/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Storage/storageAccounts/<storage-account-name>'
```

5. **Use an existing Azure API Management service**

```bicep
param apiManagementResourceId = '/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.ApiManagement/service/<apim-name>'
```

The APIM service must support inbound private endpoints. This deployment creates the gateway private endpoint and DNS integration, not APIM APIs, policies, or agent tool connections. Review public network access on all reused services separately; the template does not harden their existing service configuration.

6. **Use an existing Application Insights resource for Foundry tracing**

To reuse an existing Application Insights resource instead of creating a new one, set `newOrExistingApplicationInsights` to `existing` and provide the full ARM resource ID:
```bicep
param newOrExistingApplicationInsights = 'existing'
param applicationInsightsResourceId = '/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Insights/components/<application-insights-name>'
```

An existing resource ID takes precedence regardless of `newOrExistingApplicationInsights`. With `existing` and no resource ID, `applicationInsightsName` references a component in the deployment resource group. With `new` and no resource ID, the template creates a workspace-based component and a Log Analytics workspace. In both cases, it creates a Foundry account connection with:
- category: `AppInsights`
- auth type: `ApiKey`
- shared to all projects in the Foundry account
- target and metadata `ResourceId` set to the Application Insights resource ID

> **Note:** This tracing connection does not create Azure Monitor Private Link Scope or private ingestion/query endpoints. If your policy requires private Azure Monitor ingestion/query, add AMPLS and the required Azure Monitor private DNS zones as an additional networking module.

7. **Create a private Windows jumpbox for portal access**

Set `enableJumpbox` to `true` to create a Windows VM without a public IP. Azure Bastion remains enabled by default for compatibility with the existing jumpbox behavior. Set `enableBastion` to `false` when the VNet already has Bastion or when the jumpbox is reachable through another private network path.

For a new VNet, the template can derive jumpbox subnet prefixes from `vnetAddressPrefix`, or you can provide them explicitly:
- param enableJumpbox = true
- param enableBastion = false
- param jumpboxRdpSourceAddressPrefix = 'VirtualNetwork'

To create Azure Bastion as the managed entry point, set `enableBastion` to `true` and provide a Bastion subnet prefix when needed:
- param enableJumpbox = true
- param enableBastion = true
- param bastionSubnetPrefix = '192.168.2.0/26'
- param jumpboxSubnetPrefix = '192.168.3.0/24'

For an existing VNet, explicitly set non-overlapping `jumpboxSubnetPrefix` and, when `enableBastion=true`, `bastionSubnetPrefix` values rather than relying on derived ranges. Azure Bastion requires a subnet named exactly `AzureBastionSubnet`, and only one Bastion host is supported per VNet. Keep `enableBastion` set to `false` if the VNet already has Bastion or you do not want Bastion created. The parameter template places the jumpbox in `192.168.3.0/24`; the derived default is `192.168.2.0/24`, which overlaps the derived Bastion range `192.168.2.0/26`. Set explicit non-overlapping prefixes when enabling both without the parameter template.

> **Important:** Supply `jumpboxAdminPassword` securely at deployment time. Do not commit it to `main.bicepparam`, `azuredeploy.parameters.json`, or source control.

> **Networking note:** The jumpbox VM has no public IP. When `enableBastion=false`, no `AzureBastionSubnet`, Bastion host, or Bastion public IP is created; the jumpbox NSG allows RDP only from `jumpboxRdpSourceAddressPrefix`. The VM still needs outbound HTTPS to reach `ai.azure.com`, Microsoft Entra sign-in, and Azure management endpoints. Private Foundry endpoints resolve privately only if VNet DNS is configured to resolve the linked private DNS zones.

---

## Deploy the Bicep template

Run the following from the repository root. Deploy the local Bicep source rather than an upstream sample so that this repository's tracing and jumpbox options are included.

1. Sign in, select the target subscription, and copy the parameter template:

   ```bash
   az login
   az account set --subscription <subscription-id>
   cd solutions/private-foundry-setup
   cp main.bicepparam.template main.bicepparam
   ```

2. Edit [main.bicepparam.template](./main.bicepparam.template)'s copied values in `main.bicepparam`. Review resource names, region, existing resource IDs, DNS zones, and network ranges. The template selects `swedencentral` and includes explicit non-overlapping jumpbox and Bastion prefixes.

   Keep the local parameter file out of commits, especially if it contains credentials. To enable the jumpbox, set `enableJumpbox = true` and supply `jumpboxAdminPassword` through a secure parameter source, such as a Key Vault secret reference using Bicep's `az.getSecret()`. Do not put a plaintext password in the parameter file or shell history.

3. Create or select a resource group, then validate and preview the deployment:

   ```bash
   az group create --name <resource-group> --location <azure-region>
   az deployment group validate \
     --resource-group <resource-group> \
     --template-file main.bicep \
     --parameters main.bicepparam
   az deployment group what-if \
     --resource-group <resource-group> \
     --template-file main.bicep \
     --parameters main.bicepparam
   ```

4. Review the proposed changes, then deploy:

   ```bash
   az deployment group create \
     --name private-foundry \
     --resource-group <resource-group> \
     --template-file main.bicep \
     --parameters main.bicepparam
   ```

> **Note:** To access a private Foundry resource securely, use one of the following:
> - A VM or jump box on the virtual network, optionally accessed through Azure Bastion
> - Azure VPN Gateway
> - Azure ExpressRoute

### Verify the deployment

- Confirm the deployment and project capability host have succeeded.
- From a host with private VNet connectivity, verify that Foundry, Storage, Cosmos DB, AI Search, and optional APIM hostnames resolve to their private endpoint addresses.
- Open the Foundry project from that host and verify its service connections.
- Deploy a supported model separately, then test an agent using the project.
- Verify the Application Insights connection and tracing for your application; configure private Azure Monitor connectivity separately if required.

Retrieve the tracing and optional jumpbox/Bastion resource IDs from the deployment outputs:

```bash
az deployment group show \
  --name private-foundry \
  --resource-group <resource-group> \
  --query properties.outputs
```

Log Analytics outputs are empty when Application Insights is reused. Jumpbox outputs are empty when it is disabled; Bastion outputs are empty unless both `enableJumpbox` and `enableBastion` are enabled.

### Cleanup

Delete the project capability host before the account capability host, and follow the [account cleanup guidance](#account-deletion-prerequisites-and-cleanup-guidance) before reusing the agent subnet.

Only delete the resource group if it is dedicated to this deployment and contains no resources you need to retain:

```bash
az group delete --name <your-resource-group> --yes --no-wait
```

> **Important**: If you need to reuse the same subnet, follow the [Account Deletion Prerequisites and Cleanup Guidance](#account-deletion-prerequisites-and-cleanup-guidance) to properly purge the account and wait for the capability host to fully unlink (~20 minutes).

Resources deployed into an existing VNet's resource group, and links or role assignments on reused resources in other resource groups or subscriptions, are not removed by deleting the deployment resource group. Review and clean up those changes separately without deleting shared resources.

---

## Network Secured Agent Project Architecture Deep Dive

```
┌─────────────────────────────────────────────────────────────────────┐
│  Secure Access (VPN Gateway / ExpressRoute / Azure Bastion)         │
└──────────────────────────────────┬──────────────────────────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │   Microsoft Foundry           │
                    │   (publicNetworkAccess:      │
                    │        DISABLED)             │
                    │                              │
                    │  ┌────────────────────────┐  │
                    │  │   Foundry Project       │  │
                    │  │   (Agent Workspace)     │  │
                    │  └───────────┬────────────┘  │
                    └──────────────┼──────────────┘
                                   │ Subnet Delegation
                    ┌──────────────▼──────────────┐
                    │   BYO Virtual Network        │
                    │   (192.168.0.0/16)           │
                    │                              │
                    │  ┌──────────────────────┐    │
                    │  │ Agent Subnet          │   │
                    │  │ (192.168.0.0/24)      │   │  ◄── Delegated to
                    │  │ Microsoft.App/envs    │   │      Microsoft.App/environments
                    │  └──────────────────────┘    │
                    │                              │
                    │  ┌──────────────────────┐    │
                    │  │ PE Subnet             │   │
                    │  │ (192.168.1.0/24)      │   │
                    │  │                       │   │
                    │  │ ┌────────┐ ┌────────┐ │   │
                    │  │ │Storage │ │Cosmos  │ │   │  ◄── Private endpoints
                    │  │ └────────┘ └────────┘ │   │      (no public access)
                    │  │ ┌────────┐ ┌────────┐ │   │
                    │  │ │Search  │ │Foundry │ │   │
                    │  │ └────────┘ └────────┘ │   │
                    │  │ ┌────────┐            │   │
                    │  │ │APIM    │ (optional) │   │
                    │  │ └────────┘            │   │
                    │  └──────────────────────┘    │
                    └──────────────────────────────┘
```

### Core Components

**Microsoft Foundry** resource
- Central orchestration point
- Manages service connections
- Set networking and policy configurations

**Foundry** project
- Defines the workspace configuration 
- Service integration 
- Agents are created within a specific project, and each project acts as an isolated workspace. This means:
  - All agents in the same project share access to the same file storage, thread storage (conversation history), and search indexes.
  - Data is isolated between projects. Agents in one project cannot access resources from another. Projects are currently the unit of  sharing and isolation in Foundry. See the what is AI foundry article for more information on Foundry projects. 

**Bring Your Own (BYO) Azure Resources**: ensures all sensitive data remains under customer control. All agents created using our service are stateful, meaning they retain information across interactions. With this setup, agent states are automatically stored in customer-managed, single-tenant resources. The required Bring Your Own Resources include: 
- BYO File Storage: All files uploaded by developers (during agent configuration) or end-users (during interactions) are stored directly in the customer’s Azure Storage account.
- BYO Search: All vector stores created by the agent leverage the customer’s Azure AI Search resource.
- BYO Thread Storage: All customer messages and conversation history will be stored in the customer’s own Azure Cosmos DB account.

By bundling these BYO features (file storage, search, and thread storage), the standard setup guarantees that your deployment is secure by default. All data processed by Microsoft Foundry Agent Service is automatically stored at rest in your own Azure resources, helping you meet internal policies, compliance requirements, and enterprise security standards.

### Azure Resources Created

Microsoft Foundry (Cognitive Services)
- Type: Microsoft.CognitiveServices/accounts
- API version: 2025-04-01-preview
- Kind: AIServices
- SKU: S0
- Identity: System-assigned
- Features:
  - Custom subdomain name
  - Disabled public network access
  - Network ACLs with Azure Services bypass 

AI Model Deployment
- Not created by the current template; deploy a supported model separately

Azure AI Search 
- Type: Microsoft.Search/searchServices
- API version: 2024-06-01-preview
- SKU: standard 
- Partition Count: 1 
- Replica Count: 1 
- Hosting Mode: default 
- Semantic Search: disabled
- Features:
  -  Disabled public network access
  -  AAD auth with HTTP 401 challenge
  -  System-assigned managed identity

Storage Account 
- Type: Microsoft.Storage/storageAccounts 
- API version: 2023-05-01
- Kind: StorageV2 
- SKU: ZRS or GRS (region dependent; use Standard_GRS if ZRS not available) 
- Features:
  - Blob storage for agent files
  - Minimum TLS Version: 1.2
  - Block public blob access
  - Disabled public network access
  - Force Azure AD authentication (SharedKey access disabled) 

Cosmos DB Account 
- Type: Microsoft.DocumentDB/databaseAccounts 
- API version: 2024-11-15 
- Kind: GlobalDocumentDB (SQL API) 
- Consistency Level: Session 
- Database Account Offer Type: Standard 
- Features:
  - Disabled public network access
  - Disabled local auth
  - Single region deployment 

Azure API Management (Optional — BYO)
- Type: Microsoft.ApiManagement/service (existing resource, not created by this template)
- Integration: Connected via private endpoint when `apiManagementResourceId` is provided
- Private DNS Zone: `privatelink.azure-api.net`
- Sub Resource: Gateway
- Features:
  - Private endpoint within the VNet for secure API access
  - Existing APIM public access settings are not changed

Log Analytics Workspace
- Type: Microsoft.OperationalInsights/workspaces
- API version: 2025-02-01
- SKU: PerGB2018
- Created only when a new Application Insights resource is requested
- Used by workspace-based Application Insights for Foundry traces

Application Insights
- Type: Microsoft.Insights/components
- API version: 2020-02-02
- Kind: web
- Application type: web
- Integration: Connected to the Foundry account by an `AppInsights` connection for tracing
- Existing resource support: Provide `applicationInsightsResourceId` to reuse an existing component

Azure Bastion and Windows Jumpbox (Optional)
- Types: Microsoft.Network/bastionHosts, Microsoft.Network/publicIPAddresses, Microsoft.Compute/virtualMachines, Microsoft.Network/networkInterfaces, Microsoft.Network/networkSecurityGroups
- Created only when `enableJumpbox` is `true`
- VM access: RDP through Azure Bastion, existing Bastion, VPN, or another private path
- VM public IP: None
- Bastion host, subnet, and public IP: Created only when both `enableJumpbox` and `enableBastion` are `true`
- Purpose: Open Foundry portal and validate private endpoint access from inside the VNet

### Network Security Design
This implementation uses custom VNet support with subnet delegation. The network modules create a VNet or create/update subnets within an existing VNet.

Network Security
- Public network access disabled on Foundry and newly created agent data stores
- Private endpoints for Foundry, Storage, Cosmos DB, AI Search, and optional APIM
- No outbound firewall or route-based egress filtering is deployed
- Existing service public access settings are not changed

**Network Infrastructure**
- A Virtual Network (192.168.0.0/16) is created (if existing isn't passed in)
- Agent Subnet (192.168.0.0/24): Hosts Agent client
- Private endpoint Subnet (192.168.1.0/24): Hosts private endpoints

**Private Endpoints** 
Private endpoints ensure secure, internal-only connectivity. Private endpoints are created for the following:
- Microsoft Foundry
- Azure AI Search
- Azure Storage
- Azure Cosmos DB
- Azure API Management (if provided)

Application Insights is connected for tracing but does not receive a private endpoint in this template. Private Azure Monitor ingestion/query requires Azure Monitor Private Link Scope and additional private DNS zones.

When `enableJumpbox` is true, the template also creates:
- A dedicated jumpbox subnet
- A jumpbox NSG allowing RDP from the Bastion subnet when `enableBastion=true`, or from `jumpboxRdpSourceAddressPrefix` otherwise
- `AzureBastionSubnet`, a Bastion host, and its public IP only when `enableBastion=true`

Do not attach a partial custom NSG to `AzureBastionSubnet`; Azure Bastion requires a specific rule set if that subnet is secured with an NSG.

**Private DNS Zones**
| Private Link Resource Type | Sub Resource | Private DNS Zone Name | Public DNS Zone Forwarders |
|----------------------------|--------------|------------------------|-----------------------------|
| **Microsoft Foundry**       | account      | `privatelink.cognitiveservices.azure.com`<br>`privatelink.openai.azure.com`<br>`privatelink.services.ai.azure.com` | `cognitiveservices.azure.com`<br>`openai.azure.com`<br>`services.ai.azure.com` |
| **Azure AI Search**        | searchService| `privatelink.search.windows.net` | `search.windows.net` |
| **Azure Cosmos DB**        | Sql          | `privatelink.documents.azure.com` | `documents.azure.com` |
| **Azure Storage**          | blob         | `privatelink.blob.core.windows.net` | `blob.core.windows.net` |
| **Azure API Management** (Optional) | Gateway     | `privatelink.azure-api.net` | `azure-api.net` |

### Authentication & Authorization

- **Managed Identity**
  - Zero-trust security model
  - Managed identities for agent data-store access
  - Application Insights uses an `ApiKey` connection containing its connection string

  This template uses system-assigned managed identities; it does not expose a user-assigned identity option.

- **Role Assignments**
  - **Azure AI Search**
    - Search Index Data Contributor (`8ebe5a00-799e-43f5-93ac-243d3dce84a7`)
    - Search Service Contributor (`7ca78c08-252a-4471-8644-bb5ff32d4ba0`)
  - **Azure Storage Account**
    - Storage Blob Data Contributor (`ba92f5b4-2d11-453d-a403-e96b0029c9fe`) at account scope
    - Storage Blob Data Owner (`b7e6dc6d-f1e8-4753-8033-0f276bb0955b`) at account scope, with the ABAC condition defined in [blob-storage-container-role-assignments.bicep](./modules-network-secured/blob-storage-container-role-assignments.bicep)
    - Two containers will automatically be provisioned during the project create capability host process:
      - Azure Blob Storage Container: `<workspaceId>-azureml-blobstore`
      - Azure Blob Storage Container: `<workspaceId>-agents-blobstore`
  - **Cosmos DB for NoSQL**
    - Cosmos DB Operator (`230815da-be43-4aae-9cb4-875f7bd000aa`)
    - Cosmos DB Built-in Data Contributor
    - Three containers will automatically be provisioned during the create capability host process:
      - Cosmos DB for NoSQL container: `<${projectWorkspaceId}>-thread-message-store`
      - Cosmos DB for NoSQL container: `<${projectWorkspaceId}>-system-thread-message-store`
      - Cosmos DB for NoSQL container: `<${projectWorkspaceId}>-agent-entity-store`


---

## Module Structure

```text
modules-network-secured/
├── add-project-capability-host.bicep               # Configuring the project's capability host
├── ai-account-identity.bicep                       # Microsoft Foundry deployment and configuration
├── ai-project-identity.bicep                       # Foundry project deployment and connection configuration           
├── application-insights.bicep                      # Application Insights tracing resource and Foundry connection
├── ai-search-role-assignments.bicep                # AI Search RBAC configuration
├── azure-storage-account-role-assignment.bicep     # Storage Account RBAC configuration
├── blob-storage-container-role-assignments.bicep   # Blob Storage Container RBAC configuration
├── cosmos-container-role-assignments.bicep         # CosmosDB container Account RBAC configuration
├── cosmosdb-account-role-assignment.bicep          # CosmosDB Account RBAC configuration
├── existing-vnet.bicep                             # Bring your existing virtual network to template deployment
├── format-project-workspace-id.bicep               # Formatting the project workspace ID
├── network-agent-vnet.bicep                        # Logic for routing virtual network set-up if existing virtual network is selected
├── private-dns-zone-link.bicep                     # Linking an existing private DNS zone to the VNet
├── private-endpoint-and-dns.bicep                  # Creating virtual networks and DNS zones. 
├── standard-dependent-resources.bicep              # Deploying CosmosDB, Storage, and Search
├── subnet.bicep                                    # Setting the subnet for Agent network injection
├── validate-existing-resources.bicep               # Validate existing CosmosDB, Storage, and Search to template deployment
├── windows-jumpbox.bicep                           # Optional Windows VM and Azure Bastion access path
└── vnet.bicep                                      # Deploying a new virtual network
```

> **Note:** For an existing VNet, the template sets the agent subnet delegation to `Microsoft.App/environments`. Review the subnet changes in `what-if` before applying them.

## Maintenance

### Regular Tasks

1. Review role assignments
2. Monitor network security
3. Check service health
4. Update configurations as needed

### Troubleshooting

1. Verify private endpoint connectivity
2. Check DNS resolution
3. Validate role assignments
4. Review network security groups

---

## References

- [Microsoft Foundry Networking Documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/configure-private-link?tabs=azure-portal&pivots=fdp-project)
- [Microsoft Foundry RBAC Documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/rbac-azure-ai-foundry?pivots=fdp-project)
- [Private Endpoint Documentation](https://learn.microsoft.com/en-us/azure/private-link/)
- [RBAC Documentation](https://learn.microsoft.com/en-us/azure/role-based-access-control/)
- [Network Security Best Practices](https://learn.microsoft.com/en-us/azure/security/fundamentals/network-best-practices)
