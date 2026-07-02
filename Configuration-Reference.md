# Configuration Reference

This page provides a complete reference for all configuration options in the **Export to Azure Data Lake Storage** setup page (Page 82560) and the tables configuration grid.

## 📋 Table of Contents

- [Setup Page Overview](#setup-page-overview)
- [Account Settings](#account-settings)
- [Storage Configuration](#storage-configuration)
- [Authentication Settings](#authentication-settings)
- [Execution Settings](#execution-settings)
- [Table Configuration](#table-configuration)
- [Actions Reference](#actions-reference)
- [Related Navigation](#related-navigation)

## Setup Page Overview

The main setup page is accessed by searching for **Export to Azure Data Lake Storage** in Business Central. This single page controls all aspects of the bc2adls export configuration.

**Page Location:** Search for "Export to Azure Data Lake Storage" or "ADLSE Setup"

The page is divided into two main sections:
1. **Setup card** - Global configuration settings
2. **Tables grid** - Individual table configuration

---

## Account Settings

### Storage Type

**Field:** Storage Type  
**Type:** Option  
**Options:** Azure Data Lake | Microsoft Fabric | Open Mirroring

Determines which export option to use. This field controls which other fields are visible and editable.

| Option | Description | When to Use |
|--------|-------------|-------------|
| **Azure Data Lake** | Export to Azure Data Lake Storage Gen2 with Synapse pipelines | Complex ETL, CDM format required, Azure infrastructure |
| **Microsoft Fabric** | Export to Fabric Lakehouse with notebooks | Modern lakehouse, simpler than Synapse, Fabric ecosystem |
| **Open Mirroring** | Use native Fabric mirroring (no BC extension logic) | Simplest setup, fully managed, table-level only |

**Impact:** 
- Changes which fields are visible/editable
- Determines export destination and processing logic

📖 [Compare export options](Home#comparison-which-option-should-i-choose)

### Tenant ID

**Field:** Tenant ID  
**Type:** Text (GUID)  
**Required:** Yes

The Azure Active Directory tenant ID where your App Registration and storage resources are located.

**How to find:**
1. Azure Portal > Azure Active Directory > Overview
2. Copy the "Tenant ID" value

**Important:** App Registration, storage account, and BC must all be in the same tenant.

---

## Storage Configuration

### Azure Data Lake Settings

These fields are only **visible and editable** when **Storage Type = Azure Data Lake**.

#### Container

**Field:** Container  
**Type:** Text[50]  
**Required:** Yes (for Azure Data Lake)

The name of the container in your Azure Data Lake Storage Gen2 account where data will be exported.

**Requirements:**
- Must follow [Azure container naming rules](https://docs.microsoft.com/en-us/rest/api/storageservices/Naming-and-Referencing-Containers--Blobs--and-Metadata)
- 3-63 characters
- Lowercase letters, numbers, and hyphens only
- Must start with letter or number

**Example:** `businesscentral`, `bc-production`, `bc-data`

**Best Practice:** Use different containers for different BC environments (production, sandbox, etc.)

#### Account Name

**Field:** Account Name  
**Type:** Text[50]  
**Required:** Yes (for Azure Data Lake)

The name of your Azure Data Lake Storage Gen2 account.

**How to find:**
1. Azure Portal > Storage accounts
2. Copy the storage account name

**Example:** `bc2adlsstorage`, `mycompanydatalake`

### Microsoft Fabric Settings

These fields are **visible** when **Storage Type = Microsoft Fabric or Open Mirroring**.

#### Workspace

**Field:** Workspace  
**Type:** Text[250]  
**Required:** Yes (for Fabric/Mirroring)  
**Editable:** Not editable for Open Mirroring

The name or GUID of your Microsoft Fabric workspace.

**Requirements:**
- Cannot contain spaces
- Case-sensitive
- Alternatively, use workspace GUID from URL

**How to find:**
- Name: Visible in Fabric portal workspace list
- GUID: From Fabric workspace URL: `https://app.fabric.microsoft.com/groups/{GUID}/...`

**Example:** `ProductionWorkspace` or `12345678-1234-1234-1234-123456789abc`

#### Lakehouse

**Field:** Lakehouse  
**Type:** Text[250]  
**Required:** Yes (for Fabric)  
**Editable:** Not editable for Open Mirroring

The name or GUID of your lakehouse within the workspace.

**Requirements:**
- Same naming restrictions as workspace
- Must exist in the specified workspace

**How to find:**
- Name: Visible in Fabric workspace
- GUID: From Fabric lakehouse URL

**Example:** `BusinessCentralData` or `87654321-4321-4321-4321-cba987654321`

#### Landing Zone

**Field:** Landing Zone  
**Type:** Text[250]  
**Required:** Yes (for Open Mirroring only)  
**Editable:** Only for Open Mirroring

The landing zone path for Fabric Open Mirroring.

**Note:** This field is specific to the Open Mirroring export option.

---

## Authentication Settings

### Client ID

**Field:** Client ID  
**Type:** Text (GUID)  
**Extended Data Type:** Masked  
**Required:** Yes

The Application (Client) ID from your Azure App Registration.

**How to find:**
1. Azure Portal > Azure Active Directory > App registrations
2. Select your app registration
3. Copy the "Application (client) ID"

**Security:**
- Value is masked in the UI (shows "ID not shown" after being set)
- Stored securely in isolated storage
- Only administrators should have access

**When to update:** When rotating credentials or changing app registration

### Client Secret

**Field:** Client secret  
**Type:** Text (Encrypted)  
**Extended Data Type:** Masked  
**Required:** Yes

The client secret (password) for your Azure App Registration.

**How to create:**
1. Azure Portal > Azure Active Directory > App registrations
2. Select your app > Certificates & secrets
3. New client secret
4. Copy the value immediately (it won't be shown again)

**Security:**
- Value is masked in UI (shows "Secret not shown" after being set)
- Stored encrypted
- **Critical:** Never share this value

**Important:** Client secrets expire. Set a reminder to rotate before expiration.

---

## Execution Settings

### Max Payload Size (MiBs)

**Field:** MaxPayloadSizeMiB  
**Type:** Integer  
**Default:** 4  
**Range:** 1-100 (typically)  
**Editable:** For Azure Data Lake and Open Mirroring only

Controls the size of individual data chunks uploaded to the data lake in one API call.

**How it works:**
- Data is split into blocks of this size
- Each block is uploaded separately
- Blocks are then committed to create the file

**Considerations:**

| Value | Pros | Cons | When to Use |
|-------|------|------|-------------|
| **Smaller (1-2)** | Less memory usage, fewer timeouts | More API calls, slower overall | Timeout issues, resource constraints |
| **Default (4)** | Good balance | - | Most scenarios |
| **Larger (8-16)** | Fewer API calls, faster | More memory, risk of timeouts | Fast network, powerful BC server |

**Troubleshooting:**
- If seeing timeout errors, reduce this value
- If exports are slow, consider increasing (if no timeouts occur)

📖 [Performance troubleshooting](FAQs#my-export-job-is-timing-out-what-should-i-do)

### CDM Data Format

**Field:** DataFormat  
**Type:** Option  
**Options:** CSV | Parquet  
**Default:** Parquet (recommended)  
**Editable:** Azure Data Lake only

Format for consolidated data in the `data` folder.

| Format | Pros | Cons | Best For |
|--------|------|------|----------|
| **Parquet** | Better compression, handles special characters, faster queries, columnar storage | Requires Spark for some operations | **Recommended** for most scenarios |
| **CSV** | Human-readable, universal compatibility, simple | Larger files, special character issues, row-based | Legacy systems, simple analysis |

**Important Notes:**
- The `deltas` folder always uses CSV format
- The `data` folder uses the selected format after consolidation
- **Shared metadata tables require Parquet format**
- Cannot be changed after initial export (requires reset)

**Recommendation:** Use **Parquet** unless you have specific CSV requirements.

### Skip Timestamp Sorting On Recs

**Field:** "Skip Timestamp Sorting On Recs"  
**Type:** Boolean  
**Default:** No  
**Editable:** Only when no export is in progress

Disables sorting records by row version before export.

**Normal behavior (disabled):**
- Records are sorted by row version (timestamp)
- Ensures incremental exports are consistent
- Next export continues from last exported row version

**When enabled:**
- Records exported in natural order (faster query)
- Avoids query timeouts on large tables
- ⚠️ May cause duplicate exports on subsequent runs

**When to use:**
- ✅ Initial export of very large tables (millions of records)
- ✅ Experiencing query timeout errors
- ✅ Temporary measure only

**Important:**
- ⚠️ Disable after initial export completes
- ⚠️ May reduce performance on subsequent runs
- ⚠️ Use cautiously and only for specific tables

📖 [Timeout troubleshooting](FAQs#my-export-job-is-timing-out-what-should-i-do)

### Delayed Export

**Field:** "Delayed Export"  
**Type:** Integer (seconds)  
**Default:** 0  
**Range:** 0-3600  
**Editable:** Only when no export is in progress

Adds a delay (in seconds) before changes are exported to prevent exporting mid-transaction data.

**How it works:**
- New/modified/deleted records are tracked
- Export waits this many seconds before including them
- Ensures transaction has completed (or rolled back)

**Use cases:**

| Delay | Scenario |
|-------|----------|
| **0** | Default - no delay, immediate export |
| **300** (5 min) | Conservative - handles most transaction scenarios |
| **600** (10 min) | Long-running batch processes |
| **1800** (30 min) | Very large transactions, overnight jobs |

**When to use:**
- Prevent exporting partial transactions
- Avoid exporting data that might be rolled back
- Handle long-running business processes

**Recommendation:** Set to the duration of your longest expected transaction.

### Emit Telemetry

**Field:** "Emit telemetry"  
**Type:** Boolean  
**Default:** Yes

Controls whether operational telemetry is sent to Application Insights.

**When enabled:**
- Export operations logged
- Performance metrics tracked
- Errors and warnings captured
- Sent to publisher's Application Insights account

**When to disable:**
- Privacy concerns
- Want to reduce external calls
- Not using telemetry for monitoring

**Note:** This is operational telemetry for bc2adls extension, not your business data.

📖 [More about BC telemetry](https://docs.microsoft.com/en-us/dynamics365/business-central/dev-itpro/administration/telemetry-overview)

### Translations

**Field:** Translations  
**Type:** Text[250]  
**Format:** Semicolon-separated language codes

Languages for which to export enum value translations.

**How to configure:**
1. Click the assist edit button (...)
2. Select languages from the list
3. Languages are saved as semicolon-separated codes

**Example:** `ENU;NLD;DEU` (English, Dutch, German)

**How it works:**
- Enum fields can have different text values per language
- Selected languages are exported alongside enum integers
- Allows multi-language reporting

**Refreshing translations:**
1. Navigate > Enum translations
2. Click Refresh to update translations after adding languages

**Use case:** Multi-country reporting where enum values need to be displayed in local languages.

### Export Enum as Integer

**Field:** "Export Enum as Integer"  
**Type:** Boolean  
**Default:** No

Controls whether enum fields are exported as integers or text values.

| Setting | Export Format | Example | Best For |
|---------|--------------|---------|----------|
| **No** (default) | Text values | "Posted", "Open" | Readability, reporting |
| **Yes** | Integer values | 0, 1, 2 | Data processing, integrations |

**Considerations:**
- Text values are more readable in reports
- Integer values are better for programmatic processing
- Cannot mix - applies to all enum fields

### Use Field Captions

**Field:** "Use Field Captions"  
**Type:** Boolean  
**Default:** No

Controls whether to use field captions as column names instead of field names.

| Setting | Column Name | Example |
|---------|-------------|---------|
| **No** | Field name | `Sell_to_Customer_No_` |
| **Yes** | Field caption | `Sell-to Customer No.` |

**Considerations:**
- Captions are more readable
- Field names are more consistent for coding
- Captions may contain special characters

### Use Table Captions

**Field:** "Use Table Captions"  
**Type:** Boolean  
**Default:** No

Controls whether to use table captions as entity names instead of table names.

| Setting | Entity Name | Example |
|---------|-------------|---------|
| **No** | Table name | `Sales_Header` |
| **Yes** | Table caption | `Sales Order` |

**Considerations:**
- Captions are more user-friendly
- Table names are more consistent
- Affects folder and file naming

### Use IDs for Duplicates Only

**Field:** "Use IDs for Duplicates Only"  
**Type:** Boolean  
**Default:** No

Controls when table IDs are appended to entity names.

| Setting | Naming Convention | Example |
|---------|------------------|---------|
| **No** | Always append ID | `Customer-18`, `Sales_Header-36` |
| **Yes** | Only for duplicates | `Customer`, `Sales_Header-36` (if duplicate name exists) |

**Use case:** Cleaner naming when table captions are unique.

### Delete Table

**Field:** "Delete Table"  
**Type:** Boolean  
**Default:** No  
**Editable:** Not for Open Mirroring

Controls whether deleted records are tracked and exported.

**When enabled:**
- Record deletions are tracked
- Deleted record information exported to data lake
- Allows downstream systems to sync deletions

**When disabled:**
- Deletions not tracked
- Only creates and updates are exported

**Note:** Requires "ADLSE - Track Delete" permission set for users deleting records in older bc2adls versions. If you are using the appsource this is not required anymore. But also the newer version of the PTE.

### Delivered DateTime

**Field:** "Delivered DateTime"  
**Type:** Boolean  
**Default:** No

Adds a timestamp column to exported CSV files indicating when the export occurred.

**When enabled:**
- Extra column added: Export timestamp
- Helps track when data was exported
- Useful for audit and troubleshooting

**When disabled:**
- No timestamp column
- Cleaner export files

### Export Company Database Tables

**Field:** "Export Company Database Tables"  
**Type:** Text[30] (Company name)  
**Lookup:** Yes

Specifies which company should export tables where `DataPerCompany = false`.

**Why this matters:**
- Some BC tables are shared across all companies
- Without this setting, each company would export the same data
- Creates duplicates and wastes resources

**How to configure:**
1. Click lookup to select a company
2. Only that company will export non-company-specific tables
3. All companies still export company-specific tables

**Best practice:** Select your main/primary company.

**Example tables affected:**
- Configuration tables
- Global setup tables
- Shared dimension values

---

## Table Configuration

The tables grid at the bottom of the setup page shows all tables configured for export.

### Table Grid Columns

#### Table

**Column:** Table Caption  
**Type:** Text (Read-only)

Display name of the Business Central table.

**Format:** 
- Normal: Table caption (e.g., "Customer")
- If table deleted: "Table{ID}" (e.g., "Table18")

#### Enabled

**Column:** Enabled  
**Type:** Boolean

Controls whether this table is included in exports.

**When to disable:**
- Temporarily pause export of a table
- Table no longer needed
- Troubleshooting specific table issues

**Note:** Disabled tables remain configured but are skipped during export.

#### # Fields Selected

**Column:** Fields Chosen  
**Type:** Integer (Read-only, drilldown)

Number of fields configured for export from this table.

**Actions:**
- Click the number to open field selection
- Shows which fields will be exported
- Must select at least one field

**Warning:** Exporting all fields can impact performance. Select only necessary fields.

#### Entity Name

**Column:** Entity Name  
**Type:** Text (Read-only)

The name of the entity/folder on the data lake for this table.

**Format:** `{TableName}-{TableID}`
**Example:** `Customer-18`, `Sales_Header-36`

**Rules:**
- All lowercase
- Underscores replace spaces
- Non-alphanumeric characters removed
- Always ends with table ID

#### Last Exported State

**Column:** Last Run State  
**Type:** Enum (Read-only)

Status of the most recent export for this table in the current company.

| State | Icon | Meaning |
|-------|------|---------|
| **Success** | ✅ | Export completed successfully |
| **Failed** | ❌ | Export encountered an error |
| **In Process** | ⏳ | Currently exporting |
| *Blank* | - | Not yet exported |

**Troubleshooting:** If Failed, check the "Last error" column for details.

#### Last Started At

**Column:** Last Started  
**Type:** DateTime (Read-only)

Timestamp when the last export of this table began in the current company.

**Use cases:**
- Verify scheduled exports are running
- Track export frequency
- Identify stale data

#### Export File Number

**Column:** Export File Number  
**Type:** Integer (Read-only)

Sequential number of the last delta file exported for this table.

**How it works:**
- Increments with each export
- Used in delta file naming
- Helps track export history

**Example:** File `Customer-18-00001.csv`, `Customer-18-00002.csv`, etc.

#### Last Heartbeat

**Column:** Last Heartbeat  
**Type:** DateTime (Read-only)

Timestamp of the last "heartbeat" signal from an active export session.

**Purpose:**
- Indicates export is still running
- Updated periodically during export
- Helps detect stuck exports

**If empty:** No active export session for this table.

#### Active Session ID

**Column:** Active Session ID  
**Type:** Integer (Read-only)

The Business Central session ID currently exporting this table, if any.

**Use cases:**
- Identify which session is exporting
- Troubleshoot specific export sessions
- Stop specific session if needed

**If 0/blank:** No active export for this table.

#### Last Error

**Column:** Last Error  
**Type:** Text[2048] (Read-only)

Error message from the most recent failed export, if any.

**Common errors:**
- Authentication failures
- Network connectivity issues
- Permission problems
- Data validation errors

**Troubleshooting:** 
1. Read the error message
2. Check [FAQs](FAQs#troubleshooting) for solutions
3. Fix the underlying issue
4. Re-run export

#### Export Category

**Column:** Export Category  
**Type:** Text[50]

Optional category for grouping tables with similar export frequencies.

**Use cases:**
- Schedule different table groups at different times
- Export high-change tables hourly
- Export static tables daily/weekly

**Examples:** "Hourly", "Daily", "Weekly", "Master", "Transactional"

**Configuration:** See [Scheduling by category](Scheduling-Exports#advanced-scheduling-by-category-or-table)

#### Initial Load Start Date

**Column:** Initial Load Start Date  
**Type:** Date

Optional filter to limit the initial export to records created/modified after this date.

**Use cases:**
- Exclude historical data not needed for reporting
- Reduce initial export size
- Start fresh from a specific point in time

**Important:** 
- Only affects initial/full export
- Incremental exports include all changes after that point
- Based on `SystemModifiedAt` or similar fields

---

## Actions Reference

### Export Actions

#### Export

**Action:** Export  
**Image:** ▶️ Start  
**Enabled:** Only when no export is in progress

Starts the export process immediately for all enabled tables in the current company.

**What it does:**
1. Spawns separate sessions for each table
2. Exports run in parallel
3. Only incremental changes exported
4. Status updated in table grid

**After clicking:**
- Table status changes to "In Process"
- Monitor progress in the table grid
- Export completes when all tables show non-"In Process" status

📖 [Running exports](Execution-Guide#exporting-data-from-business-central)

#### Stop Export

**Action:** Stop export  
**Image:** ⏹️ Stop

Attempts to stop all active export sessions, including those in other companies.

**What it does:**
- Signals all export sessions to stop
- May take time for sessions to respond
- Safe to use - doesn't corrupt data

**When to use:**
- Need to stop exports urgently
- Configuration changes required
- Troubleshooting issues

#### Schema Export

**Action:** Schema export  
**Image:** ▶️ Start

Exports the table and field schema to the data lake without exporting data.

**What it does:**
- Creates CDM manifest files
- Defines table structure
- Establishes entity metadata

**When to use:**
- **Before first data export** (required)
- After adding new tables
- After changing field selection
- When setting up new companies

**Important:** Must be run before exporting data for the first time.

#### Clear Schema Export Date

**Action:** Clear schema export date  
**Image:** 🗑️ Clear Log

Clears the "schema exported on" timestamp, allowing schema to be re-exported.

**When to use:**
- Need to change field selection after schema export
- Modifying table configuration
- Fixing schema issues

**Warning:** Changing schema after data export can cause compatibility issues. Consider resetting tables instead.

#### Schedule Export

**Action:** Schedule export  
**Image:** 📅 Timesheet

Creates a Job Queue Entry to run exports automatically on a schedule.

**What it does:**
1. Creates new Job Queue Entry
2. Pre-configured to run ADLSE Execution codeunit
3. Opens Job Queue Entry for configuration

**Configuration needed:**
- Set recurring schedule
- Choose days and times
- Set frequency (e.g., hourly)
- Specify company if needed

📖 [Complete scheduling guide](Scheduling-Exports)

### Maintenance Actions

#### Clear Tracked Deleted Records

**Action:** Clear tracked deleted records  
**Image:** 🗑️ Clear Log  
**Enabled:** Only when tracked records exist

Removes exported deletion records from the tracking table.

**What it does:**
- Cleans up "ADLSE Deleted Record" table
- Removes records already exported
- Frees up database space

**When to use:**
- Periodically to prevent table growth
- After confirming deletions exported successfully

**Alternative:** Schedule via Job Queue Entry for automatic cleanup.

#### Clear Execution Log

**Action:** Clear execution log  
**Image:** 📜 History  
**Enabled:** Only when old logs exist

Removes historical export execution records.

**What it does:**
- Deletes entries from "ADLSE Run" table
- Keeps recent history (configurable)
- Frees up space

**When to use:**
- Periodically (monthly/quarterly)
- When execution log table becomes large

**Note:** Export functionality not affected - only historical logs removed.

#### Fix Incorrect Data

**Action:** Fix incorrect data  
**Image:** ⚠️ Error

Repairs configuration issues with tables and fields that no longer exist.

**What it does:**
- Identifies tables that have been deleted from BC
- Identifies fields that no longer exist
- Allows cleanup of orphaned configuration

**When to use:**
- After BC upgrade removes tables/fields
- Cannot disable tables normally
- Configuration appears corrupted

### Table Actions

Available in the tables grid action menu:

#### Add

**Action:** Add  
**Image:** ➕ New  
**Enabled:** Only when no export in progress

Adds a new table to the export configuration.

**Process:**
1. Click Add
2. Select table from lookup
3. Table added with no fields selected
4. Use "Choose fields" to select fields

#### Delete

**Action:** Delete  
**Image:** 🗑️ Delete  
**Enabled:** Only when no export in progress

Removes a table from the export configuration.

**What it does:**
- Removes table from configuration
- Deletes field selections
- Removes from export process

**Important:** Does not delete data already exported to the data lake.

#### Choose Fields

**Action:** Choose fields  
**Image:** ☑️ Select Entries  
**Enabled:** Only when no export in progress

Opens field selection page for the selected table.

**What it does:**
1. Shows all available fields for the table
2. Check fields to include in export
3. Unchecked fields are excluded

**Important:**
- Cannot export BLOB, Flow, or Filter fields
- Only Public access fields available
- Be selective - fewer fields = better performance

**Warning:** If data already exported, changing fields alters schema. Consider resetting table first.

#### Reset

**Action:** Reset  
**Image:** 🔄 Reset Status  
**Enabled:** Only when no export in progress

Resets selected tables to re-export all data.

**Options:**
1. **Current Company** - Reset only for current company
2. **All Companies** - Reset for all companies

**What it does:**
- Clears last timestamp
- Next export includes all records
- Useful after schema changes or data fixes

**When to use:**
- Changed field selection
- Data quality issues detected
- Want to re-export everything

**Warning:** Next export will be large. Consider scheduling during off-hours.

#### Execution Logs

**Action:** Execution logs  
**Image:** 📜 Log

Opens the execution history for the selected table in the current company.

**What it shows:**
- All export runs for this table
- Status, start time, duration
- Error messages
- Records exported

**Use cases:**
- Troubleshoot failed exports
- Monitor export performance
- Audit export history

#### Import / Export

**Action:** Import / Export  
**Image:** ⬇️ Import / ⬆️ Export

Import or export table and field configuration as XML.

**Use cases:**
- **Export:** Backup configuration, deploy to other environments
- **Import:** Restore configuration, deploy from other environments

**Format:** XML file with table and field selections

**Best practice:** Export configuration after completing setup as a backup.

#### Assign Export Category

**Action:** Assign Export Category  
**Image:** ✅ Apply

Assigns a category to multiple selected tables at once.

**Process:**
1. Select multiple tables (Ctrl+Click)
2. Click "Assign Export Category"
3. Choose or enter category
4. Category applied to all selected tables

**Use case:** Quickly categorize many tables for scheduling.

#### Stop Export Session

**Action:** Stop Export Session  
**Image:** ⏹️ Stop

Stops the active export session for the selected table in the current company only.

**What it does:**
- Stops specific table export
- Other table exports continue
- More targeted than "Stop export" action

**When to use:**
- One table is stuck or causing issues
- Don't want to stop all exports

---

## Related Navigation

Actions under the Navigation menu open related pages:

### Enum Translations

**Page:** ADLSE Enum Translations

Shows and manages translations for enum values in selected languages.

**Use case:** View/refresh enum translations after adding languages to "Translations" field.

### Deleted Tables Not To Sync

**Page:** Deleted Tables Not To Sync

Lists tables that should NOT track deletions, even if "Delete Table" is enabled.

**Use case:** Exclude specific tables from deletion tracking (e.g., temporary tables).

### Job Queue

**Action:** Job Queue

Opens Job Queue Entries filtered to bc2adls-related jobs.

**Filter:** Shows entries for:
- ADLSE Execution codeunit
- ADLSE Schedule Task Assignment report

**Use case:** Manage scheduled export jobs quickly.

### Export Category

**Action:** Export Category  
**Page:** ADLSE Export Categories

Manages the list of available export categories.

**Use cases:**
- Create new categories
- Rename categories
- Delete unused categories

---

## Configuration Workflow

### First-Time Setup

1. **Set Storage Type** → Choose export option
2. **Configure authentication** → Tenant ID, Client ID, Client Secret
3. **Set storage location** → Container/Account (ADLS) or Workspace/Lakehouse (Fabric)
4. **Configure execution settings** → Data format, payload size, etc.
5. **Add tables** → Use "Add" action in table grid
6. **Select fields** → Use "Choose fields" for each table
7. **Export schema** → Click "Schema export" action
8. **Test export** → Click "Export" action
9. **Schedule** → Click "Schedule export" if needed

📖 [Complete setup guides by option](Home#documentation-pages)

### Regular Maintenance

- **Monitor exports** → Check table grid for failures
- **Clear logs** → Monthly: Clear execution log and tracked deletions
- **Update credentials** → When secrets expire
- **Review field selections** → Quarterly: Remove unused fields
- **Check categories** → Ensure scheduling still appropriate

---

## Best Practices

### Security

✅ **Protect credentials** → Never share Client ID or Secret  
✅ **Limit access** → Only administrators should access this page  
✅ **Rotate secrets** → Set calendar reminders for expiration  
✅ **Use separate app registrations** → Different environments

### Performance

✅ **Select fields judiciously** → Only export what you need  
✅ **Use categories** → Schedule by update frequency  
✅ **Enable read-only replica** → BC 21+ feature  
✅ **Monitor payload size** → Adjust if timeout issues

### Data Quality

✅ **Test thoroughly** → Validate exports before scheduling  
✅ **Monitor errors** → Check "Last error" column regularly  
✅ **Reset after schema changes** → Prevent data inconsistencies  
✅ **Export schema first** → Before data export

### Operational

✅ **Document configuration** → Export table/field config as backup  
✅ **Schedule wisely** → Off-peak hours for large tables  
✅ **Use different containers** → Separate environments  
✅ **Regular cleanup** → Clear logs and tracked deletions

---

## Troubleshooting

### Cannot Change Settings

**Problem:** Fields are greyed out

**Solution:**
- Ensure no export is in progress (check Active Session ID)
- Some fields only editable for certain Storage Types

### Export Failing

**Problem:** Table shows "Failed" status

**Solution:**
1. Check "Last error" column for error message
2. Verify authentication credentials haven't expired
3. Check network connectivity to Azure/Fabric
4. Review [FAQs troubleshooting section](FAQs#troubleshooting)

### Schema Export Issues

**Problem:** Cannot export schema

**Solution:**
- Ensure at least one field selected for each table
- Verify authentication is correct
- Check storage location is accessible

### Timeout Errors

**Problem:** Exports timing out

**Solution:**
- Enable "Skip Timestamp Sorting On Recs"
- Reduce "Max Payload Size"
- Reduce number of fields exported
- See [timeout troubleshooting](FAQs#my-export-job-is-timing-out-what-should-i-do)

---

## Summary

The **Export to Azure Data Lake Storage** setup page provides comprehensive control over bc2adls configuration:

- **Account settings** - Storage type, tenant, authentication
- **Storage configuration** - Container/workspace/lakehouse details
- **Execution settings** - Format, payload size, performance options
- **Table configuration** - Per-table settings and monitoring
- **Actions** - Export, schedule, maintain
- **Navigation** - Related pages and tools

**Key Points:**
- All configuration in one place
- Settings adapt based on Storage Type
- Real-time export monitoring
- Comprehensive troubleshooting information

---

**Related Pages:**
- [Azure Data Lake Setup](Azure-Data-Lake-Setup) - Complete setup for ADLS
- [Microsoft Fabric Setup](Microsoft-Fabric-Setup) - Complete setup for Fabric
- [Execution Guide](Execution-Guide) - Running exports
- [Scheduling Exports](Scheduling-Exports) - Automate exports
- [FAQs](FAQs) - Common questions
- [Back to Home](Home)
