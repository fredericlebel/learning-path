# Module 2: Azure Architecture and Services (35–40%)

## 1. Core Architectural Components
Azure follows a strict hierarchy for management and blast radius control.

### The Hierarchy (From Top to Bottom)
1.  **Management Groups:** Containers for managing access, policies, and compliance for multiple subscriptions.
2.  **Subscriptions:** A logical unit of Azure services linked to an Azure account (Billing boundary).
3.  **Resource Groups (RG):** A logical container for resources deployed on Azure.
    * *Rule:* A resource can only exist in **one** RG. RGs do not nest.
4.  **Resources:** Instances of services (VMs, Storage, VNets).

### Physical Infrastructure
* **Datacenters:** Physical buildings with networked servers.
* **Availability Zones (AZ):** Unique physical locations within a region. Each AZ is made up of one or more datacenters. Designed for **high availability**.
* **Regions:** Geographical areas containing at least one (usually more) Availability Zone.
* **Region Pairs:** Each Azure region is paired with another in the same geography (at least 300 miles away) to ensure business continuity during disasters.
* **Sovereign Regions:** Isolated instances of Azure for specific compliance (e.g., Azure Government, Azure China).

---

## 2. Azure Compute and Networking
### Compute Comparison
| Service                        | Type       | Best Use Case                                           |
| :----------------------------- | :--------- | :------------------------------------------------------ |
| **Virtual Machines**           | IaaS       | Full control over OS, legacy apps.                      |
| **Virtual Machine Scale Sets** | IaaS       | Identical VMs that auto-scale based on demand.          |
| **App Services**               | PaaS       | Hosting web apps and APIs without managing servers.     |
| **Container Instances (ACI)**  | PaaS       | Running a single container quickly without Kubernetes.  |
| **Azure Functions**            | Serverless | Small pieces of code triggered by events (Timer, HTTP). |
| **Azure Virtual Desktop**      | Desktop    | Secure remote desktop for employees.                    |

### Networking Essentials
* **Virtual Network (VNet):** Your private network in Azure.
* **Subnets:** Segments of a VNet for organization and security.
* **Peering:** Connecting two VNets together directly (Global or Local).
* **VPN Gateway:** Encrypted traffic between on-prem and Azure over the *public internet*.
* **ExpressRoute:** Dedicated **private connection** to Azure (doesn't go over the internet). High speed, low latency.
* **Endpoints:** * **Public:** Accessible via the internet.
    * **Private:** Accessible only within your VNet (private IP).

---

## 3. Azure Storage Services
### Storage Tiers & Redundancy
* **Hot Tier:** Frequent access, lower access cost, higher storage cost.
* **Cool Tier:** Infrequent access (30+ days), lower storage cost, higher access cost.
* **Archive Tier:** Rarely accessed (180+ days), lowest cost, highest latency (retrieval takes hours).

**Redundancy Options:**
* **LRS (Local):** 3 copies in one datacenter.
* **ZRS (Zone):** 3 copies across 3 zones in one region.
* **GRS (Geo):** Copied to a secondary region (Region Pair).

### Data Migration Tools
* **AzCopy:** Command-line utility for high-performance copying.
* **Storage Explorer:** GUI for managing cloud storage.
* **Azure File Sync:** Syncs on-prem file servers with Azure Files.
* **Data Box:** Physical device sent by Microsoft for massive data transfers (TB to PB).

---

## 4. Identity, Access, and Security
### Microsoft Entra ID (formerly Azure AD)
* **Authentication:** Who are you? (MFA, SSO, Passwordless).
* **Authorization:** What can you do? (**RBAC** - Role-Based Access Control).
* **Conditional Access:** "If [Condition] then [Allow/Deny]". (e.g., *If user is outside Canada, require MFA*).
* **External Identities:** Guest access for vendors/partners.

### Security Models
* **Zero Trust:** "Never trust, always verify." Every access request is authenticated and authorized.
* **Defense in Depth:** Layered security (Physical -> Identity -> Perimeter -> Network -> Compute -> Data).
* **Microsoft Defender for Cloud:** A tool for security posture management and threat protection.

---

## Decision Matrix (Exam Scenarios)

* **Requirement:** Ensure a VM stays online if a single datacenter fails.
    * **Solution:** **Availability Zones**.
* **Requirement:** Connect a local office to Azure with the highest security and no public internet.
    * **Solution:** **ExpressRoute**.
* **Requirement:** Move 50TB of data to Azure but the internet connection is too slow.
    * **Solution:** **Azure Data Box**.
* **Requirement:** Prevent a specific user from deleting a resource group regardless of their permissions.
    * **Solution:** **Resource Locks** (Read-Only or Delete).
* **Requirement:** Manage 50 subscriptions with the same set of security policies.
    * **Solution:** **Management Groups**.
