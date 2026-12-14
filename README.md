# AI-in-One v2.0.1-preview.2

> **Looking for the production dashboard?** Start with **[AI-in-One downloads and setup](https://aka.ms/AI-in-One)**. This is the preview branch; use preview packages only when you intend to evaluate prerelease changes.

[Download all four templates and the preparation notebook](https://github.com/microsoft/AI-in-One-Dashboard/releases/download/v2.0.1-preview.2/AI-in-One-v2.0.1-preview.2-All-Editions.zip) · [Release notes and setup](https://github.com/microsoft/AI-in-One-Dashboard/releases/tag/v2.0.1-preview.2)

## Preview templates

| Data source | Power BI template |
|---|---|
| SharePoint-hosted processed CSVs | [SharePoint](templates/AI-in-One-v2.0.1-preview.2-SharePoint-Template.pbit) |
| Local processed CSVs | [Local CSV](templates/AI-in-One-v2.0.1-preview.2-Local-CSV-Template.pbit) |
| Fabric Lakehouse prepared with the AIO notebook | [Fabric OneLake](templates/AI-in-One-v2.0.1-preview.2-Fabric-OneLake-Template.pbit) |
| Processed PAX tables on Fabric SQL or Azure SQL Database | [Fabric OneLake PAX](templates/AI-in-One-v2.0.1-preview.2-Fabric-OneLake-PAX-Template.pbit) |

The branch filenames show the preview version. The published ZIP contains the same template bytes under the original filenames. If you use the notebook-backed edition, get its matching preparation notebook from the ZIP.

**Azure SQL Database (preview):** Use the PAX template with an existing database that exposes `AIO_Users` and `AIO_CopilotInteractions`, plus `Agent365` if you enable the catalog. No Fabric workspace or notebook is required. Enter the SQL hostname in **Fabric SQL Endpoint**, the SQL database name in **Fabric Lakehouse**, and the schema in **PAX SQL Schema**. The SQL adapter passed a Desktop load on Fabric SQL; direct Azure SQL loading and scheduled refresh were not validated.

## What's changed

- [Issue #85](https://github.com/microsoft/AI-in-One-Dashboard/issues/85): valid prompts with missing conversation IDs remain visible; exact session metrics stay blank in incomplete contexts.
- Depth and complexity calculations count distinct messages, and affected rates distinguish measured zero from unavailable results.
- Supported wrapped Agent 365 identifiers now match a unique catalog entry. Unmatched and ambiguous activity stays visible as **Platform unverified**.

The [earlier notebook-only preview](https://github.com/microsoft/AI-in-One-Dashboard/releases/tag/v2.0.1-preview) remains available.
