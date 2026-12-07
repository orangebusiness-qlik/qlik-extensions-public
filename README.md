# Qlik Extensions by Orange Business

> **Nutzung auf eigenes Risiko.** Die Extensions werden von der Orange Business Digital Switzerland AG unentgeltlich, ohne Gewährleistung und ohne Support bereitgestellt. Die Haftung ist ausgeschlossen, soweit gesetzlich zulässig. Mit dem Herunterladen akzeptieren Sie die [Nutzungsbedingungen](NUTZUNGSBEDINGUNGEN.md). Bitte testen Sie jede Extension zuerst in einer Testumgebung und sichern Sie Ihre Apps.
>
> **Use at your own risk.** The extensions are provided by Orange Business Digital Switzerland AG free of charge, without warranty and without support. Liability is excluded to the extent permitted by law. By downloading, you accept the [terms of use](NUTZUNGSBEDINGUNGEN.md#english). Please test every extension in a test environment first and back up your apps.

**Deutsch:** Kostenlose Erweiterungen für Qlik Sense, entwickelt von unserem Qlik-Team in der Schweiz. Hier finden Sie die fertigen ZIP-Dateien zum Import in Qlik Cloud oder Qlik Sense Client-managed.

**English:** Free extensions for Qlik Sense, built by our Qlik team in Switzerland. Here you find ready-to-import ZIP files for Qlik Cloud or Qlik Sense Client-managed.

## Extensions

| Extension | Description | Qlik Cloud | Client-managed | Download |
| --- | --- | :---: | :---: | --- |
| OBDS Quick Edit | Lists all fields, expressions, variables and master items of an app and lets you bulk-edit them with preview, undo and backup. | ✓ | ✓ | [Releases](../../releases?q=obds-quick-edit&expanded=true) |
| App Exporter | Exports the load script, data sources and targets, data model, variables, master items, sheets, connections and a full app documentation. | ✓ | ✓ | [Releases](../../releases?q=qs-app-exporter&expanded=true) |
| Unused Fields Analyzer | Finds fields and master items that are not used anywhere in the app. | ✓ | ✓ | [Releases](../../releases?q=unused-fields-analyzer&expanded=true) |
| Time Series (IBCS-style) | IBCS-style time series: AC/FC columns against PY or PL with integrated variance charts. | ✓ | ✓ | [Releases](../../releases?q=ibcs-timeseries&expanded=true) |
| Variance Table (IBCS-style) | IBCS-style variance table: AC vs. PY/PL/FC with variance bars and pins. | ✓ | ✓ | [Releases](../../releases?q=ibcs-variance-table&expanded=true) |
| Waterfall (IBCS-style) | IBCS-style waterfall: variance bridge (PY to AC) or calculation waterfall. | ✓ | ✓ | [Releases](../../releases?q=ibcs-waterfall&expanded=true) |
| P&L Tree (IBCS-style) | IBCS-style P&L statement with expandable account groups, variance bars and pins. Needs the [load script template](setup/ibcs-pnl-tree/). | ✓ | ✓ | [Releases](../../releases?q=ibcs-pnl-tree&expanded=true) |
| QRS Rule Advisor | Analyses the security rules of Qlik Sense Enterprise on Windows and gives optimisation advice (read-only). | – | ✓ | [Releases](../../releases?q=qrs-rule-advisor&expanded=true) |
| Deprecated Chart Scanner | Finds objects in all apps that Qlik will deprecate in May 2027 (read-only). | – | ✓ | [Releases](../../releases?q=deprecated-chart-scanner&expanded=true) |

## Tools

Standalone tools (no extension), e.g. HTML pages for administrators.

| Tool | Description | Qlik Cloud | Client-managed | Download |
| --- | --- | :---: | :---: | --- |
| Engine Live Monitor | Read-only live monitor of the Qlik engine (healthcheck): CPU, memory, cache, sessions, loaded apps, history and CSV export (German user interface). Installation: unzip, upload only the HTML file to a content library in the QMC (read access for administrators only), open it in the browser. | – | ✓ | [Releases](../../releases?q=obds-engine-monitor&expanded=true) |

## Screenshots

All data in the screenshots is fictional.

### OBDS Quick Edit

Expressions tab: every expression of the app in one list, ready for bulk edits.

![OBDS Quick Edit](screenshots/obds-quick-edit.png)

### App Exporter

Master items tab: all dimensions and measures with expression, format and description.

![App Exporter](screenshots/qs-app-exporter.png)

### Unused Fields Analyzer

Fields that are not used in any object or master item.

![Unused Fields Analyzer](screenshots/unused-fields-analyzer.png)

### Variance Table (IBCS-style)

Net profit by region and country: actual vs. previous year with variance bars and pins.

![Variance Table (IBCS-style)](screenshots/ibcs-variance-table.png)

### Waterfall (IBCS-style)

Calculation waterfall from revenue to net profit with subtotals.

![Waterfall (IBCS-style)](screenshots/ibcs-waterfall.png)

### Time Series (IBCS-style)

Net profit per month: actuals, forecast and previous year with absolute and relative variances.

![Time Series (IBCS-style)](screenshots/ibcs-timeseries.png)

### P&L Tree (IBCS-style)

Income statement with expandable account groups, plan, actual and forecast.

![P&L Tree (IBCS-style)](screenshots/ibcs-pnl-tree.png)


### Engine Live Monitor

Normal operation with example values: engine status, memory, cache, sessions and history.

![Engine Live Monitor](screenshots/obds-engine-monitor.png)

## Installation

**Deutsch**

1. Unter **Releases** beim gewünschten Eintrag unter *Assets* die ZIP mit dem Namen der Extension herunterladen, z. B. `obds-quick-edit-v1.2.1.zip`. Nicht *Source code (zip)* verwenden.
2. ZIP **nicht** entpacken.
3. Importieren:
   - Qlik Cloud: Verwaltungsaktivitätscenter → **Erweiterungen** → **Hinzufügen**
   - Qlik Sense Client-managed: **QMC** → **Extensions** → **Import**
4. Zuerst in einer Testumgebung prüfen.

**English**

1. Under **Releases**, download the ZIP named after the extension from the *Assets* of the release you want, e.g. `obds-quick-edit-v1.2.1.zip`. Do not use *Source code (zip)*.
2. Do **not** unzip the file.
3. Import it:
   - Qlik Cloud: Administration activity center → **Extensions** → **Add**
   - Qlik Sense Client-managed: **QMC** → **Extensions** → **Import**
4. Test it in a test environment first.

## Support

Es gibt keinen Support für diese Extensions. Für Beratung und Projekte rund um Qlik: [orange-business.com](https://www.orange-business.com/ch-de).

There is no support for these extensions. For Qlik consulting and projects: [orange-business.com](https://www.orange-business.com/ch-de).

---

Qlik and Qlik Sense are trademarks of QlikTech International AB. IBCS is a registered trademark of the IBCS Association. These extensions are not developed, endorsed or certified by Qlik or the IBCS Association.
