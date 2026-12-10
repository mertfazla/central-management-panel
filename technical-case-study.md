# Central Management Panel technical case study

[Türkçe](technical-case-study.tr.md) · **English**

[Project overview](README.md) · [Screenshot gallery](screenshots.md)

## Operating context

A support operator can set up an ERP administrator, configure an E-POS company's package and reports, or update an E-Guard customer's device limit. Selecting a company loads its records. The product screens share one React console, while data operations follow each product's rules.

## Architecture and data flow

```mermaid
flowchart LR
    operator["Support operator"] --> ui["React management panel"]
    ui --> api["ASP.NET Core API"]
    api --> erp["ERP context<br/>Companies, departments, and grants"]
    api --> epos["E-POS context<br/>Companies, admins, packages, and reports"]
    api --> guard["E-Guard context<br/>Accounts, licenses, and groups"]
    api --> catalog["SQL Server catalog and report queries"]
    catalog --> epos
```

React 19, TypeScript, Vite, and Ant Design form the client. ASP.NET Core 8 manages product records through EF Core. SqlClient reads SQL Server catalog metadata and report data.

## Product workflows

| Area | Records and rules |
| --- | --- |
| ERP company setup | A company code and membership number identify the record. The first administrator gets an administration department and standard menu grants. Later administrators share that department. |
| E-POS companies and users | A GUID identifies the company. Operators add, update, and remove administrators per company. The panel checks for duplicate email addresses on active accounts and manages company module permissions. |
| E-POS packages and pricing | A package is linked to the company's membership number and includes its term, table capacity, and modules. The pricing screen manages general package prices, capacity tiers, add-on prices, and campaigns. |
| E-POS operations | The operations dashboard has dedicated views for active users, user session history, and log file contents. |
| E-Guard license lifecycle | Operators can add and update accounts. The list shows the license with the latest expiry among records that have not been deleted. Account and license status appear separately. The first license can create a default group. A membership code change propagates to the corresponding active groups. |

## From report definition to output

1. **Choose a source.** The administrator selects a company and registers a report against an existing SQL view, table-valued function, or FastReport template. The editor can also register a report by page name.
2. **Configure fields and parameters.** The SQL Server catalog supplies column and type metadata. Administrators can set display labels and column visibility. Supported sources also accept function parameters and lookup options.
3. **Open the report.** SQL-based reports return data rows. The FastReport integration generates a PDF from a template. [Report editor example](screenshots.md#e-pos-report-source-and-columns)

## Architectural decisions

- **Product-specific data contexts** · ERP, E-POS, and E-Guard use separate EF Core contexts. The shared panel routes each operation to its product context.
- **Report metadata and source data** · The report definition stores labels, column visibility, and parameter choices. The same SQL source can support different presentations.
- **Company packages and general pricing** · A company package stores its capacity and selected modules. A separate pricing configuration holds offer and campaign settings.
