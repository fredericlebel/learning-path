# Module 1: Describe Cloud Concepts (25–30%)

## 1. Describe Cloud Computing
* **Definition:** The delivery of computing services—including servers, storage, databases, networking, software, analytics, and intelligence—over the internet (“the cloud”).
* **Shared Responsibility Model:** * **The Golden Rule:** Cloud provider is responsible for the security **OF** the cloud. The customer is responsible for security **IN** the cloud.
    * *Analogy:* You rent an apartment. The landlord (Azure) ensures the building's structure and locks are safe. You (Customer) ensure your guests are allowed and your jewelry is in a safe.

* **Cloud Models:**
    * **Public:** Services offered over the public internet. No hardware to manage.
    * **Private:** Used by a single entity. Higher control/security but higher cost (CapEx).
    * **Hybrid:** Uses both Public and Private. Great for gradual migration or data sovereignty (keeping sensitive data on-prem).
* **Consumption-Based Model:** You pay only for the resources you use. No upfront costs.

## 2. Benefits of Using Cloud Services
* **High Availability & Scalability:** * *High Availability:* Minimal downtime (SLAs).
    * *Scalability:* Vertical (Power) vs Horizontal (Instances).
* **Reliability & Predictability:** * *Reliability:* Ability to recover from failures (Resilience).
    * *Predictability:* Confidence in Performance (speed) and Cost (billing).
* **Security & Governance:** Azure provides tools (Policies, Blueprints) to ensure compliance and protection.
* **Manageability:** * *Management of the cloud:* Via Portal, CLI, PowerShell, or **Terraform**.
    * *Management in the cloud:* Auto-scaling, automated deployments.

## 3. Cloud Service Types

* **IaaS (Infrastructure as a Service):** * *What:* Virtual machines, Storage, Networks.
    * *Use Case:* "Lift and shift" migrations from on-prem to cloud.
* **PaaS (Platform as a Service):** * *What:* Environment for building/deploying apps without managing VMs.
    * *Use Case:* Developing a web app where you only care about the code.
* **SaaS (Software as a Service):** * *What:* Completed software product.
    * *Use Case:* Microsoft 365, Email, CRM.

---

### Cloud Pricing & Expenditure Models
| Model          | Description                                           | Financial Term                     |
| :------------- | :---------------------------------------------------- | :--------------------------------- |
| **On-Premise** | Buying physical servers and hardware upfront.         | **CapEx** (Capital Expenditure)    |
| **Cloud**      | Paying for services as you use them (Monthly/Hourly). | **OpEx** (Operational Expenditure) |

* **CapEx (Capital Expenditure):** High upfront cost, value of assets reduces over time (depreciation). Hard to scale quickly.
* **OpEx (Operational Expenditure):** No upfront cost, pay-as-you-go. Great for **Agility** and **Scaling**.
* **Consumption-Based Model:** You are billed for exactly what you use (Compute time, Storage GB, etc.). If you stop the service, the billing stops.

---

## Decision Matrix (Exam Scenarios)

* **Requirement:** Move a legacy SQL Server to the cloud with full OS control.
    * **Solution:** **IaaS** (Virtual Machine).
* **Requirement:** Focus on code, not the server or OS patching.
    * **Solution:** **PaaS** (App Service).
* **Requirement:** Use a shared infrastructure to lower costs.
    * **Solution:** **Public Cloud**.
* **Requirement:** Connect local servers to Azure for extra capacity.
    * **Solution:** **Hybrid Cloud**.
