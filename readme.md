# 🌐 Azure Resource Optimization Project  
**Role:** Cloud Architect, Tech Innovators LTD.  
**Objective:** Design and document an optimized set of Azure resources following best practices.

## 🧭 Overview

As part of Tech Innovators LTD’s cloud optimization initiative, the goal is to standardize resource deployment, improve performance, and minimize costs for a client expanding its workloads on Azure.  
This activity demonstrates the application of **Azure Resource Manager (ARM)**, **Azure Policy**, and **Azure Monitor** to achieve a cost-efficient, well-governed, and high-performance environment.

## ⚙️ Step 1 – Develop ARM Template

### 🎯 Objective
Create an ARM template that deploys a **Virtual Machine** inside a **Resource Group**, using parameters, variables, and comments for reusability and clarity.

### 🧩 Template Structure
- **Parameters:**  
  `adminUsername`, `adminPassword`, `dnsLabelPrefix`, `vmSize`, `location`

- **Variables:**  
  `storageAccountName`, `networkInterfaceName`, `publicIPAddressName`, `virtualNetworkName`, `subnetName`, `location`

- **Resources Deployed:**  
  - Virtual Network  
  - Subnet  
  - Public IP Address  
  - Network Interface  
  - Virtual Machine  

### 📝 Example Snippet
```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "adminUsername": {
      "type": "string",
      "metadata": { "description": "Admin username for the VM" }
    },
    "adminPassword": {
      "type": "securestring",
      "metadata": { "description": "Admin password for the VM" }
    },
    "dnsLabelPrefix": {
      "type": "string",
      "metadata": { "description": "DNS label prefix for public IP" }
    }
  },
  "variables": {
    "location": "[resourceGroup().location]",
    "vmName": "optimizedVM",
    "nicName": "vmNIC"
  },
  "resources": [
    {
      "type": "Microsoft.Compute/virtualMachines",
      "apiVersion": "2023-03-01",
      "name": "[variables('vmName')]",
      "location": "[variables('location')]",
      "properties": {
        "hardwareProfile": { "vmSize": "Standard_B2s" },
        "osProfile": {
          "computerName": "[variables('vmName')]",
          "adminUsername": "[parameters('adminUsername')]",
          "adminPassword": "[parameters('adminPassword')]"
        }
      }
    }
  ],
  "outputs": {}
}
```

> 💬 *Comments should be added throughout the template explaining each section and parameter.*

---

## 🛡️ Step 2 – Develop Azure Policies

### Policy 1: Enforce Resource Tag “Environment”

**Purpose:** Ensure all deployed resources include a mandatory `Environment` tag for governance and cost management.

**Policy Definition:**

```json
{
  "properties": {
    "displayName": "Enforce Environment Tag on Resources",
    "policyType": "Custom",
    "mode": "Indexed",
    "description": "This policy ensures that all resources have an 'Environment' tag.",
    "parameters": {
      "tagName": {
        "type": "String",
        "defaultValue": "Environment"
      }
    },
    "policyRule": {
      "if": {
        "field": "[concat('tags[', parameters('tagName'), ']')]",
        "exists": "false"
      },
      "then": {
        "effect": "deny"
      }
    }
  }
}
```

**Significance:**
This promotes consistent tagging for all resources, supporting **billing transparency**, **cost optimization**, and **environmental segregation** (e.g., Dev, Test, Prod).

---

### Policy 2: Restrict VM SKUs (Exclude G-Series)

**Purpose:** Enforce use of cost-efficient VM SKUs to avoid unnecessary spending.

**Policy Definition:**

```json
{
  "properties": {
    "displayName": "Restrict VM SKUs – Exclude G-Series",
    "policyType": "Custom",
    "mode": "All",
    "description": "Deny creation of costly G-Series virtual machines to control cost.",
    "policyRule": {
      "if": {
        "allOf": [
          { "field": "type", "equals": "Microsoft.Compute/virtualMachines" },
          { "field": "Microsoft.Compute/virtualMachines/sku.name", "like": "Standard_G*" }
        ]
      },
      "then": {
        "effect": "deny"
      }
    }
  }
}
```

**Significance:**
Reduces operational cost by preventing deployment of **high-cost, oversized SKUs**, ensuring alignment with budget and workload requirements.

---

## 📊 Step 3 – Suggest Monitoring Configuration

### Recommended Metrics

| Metric          | Purpose                         | Recommended Threshold | Alert Action                   |
| :-------------- | :------------------------------ | :-------------------: | :----------------------------- |
| CPU Utilization | Detect overuse or underuse      |    > 80% for 10 min   | Email/SMS via Action Group     |
| Memory Usage    | Monitor resource saturation     |         > 75%         | Scale up / investigate process |
| Disk I/O        | Monitor read/write latency      |     > 15ms latency    | Trigger storage diagnostics    |
| Network In/Out  | Track bandwidth or packet drops |   < 20% of baseline   | Notify admin team              |

### Tools and Setup

* **Azure Monitor:** For centralized metric collection
* **Log Analytics Workspace:** Store logs and enable KQL queries
* **Action Groups:** Configure alerts via email, SMS, or Teams
* **Azure Dashboard:** Visualize metrics and health at a glance

### Benefits

* Enables **proactive monitoring** and **automatic scaling**
* Prevents downtime through early detection of anomalies
* Improves **cost efficiency** by identifying idle or over-provisioned VMs

---

## 🧾 Conclusion

Through this project, the Azure environment has been:

* **Standardized** using ARM templates
* **Governed** with policy-based enforcement
* **Optimized** with cost-efficient SKUs
* **Monitored** for performance and reliability

This hands-on exercise mirrors the daily workflow of a Cloud Architect, applying **best practices** in infrastructure automation, governance, and performance management to deliver a scalable, cost-effective Azure solution.


## 📂 Deliverables

* `azuredeploy.json` — ARM Template
* `policy-tagging.json` — Enforce Tag Policy
* `policy-vmSKU.json` — Restrict VM SKU Policy
* This Markdown Report — Documentation and explanation

