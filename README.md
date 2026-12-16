# AI-in-One v2.0.2-preview

> **Looking for the production dashboard?** Start with **[AI-in-One downloads and setup](https://aka.ms/AI-in-One)**. This is the preview branch; use preview packages only when you intend to evaluate prerelease changes.

[Download AI-in-One-v2.0.2-preview-All-Editions.zip](https://github.com/microsoft/AI-in-One-Dashboard/releases/download/v2.0.2-preview/AI-in-One-v2.0.2-preview-All-Editions.zip). Extract the ZIP and open the template for your source in Power BI Desktop.

**Evaluation preview:** The catalog and missing-thread logic passed local Power Query tests with synthetic connector inputs. The updated notebook-backed template's live Service refresh, Workspace Identity binding, and pipeline refresh have not been verified. Keep your working deployment while trying this preview. Issue #89 remains open.


| Edition | Template |
|---|---|
| SharePoint CSVs | [`AI-in-One-v2.0.2-preview-SharePoint-Template.pbit`](templates/AI-in-One-v2.0.2-preview-SharePoint-Template.pbit) |
| Local CSVs | [`AI-in-One-v2.0.2-preview-Local-CSV-Template.pbit`](templates/AI-in-One-v2.0.2-preview-Local-CSV-Template.pbit) |
| Notebook-backed Fabric OneLake | [`AI-in-One-v2.0.2-preview-Fabric-OneLake-Template.pbit`](templates/AI-in-One-v2.0.2-preview-Fabric-OneLake-Template.pbit) |
| PAX-backed SQL | [`AI-in-One-v2.0.2-preview-Fabric-OneLake-PAX-Template.pbit`](templates/AI-in-One-v2.0.2-preview-Fabric-OneLake-PAX-Template.pbit) |

Use the included `Copilot_Report_Data_Preparation.ipynb` with the notebook-backed Fabric OneLake template. The PAX-backed template uses processed PAX tables and does not run that notebook.

## Upgrade the notebook-backed edition (#89)

1. Open a copy of the updated Fabric OneLake template. Keep the same **Fabric SQL Endpoint** and **Fabric Lakehouse** values and wait for the SQL endpoint to show the completed notebook generation.
2. No Agent 365 catalog: leave both Agent 365 parameters blank, remove any old placeholder CSV value, and configure only the SQL connection in the Service.
3. With a catalog: keep the direct CSV URL in **Agent 365 (highly recommended)** and enter its site home URL in **Agent 365 SharePoint Site**. Do not enter a sharing link or change Power Query. In the Service, bind a SharePoint folder connection for that exact site. To use Workspace Identity, its SharePoint application permission must be `Sites.Selected` with read access to that site. Do not grant tenant-wide SharePoint access. Use an authorized organizational account for Desktop.
4. Publish as a new copy, confirm **Refresh now** and check a known catalog match if enabled. If a pipeline triggers refresh, run it only after preparation succeeds and the SQL endpoint exposes the completed snapshot. The supplied ingestion/preparation pipeline is unchanged and does not refresh the semantic model itself.

The earlier preview's handling of valid prompts without a conversation ID, its session calculation fixes, and its Agent 365 identification changes remain included. Azure SQL Database remains a preview option for the PAX-backed template.

## Azure SQL Database with PAX (preview)

If your Azure SQL database already exposes `AIO_Users` and `AIO_CopilotInteractions`, enter the SQL hostname in **Fabric SQL Endpoint**, the database name in **Fabric Lakehouse**, and the schema in **PAX SQL Schema**. Enable **Load Agent365 catalog** only if the `Agent365` table is readable in that schema. No Fabric or notebook is required. Direct Azure SQL loading and scheduled refresh remain unverified; try a Desktop load before replacing an existing report.
