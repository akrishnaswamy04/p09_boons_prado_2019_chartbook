---
date: "2026-12-08 09:28:52"
tags: "WRDS Datastream tr_ds_fut; Table 1 sorts; open interest from the clean per-commodity files"
---

# Chart: Robustness to commodity and sector exclusions
Change in annualized basis-momentum return relative to the matching all-commodity baseline.


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-08T15:28:52+00:00" title="2026-12-08 15:28 UTC">2026-12-08</time> · Data updated <time class="cb-relative-time" datetime="2026-12-06T20:28:39+00:00" title="2026-12-06 20:28 UTC">2026-12-06</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/khammonds530-max--p09_boons_prado_2019/robustness.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: WRDS Datastream tr_ds_fut; Table 1 sorts; open interest from the clean per-commodity files</p>
```
[Full Screen Chart](../download_chart/khammonds530-max--p09_boons_prado_2019/robustness.html)




Choose the sample period and return type. Positive differences mean the excluded portfolio earned a higher annualized mean than its baseline; hover for absolute returns and inference statistics.



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `khammonds530-max/p09_boons_prado_2019:chart/robustness`, of pipeline `khammonds530-max/p09_boons_prado_2019`     |
| Where                          | `_output/chartbook/robustness.html`                                                                 |
| Content                        | `sha256:42ede74c6a1de427948e325ebc17a088daaeea136d905fe2e190bb6f53e8edaf` · 4,581,659 bytes                                                               |
| Built by                       | `doit` in `khammonds530-max/p09_boons_prado_2019`                                 |


**Made from:**

- `khammonds530-max/p09_boons_prado_2019:extension_robustness_exclusions`: now at `sha256:cb201c3e4899…`





## Chart Specs

| Chart Name             | Robustness to commodity and sector exclusions                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | robustness                                               |
| Units                  | Annualized return difference (percentage points)                                                  |
| HTML Chart             | [HTML](../download_chart/khammonds530-max--p09_boons_prado_2019/robustness.html)    |


## Dataframe Manifest

| Dataframe Name                 | Basis-Momentum Monitor: robustness to dropping commodities                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [extension_robustness_exclusions](../dataframes/khammonds530-max--p09_boons_prado_2019/extension_robustness_exclusions.md)                                       |
| Sources                        | WRDS Datastream tr_ds_fut; Table 1 sorts; open interest from the clean per-commodity files                                          |
| Providers                      | WRDS / LSEG Datastream                                        |
| Dataframe Path                 | `_output/extension/robustness_exclusions.csv`                                                        |


**Linked Charts:**


- [khammonds530-max/p09_boons_prado_2019:chart/robustness](../charts/khammonds530-max--p09_boons_prado_2019.robustness.md)



## Pipeline Manifest

| Pipeline Name                   | p09_boons_prado_2019                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [khammonds530-max/p09_boons_prado_2019](../../index.md)              |
| Maintainer                      | Basis-Momentum Team               |
| Contributors                    | Basis-Momentum Team |
| Repository                     | https://github.com/khammonds530-max/p09_boons_prado_2019                  |
| Pipeline Web Page               | <a href="file:///Users/anikakrishnaswamy/Documents/GitHub/p09_boons_prado_2019/docs/index.html">Pipeline Web Page</a> |
| OS Compatibility                | Windows, Linux, macOS |
| Linked Dataframes               |  [khammonds530-max/p09_boons_prado_2019:commodity_overview](../dataframes/khammonds530-max--p09_boons_prado_2019/commodity_overview.md)<br>  [khammonds530-max/p09_boons_prado_2019:databento_matched_returns](../dataframes/khammonds530-max--p09_boons_prado_2019/databento_matched_returns.md)<br>  [khammonds530-max/p09_boons_prado_2019:databento_validation](../dataframes/khammonds530-max--p09_boons_prado_2019/databento_validation.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_case_study_contributions](../dataframes/khammonds530-max--p09_boons_prado_2019/extension_case_study_contributions.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_costs_net_returns](../dataframes/khammonds530-max--p09_boons_prado_2019/extension_costs_net_returns.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_monitor_long_short](../dataframes/khammonds530-max--p09_boons_prado_2019/extension_monitor_long_short.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_monitor_rolling](../dataframes/khammonds530-max--p09_boons_prado_2019/extension_monitor_rolling.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_monitor_tracking](../dataframes/khammonds530-max--p09_boons_prado_2019/extension_monitor_tracking.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_robustness_exclusions](../dataframes/khammonds530-max--p09_boons_prado_2019/extension_robustness_exclusions.md)<br>  [khammonds530-max/p09_boons_prado_2019:futures_coverage_data](../dataframes/khammonds530-max--p09_boons_prado_2019/futures_coverage_data.md)<br>  [khammonds530-max/p09_boons_prado_2019:table1_monthly_returns](../dataframes/khammonds530-max--p09_boons_prado_2019/table1_monthly_returns.md)<br>  [khammonds530-max/p09_boons_prado_2019:table1_statistics](../dataframes/khammonds530-max--p09_boons_prado_2019/table1_statistics.md)<br>  [khammonds530-max/p09_boons_prado_2019:table2_pooled_regressions](../dataframes/khammonds530-max--p09_boons_prado_2019/table2_pooled_regressions.md)<br>  [khammonds530-max/p09_boons_prado_2019:table4_statistics](../dataframes/khammonds530-max--p09_boons_prado_2019/table4_statistics.md)<br>  [khammonds530-max/p09_boons_prado_2019:table5_statistics](../dataframes/khammonds530-max--p09_boons_prado_2019/table5_statistics.md)<br>  [khammonds530-max/p09_boons_prado_2019:table9_factor_returns](../dataframes/khammonds530-max--p09_boons_prado_2019/table9_factor_returns.md)<br>  [khammonds530-max/p09_boons_prado_2019:table9_spanning_statistics](../dataframes/khammonds530-max--p09_boons_prado_2019/table9_spanning_statistics.md)<br>  [khammonds530-max/p09_boons_prado_2019:update_statistics](../dataframes/khammonds530-max--p09_boons_prado_2019/update_statistics.md)<br>  |


**Build Commands:**
```
doit
```
