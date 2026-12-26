# Awesome-FP-A-Budgeting

### Top FP&A & Budgeting Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Driver-Based Financial Modeling & Rolling Forecasts, Multi-Dimensional Scenario Planning, Workforce & Headcount Budgeting, Budget-vs-Actual Variance Analysis, Semantic Metric Layers & Spreadsheet-Database Hybrids*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **FP&A (Financial Planning & Analysis) & Budgeting**. These planning engines, spreadsheet-database hybrids, semantic metric layers, and ERP budgeting suites empower CFOs, FP&A analysts, and department heads to build three-statement financial models, manage departmental budgets, simulate what-if cash-flow and headcount scenarios, and automate real-time Budget-vs-Actual variance reporting.



**Examples** include Sage Intacct Planning, Workday Adaptive Planning, Planful, Vena Solutions, Pigment, Datarails, Jirav, Cube Cloud, Mosaic (HiBob FP&A), and Anaplan (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-dimensional spreadsheet-database & Excel modeling engines (Grist, Univer, xlwings, NocoDB, Baserow), enterprise ERP cost-center budgeting & accounting suites (ERPNext, Odoo Community, Akaunting, Bigcapital), local-first budgeting & plain-text ledger engines (Actual Budget, Firefly III, hledger/Beancount), and semantic BI & statistical forecasting platforms (Cube, Evidence, Metabase, Apache Superset, Nixtla StatsForecast) — ideal for CFOs, FP&A leads, financial controllers, and analytics engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Workday Adaptive Planning](https://workday.com)** | Enterprise cloud FP&A platform uniting continuous financial budgeting, workforce headcount planning, sales capacity modeling, and multi-dimensional scenario forecasting. | ~$9.55B annual revenue (FY26) / ~$38B–$40B market cap | Starts at ~$25,000/yr (pilot/entry); mid-market $80,000–$300,000+/yr | 30-day free trial (guided test-drive of core planning & reporting; no production integrations) |
| **[Sage Intacct Planning](https://sage.com)** | Cloud budgeting, forecasting, and what-if scenario planning software integrated natively with Sage Intacct General Ledger for collaborative departmental budgets and rolling forecasts. | ~$3.73B annual revenue (FY26) / ~$13.3B market cap (Sage Group) | Core Financials start at ~$10,900/yr; bundled with Planning ~$20,000–$35,000+/yr | No self-serve free trial or free tier; live guided demo only via Sage or partner |
| **[Anaplan](https://anaplan.com)** | Cloud-native Connected Planning platform powered by the in-memory Hyperblock engine linking corporate finance, supply chain, workforce, and revenue plans in real time. | >$1B ARR / $10.4B acquisition valuation (Thoma Bravo) | Starts at ~$30,000–$50,000/yr (single use-case); enterprise $150,000–$1,050,000+/yr | No free trial or free tier; enterprise sales consultation & custom demo required |
| **[Pigment](https://pigment.com)** | Modern business planning and FP&A platform offering intuitive multi-dimensional modeling, real-time ERP/HRIS connectors, scenario branching, and collaborative board reporting. | ~$100M ARR / ~$2.3B valuation | Starts at ~$50,000/yr (Essentials/mid-market); enterprise $100,000–$300,000+/yr | 14-day free trial (self-serve; CSV/Excel upload, core model building & Modeler Agent) |
| **[Mosaic (Strategic Finance / HiBob FP&A)](https://mosaic.tech)** | Strategic finance platform connecting ERP, CRM, HRIS, and billing data in real time to automate SaaS metrics, headcount planning, and dynamic cash-flow forecasting. | ~$1B+ parent valuation (HiBob, $740M+ raised) | Bundled/quoted via HiBob (~$6–$18/employee/month for HiBob base + FP&A add-on) | No free trial or free tier; custom sales walkthrough & demo required |
| **[Vena Solutions](https://venasolutions.com)** | Complete FP&A platform combining a native Microsoft Excel interface with a centralized OLAP database, workflow approvals, and audit trails for budgeting and close management. | >$100M ARR (~$100M–$116M) / ~$1B valuation | Custom quote-based (Professional & Complete); implementation ~$30,000–$75,000+ | No free trial or free tier; live product demo & walkthrough required |
| **[Datarails](https://datarails.com)** | Excel-native FP&A solution allowing finance teams to keep existing Excel financial models while automating ERP/CRM data consolidation, version control, and variance dashboards. | ~$92M ARR / ~$550M valuation | Starts at ~$24,000/yr (entry-level); mid-market $35,000–$80,000+/yr | No free trial or free tier; personalized demo & sales consultation required |
| **[Planful](https://planful.com)** | Cloud Financial Performance Management (FPM) suite automating structured budgeting, financial consolidation, cash-flow forecasting, and executive management reporting. | ~$100M–$250M est. annual revenue (~$143.7M est.) | Starts at ~$15,000–$20,000/yr (smaller teams); median ~$40,000–$43,000/yr | No free trial or free tier; custom quote & product demo required |
| **[Jirav](https://jirav.com)** | All-in-one FP&A software built for SMBs and accounting firms uniting driver-based financial modeling, workforce planning, three-statement forecasting, and KPI dashboards. | ~$128M valuation ($32M+ raised) | Starter $10,000/yr; Professional $15,000/yr; Accounting Firms $50–$150/mo wholesale | No free trial or free tier; scheduled demo & sales consultation required |
| **[Cube Cloud](https://cube.dev)** | Universal semantic layer and FP&A data hub featuring native Excel and Google Sheets add-ins (`Cube for Excel`) that sync governed warehouse metrics and budgets bi-directionally. | ~$7.9M–$11.5M est. ARR / ~$100M–$250M est. valuation | Starter $40/dev/mo + $0.10/CCU ($99/mo min); Premium $80/dev/mo + $0.25/CCU ($10k/yr min) | Free Forever tier (self-hosted Cube Core or limited cloud testing with capped AI tokens) |



## Open-Source GitHub Projects



- **[Grist (`gristlabs/grist-core`)](https://github.com)**  

  Flagship open-source relational spreadsheet-database hybrid (Pigment/Vena/Airtable alternative) combining Excel-compatible and Python formulas, scenario modeling tables, granular ACLs, and dynamic budget dashboards.



- **[ERPNext (`frappe/erpnext` - Cost-Center Budgeting & Financial Statements)](https://github.com)**  

  Comprehensive 100% open-source enterprise ERP featuring multi-company and cost-center budgeting, monthly budget distribution curves, automated Purchase Order / Expense stop-or-warn budget enforcement, and real-time Budget-vs-Actual reports.



- **[Odoo Community Edition (`odoo/odoo` - Analytic Accounting & Spreadsheet)](https://github.com)**  

  Modular open-source business suite uniting double-entry accounting, analytic cost-center budgets, and native live spreadsheet cells linked directly to General Ledger actuals and forecasts.



- **[Actual Budget (`actualbudget/actual`)](https://github.com)**  

  Local-first, privacy-focused open-source zero-based budgeting and cash-flow planning engine written in TypeScript offering multi-account reconciliation, scheduled recurring transactions, and custom reports.



- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com)**  

  Battle-tested, self-hosted open-source financial manager built with PHP/Laravel supporting double-entry bookkeeping, strict departmental/category budgets, rule-based auto-categorization, and multi-currency tracking.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer and headless BI engine providing centralized financial KPI definitions, pre-aggregations, row-level security, and SQL/REST/GraphQL APIs for FP&A reporting.



- **[Univer (`dream-num/univer`)](https://github.com)**  

  High-performance open-source enterprise spreadsheet engine written in TypeScript featuring 400+ Excel-compatible financial functions (`NPV`, `IRR`, `XIRR`, `PMT`), pivot tables, and collaborative grids.



- **[xlwings (`xlwings/xlwings`)](https://github.com)**  

  Premier open-source Python library bridging Microsoft Excel workbooks with live ERP/SQL databases and Python financial models—replacing brittle VBA macros with clean, version-controlled Python UDFs.



- **[Akaunting (`akaunting/akaunting`) & Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  

  Modern, self-hosted open-source double-entry accounting platforms featuring cash-flow forecasting, vendor bills, expense categorization, and real-time P&L / Balance Sheet reporting.



- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount` with Fava)](https://github.com)**  

  Auditable, Git-versioned open-source Plain Text Accounting systems enabling finance engineers to model budgets, run balance assertions, and compare `budget vs actual` statements directly in Git.



- **[NocoDB (`nocodb/nocodb`) & Baserow (`bram2w/baserow`)](https://github.com)**  

  Open-source collaborative spreadsheet-database platforms widely used by finance teams to build departmental budget intake sheets, headcount hiring plans, and approval workflows over PostgreSQL.



- **[StatsForecast (`Nixtla/statsforecast`) & Prophet (`facebook/prophet`)](https://github.com)**  

  High-speed open-source Python time-series forecasting libraries enabling FP&A teams to generate driver-based revenue, churn, and seasonal cash-flow projections across thousands of SKUs or business units.



- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  

  Modern open-source Business Intelligence-as-Code framework building interactive, audit-ready FP&A board packs and Budget-vs-Actual variance reports using Markdown and SQL over DuckDB/PostgreSQL.



- **[Metabase (`metabase/metabase`) & Apache Superset (`apache/superset`)](https://github.com)**  

  Enterprise open-source Business Intelligence platforms layered over financial databases to visualize burn rate, runway, gross margin, and departmental budget variance dashboards.



- **[Airbyte (`airbytehq/airbyte`) & dlt (`dlt-hub/dlt`)](https://github.com)**  

  Leading open-source ELT data ingestion tools automatically pulling actuals from Xero, QuickBooks, NetSuite, Stripe, Salesforce, and HRIS systems into a central FP&A warehouse.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source SQL transformation framework codifying three-statement financial rollups (P&L, Balance Sheet, Cash Flow), FX currency conversions, and variance logic in Git.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Blazing-fast open-source in-process analytical SQL database capable of querying millions of general ledger rows, Parquet files, and `.xlsx` budget templates in milliseconds.



- **[Wallos (`ellite/Wallos`)](https://github.com)**  

  Clean, self-hosted open-source recurring subscription and vendor contract tracker helping finance and IT teams forecast software renewals and multi-currency OpEx commitments.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation engine connecting budget threshold alerts, departmental submission reminders, ERP actuals syncs, and weekly CFO cash-position digests to Slack/email.
