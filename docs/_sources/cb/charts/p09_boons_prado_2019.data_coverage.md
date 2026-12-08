---
date: "2026-12-08 03:06:08"
tags: "Shared futures signals dataset; WRDS Datastream and Databento"
---

# Chart: Historical commodity signal coverage
Availability of the required portfolio formation signals across commodities and months.


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-08T09:06:08+00:00" title="2026-12-08 09:06 UTC">2026-12-08</time> · Data updated <time class="cb-relative-time" datetime="2026-12-08T09:06:06+00:00" title="2026-12-08 09:06 UTC">2026-12-08</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/p09_boons_prado_2019/data_coverage.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Shared futures signals dataset; WRDS Datastream and Databento</p>
```
[Full Screen Chart](../download_chart/p09_boons_prado_2019/data_coverage.html)




The linked dataframe contains the commodity-month observations
underlying the coverage figure. Gray squares indicate available
futures data and blue squares indicate that all three formation
signals are available.

The observations are derived from the shared signals dataset
using the same availability rule as plot_futures_coverage.py.
Aggregate coverage statistics are registered separately in
commodity_overview.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `p09_boons_prado_2019:chart/data_coverage`, of pipeline `p09_boons_prado_2019`     |
| Where                          | `_output/chartbook/data_coverage.html`                                                                 |
| Content                        | `sha256:f5da0dee1c509127a9ea45b3e4cd536f6c199851794eb1a0ef14ae48ee890b48` · 273,910 bytes                                                               |
| Built by                       | `doit` in `p09_boons_prado_2019`                                 |


**Made from:**

- `p09_boons_prado_2019:futures_coverage_data`: now at `sha256:1efee54e2d8c…`





## Chart Specs

| Chart Name             | Historical commodity signal coverage                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | data_coverage                                               |
| Data Frequency         | Monthly                                              |
| Units                  | Signal availability                                                  |
| HTML Chart             | [HTML](../download_chart/p09_boons_prado_2019/data_coverage.html)    |


## Dataframe Manifest

| Dataframe Name                 | Monthly commodity signal coverage                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [futures_coverage_data](../dataframes/p09_boons_prado_2019/futures_coverage_data.md)                                       |
| Sources                        | Shared futures signals dataset; WRDS Datastream and Databento                                          |
| Providers                      | WRDS / LSEG Datastream, Databento                                        |
| Dataframe Path                 | `_output/chartbook/futures_coverage_data.csv`                                                        |


**Linked Charts:**


- [p09_boons_prado_2019:chart/data_coverage](../charts/p09_boons_prado_2019.data_coverage.md)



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
