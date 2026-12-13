# Assay: financial statements, checked against themselves

Assay reads the numbers US-listed companies sign in their SEC filings and puts the ones that disagree side by side:
revenue up while operating cash falls, receivable days stretching, operating cash that is really unpaid suppliers.

**[Try it in the browser](https://assay.onepbdc.com/m/start)** (no account needed for the tour and the method page) ·
**[Website](https://assay.onepbdc.com)** · **[User guide](https://assay.onepbdc.com/guide.html)** ·
**[Downloads](https://github.com/wr169/assay-data/releases)**

This repository holds the data packages, the desktop installers and the daily forecast evidence files. It does not hold source code.

## The data package

Parquet files built from SEC filings: quarterly financials from XBRL, filing dates, Form 4 insider trades,
13F holdings, House periodic transaction reports, segments, 10-K narrative extracts, the checkup findings,
forecasts with their outcomes, and a labelled list of collapse and enforcement events that can be checked on EDGAR.

- `data-latest.json` points to the current package and gives its SHA-256.
- `MANIFEST.json` inside the package lists every dataset, its row count, its source tier and the formulas used.
- **No daily price series**: we hold no redistribution licence. The forecast and screening outcome tables do include
  returns computed from prices.
- **Completed fiscal years only.** A year still in progress is not ingested until it closes.

```sql
-- DuckDB, after unzipping
SELECT c.ticker, p.fy, p.fq, f.revenue_cents / 100 AS revenue, f.operating_cash_flow_cents / 100 AS ocf
FROM 'anchor_financials.parquet' f
JOIN 'md_company.parquet' c USING (company_id)
JOIN 'md_period.parquet' p USING (period_id)
WHERE c.ticker = 'MRVL' ORDER BY p.fy, p.fq;
```

## What did not work

We publish negative results. Our composite score has no predictive power over forward 12-month returns, and
insider buying used as a forecast signal scored about zero. The
[method page](https://assay.onepbdc.com/m/method) has the numbers.

## Licence

Two different things live here. Full terms in [LICENSE](LICENSE).

| | Licence |
|---|---|
| Raw fields from SEC filings | Public domain (17 U.S.C. §105), free to redistribute |
| Content derived by Assay (`dx_*`, `headline` columns) | Free for personal and internal use; not for resale or as the main content of another product |
| Installers (.exe, .AppImage, .deb) | Proprietary, free to install and use, not to be resold or modified |

The Windows installer is not code-signed: SmartScreen will ask you to choose "More info", then "Run anyway".

Nothing here is investment advice.

---

## 中文

Assay 试金读美股公司在 SEC 申报里签字的数字，把彼此对不上的放在一起看。
本仓库只放数据包、桌面版安装包和每日预报证据文件，不放源码。

- [浏览器里打开](https://assay.onepbdc.com/m/start)（引导与方法论页不用注册）· [官网](https://assay.onepbdc.com) · [用户手册](https://assay.onepbdc.com/guide.html)
- 当前数据包的地址与 SHA-256 见 `data-latest.json`；各数据集的行数、来源层级与公式见包内 `MANIFEST.json`。
- **不含日线行情**（没有再分发许可）；预报与筛选的结算表里含由行情算出的收益率。
- **只收已结束财年。**
- 许可见上表与 [LICENSE](LICENSE)。本项目不提供投资建议。
