---
date: "2026-12-08 03:06:08"
tags: "WRDS Datastream tr_ds_fut; Databento GLBX.MDP3; shared return construction"
---

# Chart: Datastream and Databento return reconciliation
Matched first-nearby contract returns from the two data providers.


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-08T09:06:08+00:00" title="2026-12-08 09:06 UTC">2026-12-08</time> · Data updated <time class="cb-relative-time" datetime="2026-12-08T09:06:08+00:00" title="2026-12-08 09:06 UTC">2026-12-08</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/p09_boons_prado_2019/data_validation.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: WRDS Datastream tr_ds_fut; Databento GLBX.MDP3; shared return construction</p>
```
[Full Screen Chart](../download_chart/p09_boons_prado_2019/data_validation.html)




The linked dataframe contains the matched commodity-month
return pairs underlying the validation scatterplot.

The observations are reconstructed using the functions in
validate_databento.py, restricted to matching contracts and
nonmissing return differences.

Returns are stored as decimals and displayed as percentages
in the figure. Commodity-level summary statistics remain
available separately in databento_validation.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `p09_boons_prado_2019:chart/data_validation`, of pipeline `p09_boons_prado_2019`     |
| Where                          | `_output/chartbook/data_validation.html`                                                                 |
| Content                        | `sha256:424f0d700913729d8e091b6d662dc4e7df55b411a656308e28c6c7fa327b9472` · 122,103 bytes                                                               |
| Built by                       | `doit` in `p09_boons_prado_2019`                                 |


**Made from:**

- `p09_boons_prado_2019:databento_matched_returns`: now at `sha256:266cc62c5b49…`





## Chart Specs

| Chart Name             | Datastream and Databento return reconciliation                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | data_validation                                               |
| Data Frequency         | Monthly                                              |
| Units                  | Monthly returns (%)                                                  |
| HTML Chart             | [HTML](../download_chart/p09_boons_prado_2019/data_validation.html)    |


## Dataframe Manifest

| Dataframe Name                 | Matched first-nearby returns by data provider                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [databento_matched_returns](../dataframes/p09_boons_prado_2019/databento_matched_returns.md)                                       |
| Sources                        | WRDS Datastream tr_ds_fut; Databento GLBX.MDP3; shared return construction                                          |
| Providers                      | WRDS / LSEG Datastream, Databento                                        |
| Dataframe Path                 | `_output/chartbook/databento_matched_returns.csv`                                                        |


**Linked Charts:**


- [p09_boons_prado_2019:chart/data_validation](../charts/p09_boons_prado_2019.data_validation.md)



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
