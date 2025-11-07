# Azure Data Lake Storage Setup

This guide explains how to set up bc2adls to export data from Dynamics 365 Business Central to Azure Data Lake Storage Gen2, with data consolidation through Azure Synapse Analytics.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Setup Steps](#setup-steps)
- [Configuration Details](#configuration-details)
- [Next Steps](#next-steps)

## Overview

The Azure Data Lake Storage option provides the most comprehensive solution for exporting Business Central data. It uses:
- **Business Central Extension**: Exports incremental updates to the data lake
- **Azure Data Lake Storage Gen2**: Stores data in CDM format
- **Azure Synapse Analytics**: Consolidates incremental updates into final datasets

### Key Features
- ✅ CDM (Common Data Model) support
- ✅ CSV and Parquet format options
- ✅ Advanced data transformation pipelines
- ✅ Shared metadata tables for Spark/SQL access
- ✅ Power BI integration via CDM folders
- ✅ Enterprise-grade scalability

## Architecture

The following diagram illustrates the data flow:

![Architecture](https://github.com/Bertverbeek4PS/bc2adls/blob/main/.assets/architecture.png)

**Data Flow:**
1. Business Central exports incremental updates to the `deltas` folder in ADLS Gen2
2. Azure Synapse pipeline consolidates deltas into the `data` folder
3. Data is accessible via:
   - CDM manifest (`data.cdm.manifest.json`)
   - Direct CSV/Parquet files
   - Shared metadata tables (Spark/SQL)
   - Power BI connections

## Prerequisites

Before starting, ensure you have:

- ✅ **Azure subscription** with appropriate permissions
- ✅ **Dynamics 365 Business Central** environment (Online or On-Premises)
- ✅ **Global Administrator** or **Application Administrator** role in Azure AD
- ✅ **User with SUPER permissions** in Business Central
- ✅ **Basic knowledge** of Azure Portal and Business Central administration

## Setup Steps

### Step 1: Create an Azure Service Principal

Create an App Registration in Azure Active Directory to authenticate the connection between Business Central and Azure.

1. Navigate to **Azure Portal** > **Azure Active Directory** > **App registrations**
2. Click **New registration**
3. Provide a name (e.g., "BC2ADLS")
4. Under **Supported account types**, select **Accounts in this organizational directory only**
5. Add redirect URI: `https://businesscentral.dynamics.com/OAuthLanding.htm`
6. Click **Register**

**Note the following values** (you'll need them later):
- **a) Application (client) ID**
- **b) Directory (tenant) ID**

![App Registration](https://github.com/Bertverbeek4PS/bc2adls/blob/main/.assets/appRegistration.png)

7. Go to **Certificates & secrets** > **New client secret**
8. Add a description and expiration period
9. Click **Add**
10. **c) Copy the secret value immediately** (it won't be shown again)

---

### Step 2: Configure Azure Data Lake Gen2

Create a storage account with hierarchical namespace enabled (Data Lake Gen2).

1. Navigate to **Azure Portal** > **Storage accounts**
2. Click **Create**
3. Fill in the required fields:
   - **Subscription**: Select your subscription
   - **Resource group**: Create new or use existing
   - **Storage account name**: Enter a unique name (e.g., "bc2adlsstorage")
   - **Region**: Choose your preferred region
   - **Performance**: Standard
   - **Redundancy**: Choose based on your requirements (LRS, GRS, etc.)
4. Go to the **Advanced** tab
5. Enable **Hierarchical namespace** under Data Lake Storage Gen2
6. Click **Review + create** > **Create**

**Create a container:**
1. Once deployed, open the storage account
2. Navigate to **Data storage** > **Containers**
3. Click **+ Container**
4. Enter a name (e.g., "businesscentral" - must follow [naming requirements](https://docs.microsoft.com/en-us/rest/api/storageservices/Naming-and-Referencing-Containers--Blobs--and-Metadata))
5. Keep **Private** access level
6. Click **Create**

---

### Step 3: Grant Permissions to Service Principal

The service principal needs permissions to read/write data in the storage account.

1. Open your **Storage account**
2. Navigate to **Access Control (IAM)**
3. Click **Add** > **Add role assignment**
4. Select role: **Storage Blob Data Contributor**
5. Click **Next**
6. Click **Select members**
7. Search for your App Registration name (from Step 1)
8. Select it and click **Select**
9. Click **Review + assign**

![Storage Account Role Assignment](https://github.com/Bertverbeek4PS/bc2adls/blob/main/.assets/storageAccount.png)

---

### Step 4: Install Business Central Extension

Install the bc2adls extension in your Business Central environment.

1. Download the latest release in the releases section
2. Open the folder in **Visual Studio Code** with AL Language extension installed
3. Press **F5** or use **Ctrl+Shift+P** > **AL: Publish**
4. The extension will compile and install in your BC environment

**Assign Permission Sets:**

The extension includes three permission sets. Assign them to appropriate users:

| Permission Set | Purpose | Assign to |
|---------------|---------|-----------|
| **ADLSE - Setup** | Configure export settings | Administrators |
| **ADLSE - Execute** | Run exports | Users running exports |
| **ADLSE - Track Delete** | Track record deletions | All users who delete records from exported tables |

---

### Step 5: Configure Business Central Settings

Configure the connection between Business Central and Azure Data Lake.

**💡 Tip:** For a complete reference of all configuration options, see the **[Configuration Reference](Configuration-Reference)** page.

1. Open Business Central
2. Search for and open **Export to Azure Data Lake Storage** (Page 82560)
3. Fill in the following fields:

#### Connection Settings

| Field | Value | Description |
|-------|-------|-------------|
| **Storage Type** | Azure Data Lake | Select Azure Data Lake Storage Gen2 |
| **Container** | `businesscentral` | Container name from Step 2 |
| **Account name** | `bc2adlsstorage` | Storage account name from Step 2 |
| **Tenant ID** | From Step 1 (b) | Directory (tenant) ID |
| **Client ID** | From Step 1 (a) | Application (client) ID |
| **Client secret** | From Step 1 (c) | Client secret value |

#### Export Settings

| Field | Value | Description |
|-------|-------|-------------|
| **Max payload size (MiBs)** | `4` (default) | Size of individual uploads to data lake |
| **CDM data format** | **Parquet** (recommended) | Format for consolidated data |
| **Skip row version sorting** | `No` (default) | Enable only if experiencing timeouts |
| **Delayed Export** | `0` (default) | Delay in seconds before exporting changes |
| **Emit telemetry** | `Yes` (default) | Send operational telemetry |
| **Export Enum as Integer** | `No` (default) | Export enum values as integers or text |
| **Add delivered DateTime** | Based on preference | Include export timestamp in files |

![BC Configuration Page](https://github.com/Bertverbeek4PS/bc2adls/blob/main/.assets/bcAdlsePage.png)

#### Important Notes

- ⚠️ Settings apply to **all companies** in the BC environment
- ⚠️ All companies export to the **same container**
- ⚠️ Use **different containers** for different BC environments
- ⚠️ **Parquet format** is recommended for better handling of special characters

---

### Step 6: Create Azure Synapse Analytics Workspace

Create a workspace to run data consolidation pipelines.

1. Navigate to **Azure Portal** > **Create a resource**
2. Search for **Azure Synapse Analytics**
3. Click **Create**
4. Fill in the required fields:
   - **Subscription**: Select your subscription
   - **Resource group**: Use same as storage account
   - **Workspace name**: Enter unique name (e.g., "bc2adls-synapse")
   - **Region**: Same as storage account
   - **Data Lake Storage Gen2**: 
     - Create a **new storage account** for workspace (separate from BC data)
     - Or use existing workspace storage
   - **File system name**: Enter name (e.g., "synapseworkspace")
5. Go to **Security** tab
6. Set SQL administrator credentials
7. Click **Review + create** > **Create**

**Open Synapse Studio:**
1. Once deployed, open the Synapse workspace
2. Click **Open** under **Open Synapse Studio** on the Overview blade

---

### Step 7: Create Synapse Linked Service

Create a connection from Synapse to your BC data in the data lake.

1. In **Synapse Studio**, navigate to **Manage** (toolbox icon)
2. Under **External connections**, select **Linked services**
3. Click **+ New**
4. Select **Azure Data Lake Storage Gen2**
5. Click **Continue**
6. Configure the linked service:
   - **Name**: `AzureDataLakeStorage` (⚠️ use exact name)
   - **Authentication method**: Service Principal
   - **Account selection method**: Enter manually
   - **URL**: `https://<storage-account-name>.dfs.core.windows.net`
     - Replace `<storage-account-name>` with your storage account from Step 2
   - **Tenant**: Tenant ID from Step 1 (b)
   - **Service principal ID**: Application ID from Step 1 (a)
   - **Service principal credential type**: Service principal key
   - **Service principal key**: Client secret from Step 1 (c)
7. Click **Test connection** to verify
8. Click **Create**

![New Linked Service](https://github.com/Bertverbeek4PS/bc2adls/blob/main/.assets/synapseNewLinkedService.png)

---

### Step 8: Deploy Synapse Pipelines

Import the pre-built pipelines and resources into Synapse Studio.

**Important:** Resources must be created in the exact order shown below.

#### Import Process

For each resource in the table:
1. In Synapse Studio, navigate to the appropriate tab
2. Click the **+** icon
3. Select the menu item specified
4. Create a dummy resource with the **exact name** from the table
5. Click the **{ }** (curly braces) button in the top right
6. Replace all JSON content with the content from the linked file
7. Click away or save to apply changes

#### Resources to Import

| # | Name | Tab | Menu Item | File |
|---|------|-----|-----------|------|
| 1 | `data_dataset` | Data | Integration dataset | [synapse/dataset/data_dataset.json](../synapse/dataset/data_dataset.json) |
| 2 | `data_dataset_parquet` | Data | Integration dataset | [synapse/dataset/data_dataset_parquet.json](../synapse/dataset/data_dataset_parquet.json) |
| 3 | `dataManifest_dataset` | Data | Integration dataset | [synapse/dataset/dataManifest_dataset.json](../synapse/dataset/dataManifest_dataset.json) |
| 4 | `deltas_dataset` | Data | Integration dataset | [synapse/dataset/deltas_dataset.json](../synapse/dataset/deltas_dataset.json) |
| 5 | `deltasManifest_dataset` | Data | Integration dataset | [synapse/dataset/deltasManifest_dataset.json](../synapse/dataset/deltasManifest_dataset.json) |
| 6 | `entity_dataset` | Data | Integration dataset | [synapse/dataset/entity_dataset.json](../synapse/dataset/entity_dataset.json) |
| 7 | `staging_dataset` | Data | Integration dataset | [synapse/dataset/staging_dataset.json](../synapse/dataset/staging_dataset.json) |
| 8 | `Consolidation_flow` | Develop | Data flow | [synapse/dataflow/Consolidation_flow.json](../synapse/dataflow/Consolidation_flow.json) |
| 9 | `CreateParquetTable` | Develop | Notebook | [synapse/notebook/CreateParquetTable.ipynb](../synapse/notebook/CreateParquetTable.ipynb) |
| 10 | `Consolidation_OneEntity` | Integrate | Pipeline | [synapse/pipeline/Consolidation_OneEntity.json](../synapse/pipeline/Consolidation_OneEntity.json) |
| 11 | `Consolidation_CheckForDeltas` | Integrate | Pipeline | [synapse/pipeline/Consolidation_CheckForDeltas.json](../synapse/pipeline/Consolidation_CheckForDeltas.json) |
| 12 | `Consolidation_AllEntities` | Integrate | Pipeline | [synapse/pipeline/Consolidation_AllEntities.json](../synapse/pipeline/Consolidation_AllEntities.json) |

#### Publish Changes

1. Click **Validate all** in the top toolbar
2. Fix any errors if present
3. Click **Publish all**
4. Confirm publication

---

## Configuration Details

### CDM Data Format Options

| Format | Pros | Cons | Best For |
|--------|------|------|----------|
| **Parquet** | Better compression, handles special characters, faster queries | Requires Spark for some operations | Recommended for most scenarios |
| **CSV** | Human-readable, universal compatibility | Larger file sizes, special character issues | Legacy systems, simple exports |

### Max Payload Size

- Controls the size of individual blocks uploaded to the data lake
- Default: **4 MiB**
- Larger values = fewer uploads but more BC memory usage
- Adjust if experiencing timeout issues
- Must respect [Azure block size limits](https://docs.microsoft.com/en-us/rest/api/storageservices/put-block#remarks)

### Skip Row Version Sorting

- **Default**: Disabled (records are sorted by row version)
- **Enable** only temporarily if initial export times out on large tables
- When enabled:
  - ✅ Avoids query timeouts
  - ❌ May export duplicate records on subsequent runs
  - ❌ Reduces performance
- **Disable** after initial data transfer completes

### Delayed Export

- Creates a delay (in seconds) before changes are exported
- Use case: Prevent exporting data mid-transaction
- Set to the duration of your longest expected transaction
- Example: `300` = 5-minute delay
- Ensures transaction consistency

---

## Next Steps

Once setup is complete:

1. **[Configure table exports](Execution-Guide#exporting-data-from-bc)** - Select tables and fields to export
2. **[Run your first export](Execution-Guide#running-the-export)** - Test with a few tables
3. **[Execute consolidation pipeline](Execution-Guide#running-the-integration-pipeline)** - Merge deltas into final data
4. **[Schedule recurring exports](Scheduling-Exports)** - Automate with Job Queue
5. **[Consume data in Power BI](Execution-Guide#consuming-the-cdm-data)** - Connect to CDM folders
6. **[Optional: Set up shared metadata tables](Shared-Metadata-Tables)** - Enable Spark/SQL access

### Recommended Reading

- [Execution Guide](Execution-Guide) - Detailed export and pipeline execution instructions
- [Power Automate Integration](Power-Automate-Integration) - Automate pipeline triggering
- [Shared Metadata Tables](Shared-Metadata-Tables) - Advanced Synapse integration
- [FAQs](FAQs) - Common questions and troubleshooting

---

## Troubleshooting

### Connection Issues

**Problem**: "Could not authenticate with Azure"
- ✅ Verify Tenant ID, Client ID, and Client Secret are correct
- ✅ Ensure redirect URI is set: `https://businesscentral.dynamics.com/OAuthLanding.htm`
- ✅ Check that service principal has Storage Blob Data Contributor role

**Problem**: "Container not found"
- ✅ Verify container name matches exactly (case-sensitive)
- ✅ Ensure container exists in the correct storage account

### Performance Issues

**Problem**: Export timing out
- ✅ Enable "Skip row version sorting" temporarily
- ✅ Reduce "Max payload size"
- ✅ Export fewer tables at once
- ✅ Enable "Report read-only data access" feature in BC

**Problem**: Large file sizes
- ✅ Switch to Parquet format for better compression
- ✅ Review selected fields - export only necessary ones

### For More Help

- 📖 Check [FAQs](FAQs) for common solutions
- 🐛 Report issues on [GitHub](https://github.com/Bertverbeek4PS/bc2adls/issues)
- 💬 Join community discussions

---

**Related Pages:**
- [Configuration Reference](Configuration-Reference) - Complete field reference
- [Execution Guide](Execution-Guide) - Running exports and pipelines
- [Scheduling Exports](Scheduling-Exports) - Automate with Job Queue
- [Shared Metadata Tables](Shared-Metadata-Tables) - Advanced Synapse integration
- [FAQs](FAQs) - Troubleshooting and common questions
- [Back to Home](Home)

**Next:** [Execution Guide](Execution-Guide) | [Back to Home](Home)
