---
date: "2026-12-08 03:06:08"
tags: "WRDS Datastream tr_ds_fut; Table 1 memberships and the shared panel's contract codes"
---

# Chart: Trading cost sensitivity
Annualized net returns at different one-way trading costs, including contract roll turnover.


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-08T09:06:08+00:00" title="2026-12-08 09:06 UTC">2026-12-08</time> · Data updated <time class="cb-relative-time" datetime="2026-12-08T09:05:49+00:00" title="2026-12-08 09:05 UTC">2026-12-08</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/p09_boons_prado_2019/trading_costs.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: WRDS Datastream tr_ds_fut; Table 1 memberships and the shared panel's contract codes</p>
```
[Full Screen Chart](../download_chart/p09_boons_prado_2019/trading_costs.html)




Select the sample period. Hover for Sharpe ratios, t statistics and break-even cost estimates. Costs are per unit of notional traded, not per month.



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `p09_boons_prado_2019:chart/trading_costs`, of pipeline `p09_boons_prado_2019`     |
| Where                          | `_output/chartbook/trading_costs.html`                                                                 |
| Content                        | `sha256:10d8ff8ba64ed98a333a741e1c55e29ed7fa75112f3a3af1e42e115e42a8f03c` · 4,572,638 bytes                                                               |
| Built by                       | `doit` in `p09_boons_prado_2019`                                 |


**Made from:**

- `p09_boons_prado_2019:extension_costs_net_returns`: now at `sha256:f346185151f8…`





## Chart Specs

| Chart Name             | Trading cost sensitivity                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | trading_costs                                               |
| Units                  | Annualized return (%); cost (bps)                                                  |
| HTML Chart             | [HTML](../download_chart/p09_boons_prado_2019/trading_costs.html)    |


## Dataframe Manifest

| Dataframe Name                 | Basis-Momentum Monitor: returns after trading costs                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [extension_costs_net_returns](../dataframes/p09_boons_prado_2019/extension_costs_net_returns.md)                                       |
| Sources                        | WRDS Datastream tr_ds_fut; Table 1 memberships and the shared panel's contract codes                                          |
| Providers                      | WRDS / LSEG Datastream                                        |
| Dataframe Path                 | `_output/extension/costs_net_returns.csv`                                                        |


**Linked Charts:**


- [p09_boons_prado_2019:chart/trading_costs](../charts/p09_boons_prado_2019.trading_costs.md)



## Pipeline Manifest

| Pipeline Name                   | Basis-Momentum                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [p09_boons_prado_2019](../../index.md)              |
| Maintainer                      | Basis-Momentum Team               |
| Contributors                    | Basis-Momentum Team |
| Repository                     | https://github.com/khammonds530-max/p09_boons_prado_2019                  |
| Pipeline Web Page               | <a href="file:///Users/kayla/Data_Pipelines/p09_boons_prado_2019/docs/index.html">Pipeline Web Page</a> |
| OS Compatibility                | Windows, Linux, macOS |
| Linked Dataframes               |  [p09_boons_prado_2019:commodity_overview](../dataframes/p09_boons_prado_2019/commodity_overview.md)<br>  [p09_boons_prado_2019:databento_matched_returns](../dataframes/p09_boons_prado_2019/databento_matched_returns.md)<br>  [p09_boons_prado_2019:databento_validation](../dataframes/p09_boons_prado_2019/databento_validation.md)<br>  [p09_boons_prado_2019:extension_case_study_contributions](../dataframes/p09_boons_prado_2019/extension_case_study_contributions.md)<br>  [p09_boons_prado_2019:extension_costs_net_returns](../dataframes/p09_boons_prado_2019/extension_costs_net_returns.md)<br>  [p09_boons_prado_2019:extension_monitor_long_short](../dataframes/p09_boons_prado_2019/extension_monitor_long_short.md)<br>  [p09_boons_prado_2019:extension_monitor_rolling](../dataframes/p09_boons_prado_2019/extension_monitor_rolling.md)<br>  [p09_boons_prado_2019:extension_monitor_tracking](../dataframes/p09_boons_prado_2019/extension_monitor_tracking.md)<br>  [p09_boons_prado_2019:extension_robustness_exclusions](../dataframes/p09_boons_prado_2019/extension_robustness_exclusions.md)<br>  [p09_boons_prado_2019:futures_coverage_data](../dataframes/p09_boons_prado_2019/futures_coverage_data.md)<br>  [p09_boons_prado_2019:table1_monthly_returns](../dataframes/p09_boons_prado_2019/table1_monthly_returns.md)<br>  [p09_boons_prado_2019:table1_statistics](../dataframes/p09_boons_prado_2019/table1_statistics.md)<br>  [p09_boons_prado_2019:table2_pooled_regressions](../dataframes/p09_boons_prado_2019/table2_pooled_regressions.md)<br>  [p09_boons_prado_2019:table4_statistics](../dataframes/p09_boons_prado_2019/table4_statistics.md)<br>  [p09_boons_prado_2019:table5_statistics](../dataframes/p09_boons_prado_2019/table5_statistics.md)<br>  [p09_boons_prado_2019:table9_factor_returns](../dataframes/p09_boons_prado_2019/table9_factor_returns.md)<br>  [p09_boons_prado_2019:table9_spanning_statistics](../dataframes/p09_boons_prado_2019/table9_spanning_statistics.md)<br>  [p09_boons_prado_2019:update_statistics](../dataframes/p09_boons_prado_2019/update_statistics.md)<br>  |


**Build Commands:**
```
doit
```
