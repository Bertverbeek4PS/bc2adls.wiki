# Microsoft Fabric - Open Mirroring

This guide explains the third export option for Business Central data: using the **bc2adls extension** with Microsoft Fabric's **Open Mirroring** mode for automated CDC (Change Data Capture) processing.

## 📋 Table of Contents

- [Overview](#overview)
- [What is Open Mirroring Mode?](#what-is-open-mirroring-mode)
- [Key Features](#key-features)
- [Prerequisites](#prerequisites)
- [When to Use Open Mirroring Mode](#when-to-use-open-mirroring-mode)
- [Setup Overview](#setup-overview)
- [Comparison with Other Options](#comparison-with-other-options)
- [Resources](#resources)

## Overview

**Open Mirroring mode** uses the same bc2adls Business Central extension to export data to Microsoft Fabric Lakehouse, but **Fabric automatically handles the CDC processing** instead of requiring you to run notebook scripts manually.

## What is Open Mirroring Mode?

Open Mirroring mode in bc2adls is a simplified approach where:
- **Business Central extension (bc2adls)** exports incremental data changes to Fabric Lakehouse (deltas folder)
- **Microsoft Fabric automatically processes** these delta files using its native CDC capabilities
- **No manual notebook execution required** - Fabric handles consolidation automatically
- **Same granular control** as the notebook option (field-level selection, custom logic)
- **Automated data refresh** without running Python notebooks

**How it differs from Fabric Notebooks option:**

| Aspect | **Fabric Notebooks** | **Open Mirroring Mode** |
|--------|---------------------|------------------------|
| BC Extension | ✅ Required | ✅ Required |
| Export to Lakehouse | ✅ Yes | ✅ Yes |
| Delta Files | ✅ Created | ✅ Created |
| Consolidation | 📓 Manual notebook execution | ⚡ Automatic by Fabric |
| Field Selection | ✅ Granular | ✅ Granular |
| Maintenance | Run notebooks on schedule | **Minimal - automatic** |

**How it works:**
1. Install and configure bc2adls extension in Business Central
2. Set **Storage Type** to **"Open Mirroring"** in BC setup
3. BC exports incremental changes to Fabric Lakehouse (deltas folder)
4. **Fabric automatically detects and processes** delta files using CDC
5. Consolidated data available for analytics and Power BI immediately

### Architecture

![bc2adls Open Mirroring architecture](bc2adls-architecture.svg)

### Security

![bc2adls Open Mirroring security](bc2adls-security.svg)

## Key Features

### Advantages of Open Mirroring Mode

✅ **No Manual Notebook Execution** - Fabric handles CDC processing automatically  
✅ **Same bc2adls Extension** - All the field-level control and features  
✅ **Automatic Consolidation** - Changes processed without scheduling notebooks  
✅ **Granular Field Selection** - Choose exactly which fields to export  
✅ **Incremental Updates** - Only changed data is transferred  
✅ **Deletion Tracking** - Optional tracking of deleted records  
✅ **Simplified Operations** - Less maintenance than notebook scheduling  
✅ **Native Fabric Integration** - Leverages Fabric's built-in CDC capabilities  

### What You Get

- **Same setup as Fabric Notebooks option** (Service Principal, Lakehouse, BC extension)
- **Same export capabilities** (tables, fields, scheduling)
- **Automatic data processing** instead of manual notebook runs
- **Reduced operational overhead** for data teams

## Prerequisites

Before using Open Mirroring mode, ensure you have:

- ✅ **Microsoft Fabric** capacity with Lakehouse capability
- ✅ **Dynamics 365 Business Central** (Online or On-Premises)
- ✅ **Azure Active Directory** with App Registration permissions
- ✅ **Fabric workspace** with Admin or Member role
- ✅ **Business Central admin access** to install extension
- ✅ **bc2adls extension** from the repository

## When to Use Open Mirroring Mode

### ✅ Best For:

- Organizations using **Microsoft Fabric** already
- Teams wanting **automatic CDC processing** without notebook maintenance
- Scenarios requiring **field-level control** (unlike native Fabric mirroring)
- Environments where **scheduled notebook execution** is inconvenient
- Cases needing **granular table and field selection**

### ⚠️ Consider Alternatives If:

- You need **CDM format** → Use [Azure Data Lake option](Azure-Data-Lake-Setup)
- You need **custom transformation logic** in notebooks → Use [Fabric Notebooks option](Microsoft-Fabric-Setup)
- You want **full control over processing** → Use [Fabric Notebooks option](Microsoft-Fabric-Setup)
- You have **Azure Synapse infrastructure** → Use [Azure Data Lake option](Azure-Data-Lake-Setup)

## Setup Overview

The setup is **nearly identical** to the [Microsoft Fabric Setup](Microsoft-Fabric-Setup) guide, with one key difference in the Business Central configuration.

### Quick Setup Steps

1. **[Follow Steps 1-6 from Fabric Setup Guide](Microsoft-Fabric-Setup)** (Service Principal, Lakehouse, Extension installation)

2. **In Business Central Setup Page** (Step 7), configure:
   - **Storage Type**: Select **"Open Mirroring"** (not "Microsoft Fabric")
   - **Workspace**: Your Fabric workspace name or GUID
   - **Lakehouse**: Your lakehouse name or GUID
   - **Landing Zone**: Fabric landing zone path (if required)
   - **Tenant ID, Client ID, Client Secret**: From your App Registration
   - All other settings (Max Payload Size, etc.) work the same

3. **Add Tables and Fields** - Same as other options

4. **Export Schema** - Click "Schema export" action

5. **Run Export** - Click "Export" action or schedule with Job Queue

6. **Fabric Handles the Rest** - No notebook execution needed!

### Key Configuration Difference

**Microsoft Fabric with Notebooks:**
```
Storage Type: Microsoft Fabric
→ Requires manual notebook execution for consolidation
```

**Open Mirroring Mode:**
```
Storage Type: Open Mirroring
→ Fabric automatically processes delta files with CDC
```

### Complete Setup Instructions

For detailed step-by-step instructions, follow the **[Microsoft Fabric Setup Guide](Microsoft-Fabric-Setup)** and simply:
- Choose **"Open Mirroring"** as Storage Type instead of "Microsoft Fabric"
- Skip the notebook execution steps - Fabric handles it automatically!

## Resources

### Official Documentation

- [Microsoft Fabric Lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)
- [Microsoft Fabric CDC Capabilities](https://learn.microsoft.com/en-us/fabric/)
- [bc2adls GitHub Repository](https://github.com/Bertverbeek4PS/bc2adls)

### Related Wiki Pages

- **[Microsoft Fabric Setup](Microsoft-Fabric-Setup)** - Detailed setup guide (use with Open Mirroring storage type)
- **[Configuration Reference](Configuration-Reference)** - All setup page options explained
- **[Execution Guide](Execution-Guide)** - Running exports and monitoring
- **[Scheduling Exports](Scheduling-Exports)** - Automate with Job Queue
- **[FAQs](FAQs)** - Common questions and troubleshooting

### Community

- [bc2adls GitHub Issues](https://github.com/Bertverbeek4PS/bc2adls/issues)
- [Business Central Community](https://community.dynamics.com/forums/thread/?partialUrl=business)
- [Microsoft Fabric Community](https://community.fabric.microsoft.com/)

## Current Capabilities and Considerations

### What Works

✅ **Automatic CDC Processing** - Fabric handles consolidation automatically  
✅ **Granular Field Selection** - Same control as notebook option  
✅ **Incremental Exports** - Only changed data transferred  
✅ **Deletion Tracking** - Track deleted records  
✅ **Multi-Company Support** - Export from multiple companies  
✅ **Scheduled Exports** - Use Job Queue for automation  

### Considerations

⚠️ **Less Control Than Notebooks** - Cannot add custom transformation logic  
⚠️ **Fabric-Specific** - Tied to Microsoft Fabric platform  
⚠️ **No CDM Format** - Use Azure Data Lake option if CDM required  
⚠️ **Fabric Capacity Required** - Need appropriate Fabric licensing  

### When This Mode May Not Be Suitable

- Need to implement **custom business logic** during consolidation → Use Fabric Notebooks
- Require **CDM format** for Power BI or other tools → Use Azure Data Lake
- Want **full control** over transformation process → Use Fabric Notebooks
- Need **complex multi-step transformations** → Use Azure Data Lake with Synapse

## Getting Started

### Quick Start Checklist

- [ ] Review [Microsoft Fabric Setup Guide](Microsoft-Fabric-Setup) prerequisites
- [ ] Create Service Principal with Fabric API permissions
- [ ] Create Fabric workspace and lakehouse
- [ ] Install bc2adls extension in Business Central
- [ ] Configure BC setup with **Storage Type = "Open Mirroring"**
- [ ] Add tables and select fields to export
- [ ] Export schema
- [ ] Run initial export
- [ ] Monitor in BC - Fabric handles consolidation automatically
- [ ] Connect Power BI to consume data
- [ ] Schedule recurring exports with Job Queue

### Detailed Setup Instructions

👉 **Follow the [Microsoft Fabric Setup Guide](Microsoft-Fabric-Setup)** with these adjustments:

1. Complete **Steps 1-6** exactly as described (Service Principal, Lakehouse, Extension)
2. In **Step 7** (Business Central Settings):
   - Set **Storage Type** to **"Open Mirroring"** (instead of "Microsoft Fabric")
   - Configure Workspace, Lakehouse, and authentication
3. **Skip Step 8** (Import Notebooks) - Not needed!
4. **Skip Step 9** (Run Notebooks) - Fabric handles it automatically!
5. Optionally **schedule exports** with Job Queue

### Simplified Operations

**With Fabric Notebooks option:**
1. Export from BC → Delta files created
2. Schedule and run notebook → Consolidates to tables
3. Connect Power BI → Consume data

**With Open Mirroring mode:**
1. Export from BC → Delta files created
2. ✨ **Fabric automatically consolidates** → Tables ready
3. Connect Power BI → Consume data

**Result:** One less operational step to manage!

## Support and Troubleshooting

### For bc2adls Extension Issues

Since this uses the bc2adls extension:
- 🐛 Report issues on [GitHub](https://github.com/Bertverbeek4PS/bc2adls/issues)
- 💬 Join community discussions
- 📖 Check [FAQs](FAQs) and [Configuration Reference](Configuration-Reference)
- ✅ Review [Execution Guide](Execution-Guide) for export operations

### For Fabric Platform Issues

For Fabric Lakehouse and CDC processing:
- ✅ Contact **Microsoft Fabric support**
- ✅ Check **Fabric Community forums**
- ✅ Review **Fabric documentation**
- ✅ Monitor **Fabric service health**

### Common Issues

**Problem:** Data not appearing in lakehouse
- ✅ Verify export ran successfully in BC
- ✅ Check delta files exist in lakehouse "deltas" folder
- ✅ Confirm Fabric CDC is processing (check Fabric monitoring)
- ✅ Review Service Principal permissions

**Problem:** Want to add custom transformations
- ✅ Consider switching to [Fabric Notebooks option](Microsoft-Fabric-Setup) for full control
- ✅ Open Mirroring mode focuses on automated CDC without custom logic

**Problem:** Performance issues
- ✅ Check [Configuration Reference](Configuration-Reference) for performance settings
- ✅ Review Max Payload Size setting
- ✅ Consider field selection optimization

## Decision Matrix

Still unsure which option to choose? Use this decision tree:

```
Do you need custom transformation logic during consolidation?
├─ YES → Use Fabric Notebooks or Azure Data Lake
└─ NO → Continue

Do you need CDM format?
├─ YES → Use Azure Data Lake Setup
└─ NO → Continue

Do you want to avoid managing notebook execution?
├─ YES → ✅ Use Open Mirroring Mode
└─ NO → Use Fabric Notebooks for full control

Already using Azure Synapse?
├─ YES → Consider Azure Data Lake Setup
└─ NO → Continue

Want automated CDC with field-level control?
├─ YES → ✅ Use Open Mirroring Mode
└─ NO → Review requirements again
```

---

## Summary

**Open Mirroring mode** provides the best of both worlds:
- ✅ **Same bc2adls extension capabilities** (field selection, deletion tracking, scheduling)
- ✅ **Automatic CDC processing** by Microsoft Fabric (no notebook management)
- ✅ **Reduced operational overhead** compared to manual notebook execution
- ✅ **Same setup as Fabric Notebooks** - just choose different Storage Type

**Perfect for:** Teams wanting automated data consolidation without managing notebook execution, while maintaining granular control over exported fields.

**Consider alternatives if:** You need custom transformation logic (use Fabric Notebooks) or CDM format (use Azure Data Lake).

---

**Next:** [Execution Guide](Execution-Guide) | [Azure Data Lake Setup](Azure-Data-Lake-Setup) | [Microsoft Fabric Setup](Microsoft-Fabric-Setup) | [Back to Home](Home)
