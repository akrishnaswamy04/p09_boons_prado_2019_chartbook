# Dataframe: `khammonds530-max/p09_boons_prado_2019:table5_statistics` - Table 5 spot and roll statistics


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-06T20:27:24+00:00" title="2026-12-06 20:27 UTC">2026-12-06</time></p>
```


# Tables 4 and 5 — Curve maturity and spot/roll decomposition

Course Table 4 corresponds to the supplied Table IA.XI;
course Table 5 corresponds to Table IA.XV. The supplied screenshots are the
numerical target; table numbers differ across paper versions. The same targets
also appear as Tables 4 and 5 in the
[earlier author manuscript](https://conference.nber.org/confer/2016/CEMf16/Boons_Prado.pdf).

## Run from a clean clone

From the repository root, install `requirements.txt` in your project environment
and set up WRDS access as described in [data methods](data_pull_methodology.md)
(`WRDS_USERNAME` in `.env`, password in your own `~/.pgpass`). Do not commit
passwords or any `.env` file.

```bash
python -m pip install -r requirements.txt
doit table4 table5
python -m pytest -q src/test_table4.py src/test_table5.py
```

Equivalent individual steps:

```bash
python src/pull_datastream_futures.py
python src/clean_datastream_futures.py
python src/build_futures_dataset.py
python src/run_table4.py
python src/run_table5.py
jupytext --to notebook --output _output/table4_table5_tour.ipynb src/table4_table5_tour.ipynb.py
jupyter nbconvert --execute --to notebook --inplace _output/table4_table5_tour.ipynb
```

The historical replication evaluates holding months 1986-01 through
`PAPER_END_DATE` (2014-02). The data window is committed in `src/settings.py`;
the pull runs from the start of Datastream (1973) to `END_DATE`, so the
signals have their twelve months of history before January 1986 and the same
data serve the update. Some commodities start later, so the panel is
unbalanced.

## Data and what is reused from the shared pipeline

The pull, the series map (composite series, and the rice, gasoline and lumber
splices) and the cleaning rules are documented in
[data methods](data_pull_methodology.md). The clean files keep the shared schema:
one row per contract and month with the contract's last settlement in that
month, which is lossless for the month-end panel and same-contract returns.

Both tables read the shared futures dataset (panel, returns and signals, built
by `build_futures_panel`, `build_monthly_returns` and `build_futures_signals`).
The panel is post-roll: both the delivery month
and the last trading day must be strictly after formation month t+2.
The same selected contract is repriced at t+1. The return stored at t is the
forward holding-period return, not the return already known at t.

## Table 4

For each commodity and nearby rank, calculate a trailing 12-month compounded
return using only returns realized by formation month t. Reindex to a full
monthly calendar before shifting and compounding, so gaps cannot be bridged.
BM12, BM23 and BM34 are differences of these compounded rank returns.

Use the common formation-time universe with all three signals available.
At least eight commodities are required. Four highest and four lowest signals
are selected; commodity name is the deterministic tie-breaker. Equal-weight
High4 minus equal-weight Low4 is evaluated in R2, R2-R3, R3 and R3-R4 exactly
where the screenshot reports those columns. Selected outcomes must all exist;
a missing selected contract invalidates that metric's portfolio-month.
There is no reranking using next-month return availability.

The main conditional row uses same-side agreement:

```
|High4(BM12) intersect High4(BM23)|
+ |Low4(BM12) intersect Low4(BM23)| <= 3
```

BM34 is handled analogously. **Convention:** the caption
does not explicitly resolve whether opposite-side matches should count.
Unsigned overlap of the two eight-name unions is therefore exported in rows
ending `_union_sensitivity`. This choice is not presented as author-confirmed.
Counts in the rendered main table show the maximum valid N in a row block;
exact N and date ranges per metric are in `table4_main_statistics.csv`.

## Table 5

At formation t, identify last month's selected first contract using an exact
calendar-month join. If it differs from the newly selected first contract,
verify that the old contract's delivery or expiry month is t+2 (energy
contracts expire the month before delivery), and retrieve the old price on the
**same exact date** as the new contract's price. Then:

```
roll = old_price_at_t / new_price_at_t - 1
spot = (1 + futures_return_t_to_t1) / (1 + roll) - 1
```

No contract change means roll=0. Missing old quotes, missing previous holdings,
or an unexpected contract change mean an unavailable decomposition, not zero.
The old contract is not today's post-roll rank 2. The spot component is a
residual defined by this decomposition, not an independent physical-price
observation. The roll component is not an immediate cash profit on switching.

Sort on BM12, basis or momentum using a common available-signal universe;
at least nine commodities are required so Mid is nonempty. Decompose each
commodity **before** averaging into High4, Mid and Low4. The same names and
weights are used for futures, spot, roll and the product term. If any eligible
commodity lacks a component, all Table 5 portfolios for that month are marked
missing, preserving the same evaluation months across groups and signals.

The exact identity, tested before and after aggregation, is:

```
futures = spot + roll + spot * roll
```

Portfolio spot is not `(1+portfolio_futures)/(1+portfolio_roll)-1`.
The benchmark basis direction is High minus Low exactly as the supplied table,
not the reversed low-basis carry direction.

## Statistics and source differences

Annual average returns are `1200 * mean(monthly_decimal_return)`, in percent.
Sharpe is `sqrt(12) * mean / sample_std`. Main t statistics use the monthly
sample standard deviation divided by sqrt(N); this is consistent with the
reported Sharpe/N/t relationships in the supplied table. The table caption
does not separately document a robust covariance estimator. Calendar-aware
HAC(1) sensitivity is exported as `t_hac1`, including actual gaps in conditional
samples, without treating two nonadjacent months as neighbors.

The authors' sample starts in 1960-08 and uses CRB/FII; ours is 1986-01 to
2014-02 using WRDS. Exact equality to their targets is not expected. Every
reported target, reproduced value and difference is in `paper_comparison.csv`;
no matching filters or numeric tolerances are tuned to force agreement.
The predeclared floating-point identity tolerance is 1e-12 in decimal returns.

Known coverage limits: gasoline is spliced from HU to RBOB from the January
2007 contract, as the paper splices HU/RB (see the data methods page). Copper starts in July 1988 and rough rice
in August 1986, before additional signal warmup. WRDS contains a small number
of irregular first-contract changes in rough rice and silver. These are
quarantined and listed in `roll_event_diagnostics.csv`; their months may be
missing from Table 5.

## Outputs and report handoff

All generated files are ignored by Git. Table 4 writes to `_output/table4/`
(`run_table4.py`) and Table 5 to `_output/table5/` (`run_table5.py`):

- `table4` / `table5`: CSV, LaTeX, HTML and PNG previews.
- `table*_monthly.csv`: monthly returns, formation and holding months.
- `table*_memberships.csv`: exact commodity selection by month and signal.
- `table*_statistics.csv`: unrounded statistics, N, dates and sensitivities.
- `coverage_diagnostics.csv` and `roll_event_diagnostics.csv` (Table 5): exclusions.
- `decomposition_identity_audit.csv` (Table 5): portfolio identity residuals.
- `paper_comparison.csv`: targets versus WRDS results; diagnostic, not pass/fail.
- `results.md` and `table5_macros.tex` (Table 5): generated findings and report numbers.
- `run_manifest.json`: sample settings, input manifest hash and code hashes.

WRDS data, hashes and download dates are documented locally in
`_data/futures/source_manifest.json`. Restricted raw records are not registered
for public download. `reports/table4_table5_section.tex` is included in the
final report. ChartBook registration covers only generated aggregate statistics
and the analysis-tour notebook.

## Verification scope

`src/test_table4.py` and `src/test_table5.py` test the sorts, roll-event pricing,
multiplicative identities and missing outcomes; calendar alignment and
same-contract returns are tested with the shared dataset
(`src/test_futures_dataset.py`), and sorting and units with the shared rules
(`src/test_portfolio_sorts.py`).
Synthetic fixtures are labelled and used only for tests, never as empirical
tables. One local-data identity check skips without a WRDS cache. GitHub
Actions runs the credential-free tests on pushes and pull requests
(`.github/workflows/exhibit-tests.yml`).



## DataFrame Glimpse

```text
Rows: 24
Columns: 10
$ signal              <str> 'bm12', 'bm12', 'bm12', 'bm12', 'bm12'
$ portfolio           <str> 'Low4', 'Mid', 'High4', 'High4-Low4', 'Low4'
$ metric              <str> 'futures', 'futures', 'futures', 'futures', 'spot'
$ n_months            <i64> 328, 328, 328, 328, 328
$ avg_ret             <f64> -2.47652404925012, 2.318404751679865, 15.569620504149967, 18.046144553400083, 9.05611154875964
$ t_stat              <f64> -0.821310083794833, 0.9014877791897924, 4.46053411472858, 4.42640519914964, 2.7758410211238953
$ sharpe              <f64> -0.1570944550895053, 0.17243028453677886, 0.853179803812661, 0.8466518632680895, 0.530943478270366
$ t_hac1              <f64> -0.844509404762853, 0.9317160032673116, 4.515267006733183, 4.610124899475843, 2.8666891029975665
$ first_holding_month <str> '1986-01', '1986-01', '1986-01', '1986-01', '1986-01'
$ last_holding_month  <str> '2014-02', '2014-02', '2014-02', '2014-02', '2014-02'


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `khammonds530-max/p09_boons_prado_2019:table5_statistics`, of pipeline `khammonds530-max/p09_boons_prado_2019`     |
| Where                          | `_output/table5/table5_statistics.csv`                                                                 |
| Content                        | `sha256:c8c147d7fcc0ed032a50ec31c4f2480d9f7217438f1c5c2f33518d446445314e` · 2,924 bytes · 24 rows · 10 columns                                                               |
| Built by                       | `doit` in `khammonds530-max/p09_boons_prado_2019`                                 |
| Series                         | 10 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Table 5 spot and roll statistics                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [table5_statistics](../khammonds530-max--p09_boons_prado_2019/table5_statistics.md)                                       |
| Sources                        | WRDS Datastream tr_ds_fut; the shared same-contract return pipeline                                          |
| Providers                      | WRDS / LSEG Datastream                                        |
| Dataframe Path                 | `_output/table5/table5_statistics.csv`                                                        |


**Linked Charts:**

- None


## Pipeline Manifest

| Pipeline Name                   | p09_boons_prado_2019                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [khammonds530-max/p09_boons_prado_2019](../../../index.md)              |
| Maintainer                      | Basis-Momentum Team               |
| Contributors                    | Basis-Momentum Team |
| Repository                     | https://github.com/khammonds530-max/p09_boons_prado_2019                  |
| Pipeline Web Page               | <a href="file:///Users/anikakrishnaswamy/Documents/GitHub/p09_boons_prado_2019/docs/index.html">Pipeline Web Page</a> |
| OS Compatibility                | Windows, Linux, macOS |
| Linked Dataframes               |  [khammonds530-max/p09_boons_prado_2019:commodity_overview](../../dataframes/khammonds530-max--p09_boons_prado_2019/commodity_overview.md)<br>  [khammonds530-max/p09_boons_prado_2019:databento_matched_returns](../../dataframes/khammonds530-max--p09_boons_prado_2019/databento_matched_returns.md)<br>  [khammonds530-max/p09_boons_prado_2019:databento_validation](../../dataframes/khammonds530-max--p09_boons_prado_2019/databento_validation.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_case_study_contributions](../../dataframes/khammonds530-max--p09_boons_prado_2019/extension_case_study_contributions.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_costs_net_returns](../../dataframes/khammonds530-max--p09_boons_prado_2019/extension_costs_net_returns.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_monitor_long_short](../../dataframes/khammonds530-max--p09_boons_prado_2019/extension_monitor_long_short.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_monitor_rolling](../../dataframes/khammonds530-max--p09_boons_prado_2019/extension_monitor_rolling.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_monitor_tracking](../../dataframes/khammonds530-max--p09_boons_prado_2019/extension_monitor_tracking.md)<br>  [khammonds530-max/p09_boons_prado_2019:extension_robustness_exclusions](../../dataframes/khammonds530-max--p09_boons_prado_2019/extension_robustness_exclusions.md)<br>  [khammonds530-max/p09_boons_prado_2019:futures_coverage_data](../../dataframes/khammonds530-max--p09_boons_prado_2019/futures_coverage_data.md)<br>  [khammonds530-max/p09_boons_prado_2019:table1_monthly_returns](../../dataframes/khammonds530-max--p09_boons_prado_2019/table1_monthly_returns.md)<br>  [khammonds530-max/p09_boons_prado_2019:table1_statistics](../../dataframes/khammonds530-max--p09_boons_prado_2019/table1_statistics.md)<br>  [khammonds530-max/p09_boons_prado_2019:table2_pooled_regressions](../../dataframes/khammonds530-max--p09_boons_prado_2019/table2_pooled_regressions.md)<br>  [khammonds530-max/p09_boons_prado_2019:table4_statistics](../../dataframes/khammonds530-max--p09_boons_prado_2019/table4_statistics.md)<br>  [khammonds530-max/p09_boons_prado_2019:table5_statistics](../../dataframes/khammonds530-max--p09_boons_prado_2019/table5_statistics.md)<br>  [khammonds530-max/p09_boons_prado_2019:table9_factor_returns](../../dataframes/khammonds530-max--p09_boons_prado_2019/table9_factor_returns.md)<br>  [khammonds530-max/p09_boons_prado_2019:table9_spanning_statistics](../../dataframes/khammonds530-max--p09_boons_prado_2019/table9_spanning_statistics.md)<br>  [khammonds530-max/p09_boons_prado_2019:update_statistics](../../dataframes/khammonds530-max--p09_boons_prado_2019/update_statistics.md)<br>  |


**Build Commands:**
```
doit
```

