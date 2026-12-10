# Central Management Panel | ERP, E-POS and E-Guard

[Türkçe](README.tr.md) · **English**

Support and operations teams manage companies, administrator accounts, packages, and licenses for three products from a single console. Each product retains its own business rules while the panel brings company setup and day-to-day administration into one place.

[Screenshot gallery](screenshots.md) · [Architecture and technical case study](technical-case-study.md)

## Product capabilities

- **ERP company and administrator management** · Each company card shows identity, contact, and license details. Creating the first administrator sets up the required department and standard menu grants. Later administrators share that department.
- **E-POS companies, accounts, and packages** · Manage company administrator accounts, package terms, table capacity, and selected modules.
- **E-POS report configuration** · Discover sources and columns in the SQL Server catalog. Register a SQL view, table-valued function, or FastReport template for a company. Configure column labels, visibility, and parameters where the source supports them.
- **E-POS operations and pricing** · Review session history and log files. Edit base package prices, table-capacity tiers, add-on prices, and campaign settings.
- **E-Guard accounts and licensing** · Track account and license status separately. Manage membership codes, license dates, and device limits. Saving the first license can create a default device group.

## Example workflow · Three products in one console

### 1. Open an ERP company and its administrators

- **Company card** · The Atlas Workshop example shows a membership number, company code, and license period together.
- **Administrator accounts** · The same card lists and manages the company's two administrator accounts.

![ERP company card with license details and two administrator accounts](assets/en/erp-company.png)

### 2. Configure an E-POS package and report

- **Package** · The fictional restaurant has a capacity of 24 tables and uses the inventory and reporting modules.
- **Company report** · A SQL view backs the company catalog report. The [report editor](screenshots.md#e-pos-report-source-and-columns) shows its columns and visibility settings.

![E-POS company package with table capacity, modules, and a registered catalog report](assets/en/epos-company.png)

### 3. Review an E-Guard device limit

- **Account list** · The fictional support account shows a license expiry date and a 30-device limit on the same row.
- **License settings** · Edit the membership code, term, and capacity in the [license form](screenshots.md#e-guard-license-settings).

![E-Guard account table showing user status, license status, and device limits](assets/en/eguard-users.png)

## Architecture and additional screens

- The React console, ASP.NET Core API, and separate product-specific EF Core contexts. [Technical case study](technical-case-study.md)
- Report source selection, column configuration, and the device license form. [Screenshot gallery](screenshots.md)
