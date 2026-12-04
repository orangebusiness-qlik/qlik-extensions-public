# P&L Tree (IBCS-style) – load script template

The P&L Tree extension needs its own data model. These files are a template; adapt paths, field names and the report structure to your data.

| File | Content |
| --- | --- |
| `Main.qvs` | Order of the script sections, placeholder for your own data load |
| `00_Config.qvs` | Paths, formats, reporting period, label language |
| `25_PnLStructure.qvs` | Reads `ReportStructure.xlsx` and builds `Dim_PnLNode` (incl. `NodeMeta`), `Bridge_PnL`, `PnLSelect` and the check table `_PnL_Validation` |
| `30_Model.qvs` | Set analysis variables and measures `mPnL_AC_YTD`, `mPnL_PL_YTD`, `mPnL_PY_YTD`, `mPnL_FC_FY` etc. |
| `ReportStructure.xlsx` | P&L structure (sheet Structure) and account mapping (sheet AccountMapping) for the sample reports IS_COS and IS_NAT; column reference in sheet README (German) |

## Your data

Load these tables before `25_PnLStructure.qvs`:

- `Dim_Account`: AccountID, AccountLabel_EN, AccountLabel_DE
- `Fact_Finance`: AccountID, AmountRC (credit positive: revenue +, expenses −), Scenario (AC, PL, FC), Version, FCVersion and the time fields used in `30_Model.qvs` (Year, Quarter, MonthNo, Month, YearMonth, PeriodID as YYYYMM, PeriodClosedFlag)

## Steps

1. Upload the files to a folder data connection (client-managed) or to a space (Qlik Cloud) and set `vScriptPath` in `Main.qvs` and `vPathRoot` in `00_Config.qvs`.
2. Add your own data load in `Main.qvs`.
3. Reload and check the table `_PnL_Validation`.
4. Add the extension to a sheet: dimension `NodeID`, measures such as `$(mPnL_PL_YTD)` and `$(mPnL_AC_YTD)`, choose the IBCS scenario of each measure and the report ID (e.g. `IS_COS`).

Use at your own risk, see the [terms of use](../../NUTZUNGSBEDINGUNGEN.md).
