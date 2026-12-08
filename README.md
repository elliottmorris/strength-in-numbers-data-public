# Strength In Numbers — data

Daily estimates of how the president's party is doing: the **now-cast**, its national two-party margin if the election were held that day, and the **forecast**, its projected margin on the next Election Day plus the **meter**, its chance out of 100 of winning. Margins are in points, signed to the president's party (below 0 = behind): with a Republican president, −3.4 means Democrats lead by 3.4 (D+3.4).

| File | Contents |
|---|---|
| `cost-of-ruling/index_daily.csv` | Now-cast, every day since 1949 (values from Nov. 1950) |
| `cost-of-ruling/nowcast_latest.csv` | Now-cast today (one row) |
| `cost-of-ruling/meter_daily.csv` | Forecast and meter, every day since 1949 (values from Nov. 1950) |
| `cost-of-ruling/meter_latest.csv` | Forecast and meter today (one row) |
| `cost-of-ruling/datawrapper_index_history_weekly.csv` | Now-cast, weekly (Tuesdays, plus the latest day), split by the president's party (for charts) |
| `cost-of-ruling/datawrapper_meter_history_weekly.csv` | Meter, weekly (Tuesdays, plus the latest day), split by the president's party (for charts) |
| `cost-of-ruling/datawrapper_forecast_current.csv` | Forecast and now-cast, current term (for charts) |
| `cost-of-ruling/datawrapper_offices_current.csv` | Forecast by office, current cycle (for charts) |
| `cost-of-ruling/datawrapper_latest.csv` | Today's now-cast and forecast by office (for charts) |
| `cost-of-ruling/datawrapper_meter_donut.csv` | Today's meter as two slices: the president's party's chance, then the other party's (for charts) |
| `economy/econ_index_weekly.csv` | Economic index, weekly since 1980 (the presidential now-cast uses a real-time version of it) |

**Columns.** Dates are `YYYY-MM-DD`; an empty cell means no reading.

- `date`, `as_of`: day of the reading. `blank`: `TRUE` on days with no reading.
- `president`, `party`, `incumbent_party`: sitting president and party (`D` / `R`). `office`: Headline (average), House or President.
- `next_cycle`, `next_election`, `next_elec_date`, `days_to_election`, `cycle_type` (`midterm` / `presidential`): the election being forecast.
- Now-cast, headline: `index`, `nowcast`; split by the president's party: `index_dem_president`, `index_rep_president`. House: `h_index`, `nowcast_house`. President: `p_index`, `nowcast_pres` (empty in midterm cycles). In presidential cycles the headline is the average of the two offices.
- Now-cast 90% interval for the result of an election held that day: `nowcast_lo90`, `nowcast_hi90`, `index_lo90`, `index_hi90`, and `lo90`, `hi90` in the index and now-cast files. `est_lo90`, `est_hi90`: the narrower interval for that day's polling alone. The width allows for how far results have strayed from what the polling inputs (and, for the President, the economic index) implied in comparable eras: less for the presidency in today's polarized politics, slightly more for the House.
- Forecast, headline: `forecast_mean`, `forecast_sd`, with 80% and 90% intervals `forecast_lo80`, `forecast_hi80`, `forecast_lo90`, `forecast_hi90` (`lo80`, `hi80`, `lo90`, `hi90` in the meter files). Headline = average of the House and presidential forecasts in presidential cycles; the House forecast in midterms. Each office's forecast blends several versions of the model, weighted separately for the House and the presidency by how well each predicted past elections (no version gets more than half). Far from Election Day most of them lean toward the typical result for that office, based on how the president's party does with and without the president on the ballot. The presidential forecast's range is narrower in polarized eras.
- Forecast, House: `fc_house_mean`, `fc_house_sd`, `fc_house_lo80`, `fc_house_hi80`, `fc_house_lo90`, `fc_house_hi90`, `forecast_house_mean`, `forecast_house_lo80`, `forecast_house_hi80`. President: `fc_pres_mean`, `fc_pres_sd`, `fc_pres_lo80`, `fc_pres_hi80`, `fc_pres_lo90`, `fc_pres_hi90`, `forecast_pres_mean`, `forecast_pres_lo80`, `forecast_pres_hi80`.
- Meter, the chance out of 100 that the president's party wins that vote: `meter` (headline), `meter_dem_president`, `meter_rep_president`, `fc_house_meter`, `meter_house`, `fc_pres_meter`, `meter_pres`. `outcome`, `chance`: the two donut slices (`Democrats win` / `Republicans win`, out of 100). `zone`: In Danger (0–19), Headwinds (20–39), Toss-up (40–59), Tailwinds (60–79), In Command (80–100).
- Earlier readings, 7, 30 and 365 days before: `index_1w_ago`, `index_1m_ago`, `index_1y_ago`, `meter_1w_ago`, `meter_1m_ago`, `meter_1y_ago`, `forecast_mean_1w_ago`, `forecast_mean_1m_ago`, `forecast_mean_1y_ago` (they may refer to an earlier election; in `datawrapper_latest.csv` they are then empty).
- `skill_composite`, `skill_house`, `skill_pres`: `base_rate` when, this far from the election, the forecast has not clearly beaten the typical result for that kind of election in tests on past elections; `skill` otherwise. `skill_note`: the same, as a sentence (empty when every forecast in that row has skill).
- `approval` (president's approval, % of adults) and `gb_dem_margin` (generic ballot, Democratic margin in points): the polling inputs — a blend of Strength In Numbers/Verasight polls and the 50+1 averages, each adjusted for their average difference from each other.
- Economic index (`economy/econ_index_weekly.csv`): `date` is the first day (a Tuesday) of the week. `econ_index`, `econ_index_se`: the index (0 ≈ the 1980–present average, higher = stronger) and its standard error. `f_gdp`, `f_gdp_se`: the year-over-year real GDP growth (%) it implies. `f_potus`, `f_potus_se`: the president's party's two-party presidential vote margin it implies, as a share (0.01 = 1 point). The whole series is re-estimated each week, so values are revised as data arrive. Growth rates measured from the spring-2020 collapse are blended with two-year growth (since Dec. 7, 2026), so the 2021 rebound does not read as a boom.

Past values are what the model would have said without knowing that election's result. They are not fully real-time: the presidential now-cast's economic input before Dec. 6, 2026, is rebuilt from today's revised data, and `econ_index_weekly.csv` itself is revised. The current cycle uses every past election.

**Raw URLs:** `https://raw.githubusercontent.com/elliottmorris/strength-in-numbers-data-public/main/<file>`

**Updates:** daily, in the morning (Eastern); the economic index weekly. The newest day can move slightly at the next update.

Data: G. Elliott Morris / Strength In Numbers
