# ORBIT IT Intelligent Portal

**A local SCCM/MECM dashboard for endpoint administrators**

ORBIT brings client health, patch compliance, site infrastructure, reports and troubleshooting tools into one browser window. The portal runs on your Windows workstation and uses the Windows account that starts it.

This guide covers the Live Connector with the Client Status and Refresh Fix updates. Examples use placeholder server names.

## Start here

1. Open `C:\SCCM Dashboard` and run `Start.cmd` with your authorized Windows account. Leave the console window open.
2. Open [http://localhost:8787](http://localhost:8787) in your usual browser profile.
3. Go to **Settings → Connection Manager**. On first use, enter the connection details below. On later visits, check the saved values.
4. Test each configured source, then click **Connect**. A test reads records without loading them into the dashboard.
5. Check the refresh banner for a successful read time for each source. If you see **Demonstration data**, the figures are examples.
6. In **Overview → Client Status**, select the site and collection you want to review.

To clear filters, use **Reset view**. To fetch current data, use **Settings → Refresh now**. To stop the local server, press **Ctrl+C** in its console.

## Installation and updates

You need Windows PowerShell 5.1, Node.js on the system PATH, a modern browser and network access to the services you plan to use. The supplied launcher calls `node` from PATH. A standalone copy of `node.exe` elsewhere on the machine may not be found.

For a fresh installation from the project archives, extract these packages into the same folder in order. Allow later packages to replace earlier files.

| Order | Package | Purpose |
|---|---|---|
| 1 | `ORBIT-Live-Connector.zip` | Complete portal, local server and embedded Client Center |
| 2 | `ORBIT-Client-Status.zip` | Updated SQL collector, membership API, client checks and grouped alerts |
| 3 | `ORBIT-Refresh-Fix.zip` | Automatic settings save, same-tab reconnection and Reset view |

Keep `Start.cmd`, `server.js`, `Live.ps1` and `index.html` in the same directory. The Client Status package includes the deployment summary fix. Replacing it with an older standalone PowerShell script can break collection selection.

**For an existing installation**, save your settings, stop the server and back up the working directory. Apply only the updates you need. Restart the server, press **Ctrl+F5** once and connect. To roll back, stop the server and restore the backed-up files together. Browser settings are separate from the installation directory.

## Configure live connections

| Setting | Example | Guidance |
|---|---|---|
| Primary site server | `cm01.example.com` | Enter the server FQDN and select **Discover provider**. |
| SMS Provider | `provider01.example.com` | Confirm the discovered host or enter it manually. Requires WMI/DCOM access. |
| Site code | `CM1` | Enter only the three-character code. |
| SQL server | `sql01.example.com` | A named instance such as `sql01.example.com\MECM` or a port such as `sql01.example.com,1433` is also supported. |
| Database | `CM_CM1` | Leave blank to derive the database name from the site code. Confirm the actual name in SSMS. |
| SSRS service URL | `https://reports.example.com/ReportServer` | Use the configured web service URL. A hostname alone or the browser portal path `/Reports` will not work. |
| Report folder | `/ConfigMgr_CM1` | Use `/` to include all accessible folders on that reporting instance. |
| Refresh interval | `15` | Minutes between reads while connected. Allowed range is 5–1440. |

Leave an unused source blank. **Test SQL inventory**, **Test Site health** and **Test SSRS catalog** run independently. A partial result can include usable data and a warning about a failed query. Read the **Session log** before interpreting missing values.

Connection edits save in the current browser profile. Click **Connect** to apply changed settings. Keep using the same address and profile. Switching between localhost and 127.0.0.1, clearing browser data or using a private window can make settings appear missing.

## Dashboard guide

| Section | What to do |
|---|---|
| Overview | Select a collection, inspect Client Status and click a card or chart legend to see matching records. |
| Devices | Browse workstation clients, choose a dedicated Managed Clients collection or review OS versions. |
| Compliance | Review applications, software updates, other deployments and OS compliance. Set approved OS names under Settings. |
| Client Center | Connect to a computer for live diagnostics and review supported agent actions. |
| Infrastructure | Inspect servers, site systems, site status, component message counts and available disk measurements. |
| Alerts | Open a group to review individual observations, then filter or export results. |
| Reports | Search the SSRS catalog or build a local report from selected columns and filters. |
| Settings | Manage connections, theme and OS baseline. Open PowerShell Library, Log Analyzer, Error Code Lookup, Driver Manager, Knowledge Base or Command Builder. |

### Interpret Client Status

The default Overview scope contains installed workstation clients. Selecting a collection includes matched servers and resources without a client. **Devices → Managed Clients** has its own saved collection and excludes recognized servers and site hosts. Site systems and alerts keep their wider scope when you change the Overview collection.

| Category | ORBIT classification |
|---|---|
| Passed | Installed client with ClientCheckPass equal to 1 |
| Failed | Installed client with ClientCheckPass equal to 2 |
| No results | Installed client with a missing or unrecognized check result |
| No client installed | The inventory record does not indicate an installed client |

**Client check pass rate** = passed ÷ (passed + failed) × 100. Activity and last contact are separate indicators. An inactive device does not automatically fail its client check.

**Patch compliance** = compliant ÷ (compliant + required) × 100. Unknown devices are displayed separately. The calculation uses available status records for deployed updates that are neither expired nor superseded. A required update takes precedence. Installed and not-required states count as compliant when no required or unknown state remains. Missing records can limit coverage. This figure can differ from compliance for a particular deployment.

When comparing ORBIT with the SCCM console, match the collection ID, site filter and refresh time. Check for excluded obsolete or unnamed resources, missing members and SQL warnings. Deployment summaries cover the database and can span multiple sites.

### Alerts and reporting

The sidebar badge counts alert groups. A single device may have several observations. Disk warnings begin below 15% free space and become critical below 5% when a measurement exists. A blank value means no measurement is available. The portal does not run automatic remediation.

SSRS reports open separately with their own permissions and parameters. Use **All folders** for reports that do not match a category. The local report builder saves definitions in your browser and exports matching records to CSV. Saved definitions do not publish reports to SSRS.

### Client Center

Enter a hostname or FQDN, choose the configured WinRM transport and select **Connect**. HTTP uses port 5985 by default and HTTPS uses 5986. The target must allow WinRM access for your account.

Use **Overview**, **Inventory**, **Software Distribution**, **Agent Settings** or **Workspace** to inspect results. For an agent action, verify the target and selected record, choose **Review**, read the action description and confirm the computer name. Check the resulting client state. A successful request alone does not establish that a deployment completed.

The embedded tool uses `ClientCenter-Worker.ps1`. Its audit trail is stored in `logs\client-center-audit.jsonl`. Protect audit logs and exported reports because they can contain operator and device details.

## Refresh and session behavior

| Action | Result |
|---|---|
| Reset view | Clears temporary selections in the current section while keeping loaded data and saved collections. In Client Center it clears the result filter and refreshes the current query when available. |
| Refresh now | Reads all configured live sources again. A failed refresh can leave older results visible. Check source timestamps. |
| F5 in the same tab | Reloads the main section and requests fresh data if the tab was connected. Temporary imports and the Client Center target session are lost. |
| Disconnect | Stops automatic reads and same-tab reconnection. Current results remain visible until reload. |
| Open a new tab | Saved settings are available in the same profile. Click Connect to begin live reads. |

## Troubleshooting

| Symptom | First check |
|---|---|
| Localhost does not open | Check the Start.cmd window, Node.js PATH and whether another process is using port 8787. |
| Successful tests but sample figures remain | Click Connect. Check the refresh banner and Session log. |
| SQL certificate chain error | Confirm the SQL hostname matches the certificate and the issuing CA is trusted. See the TLS note below. |
| Invalid column NumberTargeted | Restore the Client Status version of Live.ps1. It checks available summary columns and leaves unavailable totals blank. |
| All client checks show no results | Check SQL warnings and read access to the client check view before treating the devices as unhealthy. |
| No collections or managed clients | Confirm SQL access to the collection and membership views. Select a collection under Managed Clients and check the site filter. |
| SSRS catalog fails | Verify the service URL, folder and account permissions. Check whether the endpoint ending in /ReportService2010.asmx?wsdl opens under your Windows account. |
| Site health fails | Confirm the SMS Provider hostname, site code, WMI/DCOM access and provider permissions. |
| Client Center fails for one device | Check the FQDN, WinRM transport, remote permissions and audit log. |
| Settings disappear | Verify the Refresh Fix is installed and use the original browser profile and URL. |

## Security and operating limits

- ORBIT is configured for a local workstation. The Node process uses the account that launched it. Keep the listener on loopback. Shared hosting needs a separate authentication and authorization design.
- Use only trusted internal server addresses. SQL view permissions can expose a wider scope than the SCCM console. Grant only the access needed.
- **SQL TLS** — The supplied Client Status build retains the temporary `TrustServerCertificate=$true` workaround. It encrypts traffic but skips server certificate verification. After the certificate chain and hostname are trusted, change that setting to `$false` in `Live.ps1` and retest SQL.
- Connection settings contain server names and paths. ORBIT uses Windows authentication without asking for a database password. Browser storage is not a credential vault.
- Automatic refresh runs while the connected page is open. SCCM inventory, status summaries and update scans follow their own schedules. ORBIT does not retain historical snapshots.

## Key files

| File | Purpose |
|---|---|
| `Start.cmd`, `server.js` | Windows launcher and localhost server |
| `dashboard.js`, `index.html`, `style.css`, `client-center.css` | Navigation, dashboard, charts, settings and themes |
| `live-api.js`, `Live.ps1` | Connection requests and read-only SCCM, SQL and SSRS collectors |
| `client-center.js`, `client-center-api.js`, `client-center-catalog.js` | Client Center interface, request handling and available operations |
| `ClientCenter-Worker.ps1` | Remote diagnostics and confirmed client actions |
| `template.csv` | Optional offline inventory import format |
| `orbit.ico` | Header icon and browser favicon |
