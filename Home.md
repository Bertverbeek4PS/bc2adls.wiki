![](https://github.com/Bertverbeek4PS/bc2adls/blob/main/.assets/bc2adls_banner.png)

# BC2ADLS - Business Central to Azure Data Lake Storage

Welcome to the **bc2adls** documentation! This tool enables you to export incremental data from [Dynamics 365 Business Central](https://dynamics.microsoft.com/en-us/business-central/overview/) to Microsoft Fabric or Azure Data Lake Storage.

## � Get it from the Marketplace

The bc2adls extension is available as a **free app** on the Microsoft Marketplace (AppSource). You can install it directly into your Business Central environment:

**[📥 Download bc2adls from Microsoft Marketplace](https://marketplace.microsoft.com/nl-nl/product/PUBID.bc2adls01%7CAID.bc2adls%7CPAPPID.7a4530b3-2449-40ad-9779-97f4663ce51f?tab=Overview)**

> Alternatively, the extension is also available as a PTE (Per-Tenant Extension) from the [GitHub Releases](https://github.com/Bertverbeek4PS/bc2adls/releases) page. See **[PTE App vs AppSource App](PTE-vs-AppSource)** for a detailed comparison of the differences between the two versions (mainly object number changes).

## �📋 Table of Contents

- [Get it from the Marketplace](#-get-it-from-the-marketplace)
- [Introduction](#introduction)
- [Export Options](#export-options)
- [Getting Started](#getting-started)
- [Documentation Pages](#documentation-pages)
- [Resources](#resources)

## Introduction

The **bc2adls** tool provides a powerful solution for exporting Business Central data to external storage platforms. It supports incremental data exports, ensuring that only changed data is transferred, which optimizes performance and reduces costs.

## Export Options

bc2adls supports **three different export options**, each designed for specific use cases:

### 1. 🗄️ Azure Data Lake Storage (ADLS Gen2)

Export data to Azure Data Lake Storage Gen2 with full CDM (Common Data Model) support and Azure Synapse Analytics integration.

**Best for:**
- Organizations already using Azure infrastructure
- Advanced data transformation with Azure Synapse pipelines
- Integration with multiple Azure services
- CDM format requirements for Power BI consumption

**Key Components:**
- Business Central extension (`businessCentral/app`)
- Azure Synapse pipelines (`synapse/`)
- CDM manifest support (CSV and Parquet formats)

**[📖 Read the Azure Data Lake Setup Guide](Azure-Data-Lake-Setup)**

---

### 2. 📊 Microsoft Fabric with Notebooks

Export data directly to Microsoft Fabric Lakehouse and use notebooks to process delta files into Delta Parquet tables.

**Best for:**
- Organizations using Microsoft Fabric
- Direct integration with Power BI and Fabric ecosystem
- Simplified setup without Azure Synapse
- Modern lakehouse architecture

**Key Components:**
- Business Central extension (`businessCentral/app`)
- Fabric notebooks for data consolidation (`fabric/`)
- Delta Parquet table format

**[📖 Read the Microsoft Fabric Setup Guide](Microsoft-Fabric-Setup)**

---

### 3. 🔄 Microsoft Fabric - Open Mirroring

Use the native Fabric mirroring capability to replicate Business Central data continuously.

**Best for:**
- Near real-time data replication
- Minimal configuration requirements
- Fully managed solution by Microsoft Fabric
- Organizations wanting the simplest setup

**Key Features:**
- Native Fabric integration
- Automatic continuous replication
- No notebook required

**[📖 Read the Fabric Open Mirroring Guide](Microsoft-Fabric-Open-Mirroring)**

---

## Getting Started

### Quick Start Guide

1. **Choose your export option** based on your infrastructure and requirements
2. **Install the Business Central extension** from the `releases`
3. **Configure Azure/Fabric resources** according to your chosen option
4. **Set up authentication** using Service Principal
5. **Configure export settings** in Business Central
6. **Schedule exports** using Job Queue entries
7. **Set up data consolidation** (for ADLS or Fabric with notebooks)

### Prerequisites

- Dynamics 365 Business Central (Online or On-Premises)
- Azure subscription (for ADLS and Fabric options)
- Appropriate permissions in Business Central and Azure/Fabric

## Documentation Pages

### Setup and Configuration
- **[Configuration Reference](Configuration-Reference)** - Complete reference for all setup page options and fields
- **[Azure Data Lake Setup](Azure-Data-Lake-Setup)** - Complete setup guide for ADLS Gen2 export
- **[Microsoft Fabric Setup](Microsoft-Fabric-Setup)** - Setup guide for Fabric Lakehouse with notebooks
- **[Microsoft Fabric Open Mirroring](Microsoft-Fabric-Open-Mirroring)** - Guide for using native Fabric mirroring
- **[Power Automate Integration](Power-Automate-Integration)** - Set up automated pipeline triggering

### Operations
- **[Execution Guide](Execution-Guide)** - How to run exports and consolidate data
- **[Multi-Company Export](Multi-Company-Export)** - Export data from multiple companies from a single page
- **[Scheduling Exports](Scheduling-Exports)** - Configure automated recurring exports

### Advanced Topics
- **[Shared Metadata Tables](Shared-Metadata-Tables)** - Use Spark tables with Azure Synapse
- **[CDM Format Options](CDM-Format-Options)** - Understanding CSV vs Parquet formats
- **[Performance Optimization](Performance-Optimization)** - Tips for large data volumes

### Reference
- **[PTE App vs AppSource App](PTE-vs-AppSource)** - Differences between the PTE and Marketplace versions (object number mapping)
- **[FAQs](FAQs)** - Frequently asked questions and troubleshooting
- **[Changelog](Changelog)** - Release notes and version history
- **[Permission Sets](Permission-Sets)** - Understanding BC permissions for bc2adls

## Resources

### Video Resources
- [Jan 2022 - Webinar introducing bc2adls](https://www.microsoft.com/en-us/videoplayer/embed/RWSHHG)
- [Apr 2022 - Areopa Webinar bc2adls](https://www.youtube.com/watch?v=Fjz9LgviV2Q)
- [Mar 2023 - Enhancements to bc2adls - CloudChampion](https://www.cloudchampion.dk/c/dynamics-365-business-central-azure-data-lake/)
- [Jan 2024 - Areopa Webinar MS Fabric](https://www.youtube.com/watch?v=sXZkrFtN5oc)

### Community and Support
- [GitHub Repository](https://github.com/Bertverbeek4PS/bc2adls)
- [Report Issues](https://github.com/Bertverbeek4PS/bc2adls/issues)
- [Contributing Guidelines](https://github.com/Bertverbeek4PS/bc2adls/blob/main/CODE_OF_CONDUCT.md)

---

## Next Steps

1. Choose your best option (Fabric is the newest architecture)
2. Follow the appropriate setup guide
3. Install and configure the Business Central extension
4. Test with a few tables before full deployment
5. Join the community and share your experience!

---

*This project is maintained by the community. Special thanks to the original creators [Soumya Dutta](https://www.linkedin.com/in/soumya-dutta-07813a5/) and [Henri Schulte](https://www.linkedin.com/in/henrischulte/).*