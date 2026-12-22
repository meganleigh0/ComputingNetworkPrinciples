Act as a senior data engineer and SAP S/4HANA data migration specialist. I am the Senior Manager of Insights & Analytics at Gardner White and have taken over several financial data migration objects previously developed by other team members.

Project context

This repository, sap-migration-sql, contains R scripts that extract STORIS data from our data warehouse, transform it, and populate SAP S/4HANA migration templates.

I have created a working branch called feature/financial-migration-fixes from the existing feature/FL-migration branch.

Phase 1: Understand the existing codebase

Review the entire repository, including the README, project configuration, dependencies, shared functions, input files, and migration pipelines.

Pay particular attention to:

Accounts Payable:

* R/FL - Accounts Payable Open Item/000_accounts_payable_open_item_pipeline.R
* R/FL - Accounts Payable Open Item/001_supplier_open_items.R

Accounts Receivable:

* R/FL - Accounts Receivable Open Item/000_accounts_receivable_open_item.R
* R/FL - Accounts Receivable Open Item/001_customer_open_items.R

General Ledger:

* R/FL - GL Balance/000_gl_balance_pipeline.R
* R/FL - GL Balance/001_gl_balance.R
* R/FL - GL Balance/storis_cost_center_map.R

Also review the Customer, Supplier, CO - Cost Center, CO - Profit Center, and Other Mapping directories where relevant.

Trace the complete data flow for each financial migration object, including:

* Source tables and SQL queries
* Input Excel and CSV files
* File paths and environment dependencies
* Transformation and mapping logic
* Filtering and exclusion criteria
* Output templates and destinations
* Existing validation and error handling

Phase 2: Resolve financial migration issues

Issue 1: GL account mapping

SAP rejected GL balance records because the migration template contains legacy STORIS GL account numbers rather than SAP GL account numbers.

The GL accounts were created through a SAP Fiori application rather than the migration cockpit, so automatic legacy-to-SAP mapping is not occurring during the load.

Accounting has provided a OneStream-to-SAP account mapping workbook:

* Column K contains legacy account numbers.
* Column A contains SAP account numbers.

Review the workbook structure and verify these columns before implementing the mapping.

Update the appropriate transformation logic so the final migration template contains SAP GL account numbers.

Ensure that:

* Account identifiers are treated as strings and leading zeros are preserved.
* Unmapped accounts are explicitly reported.
* Duplicate or ambiguous mappings are identified.
* Joins do not unintentionally duplicate or remove financial records.
* Financial balances remain unchanged.
* The existing SAP template structure is preserved.

Issue 2: Missing AP vendors

SAP identified 15 vendors in the AP open item migration file that are missing from the supplier master data or are not assigned to company code 1710.

Trace the AP extraction logic and compare the resulting vendor population against the supplier master data migration logic and the actual loaded supplier master file, when available.

Investigate:

* Differences in source tables
* Vendor exclusion criteria
* Active/inactive vendor filtering
* Vendor identifier formatting
* Missing company code assignments
* Vendors with outstanding financial balances that were excluded from master data

Generate a reconciliation report showing the missing vendors, their source, outstanding balances, and likely reason for exclusion.

Do not silently remove vendors or outstanding financial transactions. Flag any decisions requiring business approval.

Issue 3: Missing AR customers

Perform a similar reconciliation between the AR open item migration file and the customer master data migration file.

Identify why customers with outstanding balances are missing from SAP or are not assigned to company code 1710.

Preserve all financial transactions and flag unresolved discrepancies.

Issue 4: Trial balance cost center mapping

Review the existing trial balance transformation and storis_cost_center_map.R.

Gardner White’s legacy STORIS system uses cost centers to represent locations and departments, while some GL account numbers also represent departments.

Certain GL accounts must therefore be assigned to specific SAP cost centers.

Review:

* Existing cost center conversion logic
* GL account-specific mapping rules
* Gardner White organizational structure workbook
* Accounting’s OneStream conversion mapping
* Potential missing, conflicting, or incorrect assignments

Produce a clear mapping table showing legacy cost center, legacy GL account, SAP GL account, and resulting SAP cost center.

Do not invent accounting rules. Identify any mapping decisions that need to be validated with Rachel or Accounting.

Phase 3: Validation

Develop reproducible validation checks covering:

* Source and output record counts
* Total financial balances before and after transformation
* Debit and credit reconciliation
* Duplicate records
* Unmapped GL accounts
* Missing customers and vendors
* Missing or invalid cost centers
* Company code assignments
* SAP template formatting and required fields

Preserve existing date formatting and other recently implemented SAP requirements.

Development requirements

* Follow the existing R coding conventions and repository structure.
* Make targeted changes rather than rewriting the entire project.
* Do not modify unrelated migration objects.
* Do not hardcode credentials or sensitive financial information.
* Do not commit input workbooks, customer data, vendor data, or banking information.
* Do not execute production database writes or upload anything to SAP.
* Do not overwrite existing migration output files.
* Do not commit, push, or merge changes without my approval.
* Clearly distinguish verified findings from assumptions.

Initial deliverable

Before modifying any code, provide:

1. An overview of the financial migration architecture.
2. A list of required input files and their expected locations.
3. An explanation of the current logic for each financial migration object.
4. Findings related to the four issues above.
5. A proposed implementation plan identifying the exact files and functions to modify.
6. Any missing information or business decisions needed from me.

Wait for my approval of the implementation plan before making code changes.