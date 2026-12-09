# Cost of Ruling

Daily estimates of how the president's party is doing: the **now-cast**, its national two-party margin if the election were held that day, and the **forecast**, its projected margin on the next Election Day plus the **meter**, its chance out of 100 of winning. Margins are in points, signed to the president's party (below 0 = behind): with a Republican president, −3.4 means Democrats lead by 3.4 (D+3.4).

## Files

| File | Contents |
|---|---|
| `index_daily.csv` | Now-cast, every day since 1949 (values from Nov. 1950) |
| `nowcast_latest.csv` | Now-cast today (one row) |
| `meter_daily.csv` | Forecast and meter, every day since 1949 (values from Nov. 1950) |
| `meter_latest.csv` | Forecast and meter today (one row) |
| `datawrapper_index_history_weekly.csv` | Now-cast, weekly (Tuesdays, plus the latest day), split by the president's party (for charts) |
| `datawrapper_meter_history_weekly.csv` | Meter, weekly (Tuesdays, plus the latest day), split by the president's party (for charts) |
| `datawrapper_forecast_current.csv` | Forecast and now-cast, current term (for charts) |
| `datawrapper_offices_current.csv` | Forecast by office, current cycle (for charts) |
| `datawrapper_latest.csv` | Today's now-cast and forecast by office (for charts) |
| `datawrapper_meter_gauge.csv` | Today's meter as the needle of a dial (for charts) |
| `datawrapper_meter_card.csv` | Today's meter, its zone and how it compares with past cycles, in one row (for charts) |
| `datawrapper_meter_same_point.csv` | Meter this many days before the election, in this cycle and each past cycle of the same kind (for charts) |
| `datawrapper_meter_cycles.csv` | Meter by days before the election, this cycle against each past cycle of the same kind (for charts) |
| `datawrapper_components_latest.csv` | Today's readings next to the same point in past cycles (for charts) |

## Columns

Dates are `YYYY-MM-DD`; an empty cell means no reading.

- `date`, `as_of`: day of the reading. `blank`: `TRUE` on days with no reading.
- `president`, `party`, `incumbent_party`: sitting president and party (`D` / `R`). `office`: Headline (average), House or President.
- `next_cycle`, `next_election`, `next_elec_date`, `days_to_election`, `cycle_type` (`midterm` / `presidential`): the election being forecast.
- Now-cast, headline: `index`, `nowcast`; split by the president's party: `index_dem_president`, `index_rep_president`. House: `h_index`, `nowcast_house`. President: `p_index`, `nowcast_pres` (empty in midterm cycles). In presidential cycles the headline is the average of the two offices.
- Now-cast 90% interval for the result of an election held that day: `nowcast_lo90`, `nowcast_hi90`, `index_lo90`, `index_hi90`, and `lo90`, `hi90` in the index and now-cast files. `est_lo90`, `est_hi90`: the narrower interval for that day's polling alone. The width allows for how far results have strayed from what the polling inputs (and, for the President, the economic index) implied in comparable eras: less for the presidency in today's polarized politics, slightly more for the House.
- Forecast, headline: `forecast_mean`, `forecast_sd`, with 80% and 90% intervals `forecast_lo80`, `forecast_hi80`, `forecast_lo90`, `forecast_hi90` (`lo80`, `hi80`, `lo90`, `hi90` in the meter files). Headline = average of the House and presidential forecasts in presidential cycles; the House forecast in midterms. Each office's forecast blends several versions of the model, weighted separately for the House and the presidency by how well each predicted past elections (no version gets more than half). Far from Election Day most of them lean toward the typical result for that office, based on how the president's party does with and without the president on the ballot. The presidential forecast's range is narrower in polarized eras.
- Forecast, House: `fc_house_mean`, `fc_house_sd`, `fc_house_lo80`, `fc_house_hi80`, `fc_house_lo90`, `fc_house_hi90`, `forecast_house_mean`, `forecast_house_lo80`, `forecast_house_hi80`. President: `fc_pres_mean`, `fc_pres_sd`, `fc_pres_lo80`, `fc_pres_hi80`, `fc_pres_lo90`, `fc_pres_hi90`, `forecast_pres_mean`, `forecast_pres_lo80`, `forecast_pres_hi80`.
- Meter, the chance out of 100 that the president's party wins that vote: `meter` (headline), `meter_dem_president`, `meter_rep_president`, `fc_house_meter`, `meter_house`, `fc_pres_meter`, `meter_pres`. `x`, `y`, `size`, `part`, `reading` (`datawrapper_meter_gauge.csv`): the same reading as a needle, for a scatter plot of a half-circle dial of radius 1 with 0 at the left and 100 at the right: dots from the hub at (0, 0) to the tip, `size` their relative area, `part` one of `needle`, `hub`, `label`, and `reading` the caption in two cells (the party; the meter and its zone). `zone`: In Danger (0–19), Headwinds (20–39), Toss-up (40–59), Tailwinds (60–79), In Command (80–100).
- Earlier readings, 7, 30 and 365 days before: `index_1w_ago`, `index_1m_ago`, `index_1y_ago`, `meter_1w_ago`, `meter_1m_ago`, `meter_1y_ago`, `forecast_mean_1w_ago`, `forecast_mean_1m_ago`, `forecast_mean_1y_ago` (they may refer to an earlier election; in `datawrapper_latest.csv` they are then empty).
- `skill_composite`, `skill_house`, `skill_pres`: `base_rate` when, this far from the election, the forecast has not clearly beaten the typical result for that kind of election in tests on past elections; `skill` otherwise. `skill_note`: the same, as a sentence (empty when every forecast in that row has skill).
- `approval` (president's approval, % of adults) and `gb_dem_margin` (generic ballot, Democratic margin in points): the polling inputs — a blend of Strength In Numbers/Verasight polls and the 50+1 averages, each adjusted for their average difference from each other.
- Past cycles (`datawrapper_meter_same_point.csv`, `datawrapper_meter_cycles.csv`, `datawrapper_components_latest.csv`): earlier elections of the same kind as the next one (presidential or midterm), read the same number of days before Election Day. `label`: president and year of the reading; `cycle`: the election year; `period`: `This cycle` / `Past cycles`; `econ_index` there is the economic index that week (from 1980); `result` is the president's party's actual margin in that cycle's election, in points of the national two-party vote (the House vote in a midterm, the average of the House and presidential votes in a presidential year), empty for the cycle under way. In the cycles file, `date` is the day in the current cycle with that `days_to_election`, and each column named for an election year holds that cycle's meter (presidential years `1952`, `1956`, `1960`, `1964`, `1968`, `1972`, `1976`, `1980`, `1984`, `1988`, `1992`, `1996`, `2000`, `2004`, `2008`, `2012`, `2016`, `2020`, `2024`, `2028`; after the 2028 election, midterm years `1954`, `1958`, `1962`, `1966`, `1970`, `1974`, `1978`, `1982`, `1986`, `1990`, `1994`, `1998`, `2002`, `2006`, `2010`, `2014`, `2018`, `2022`, `2026`, `2030`); `past_median`, `past_q25`, `past_q75`: the median and quartiles of the past cycles (empty with fewer than five). In the components file, `component` names the reading, `value` is today's and `value_1w_ago` the one 7 days earlier; `past_median` is the median at the same point in past cycles and `rank_from_low` today's rank among the `n_cycles` cycles with a value (1 = lowest). There the generic ballot is signed to the president's party (the opposite sign of `gb_dem_margin` under a Republican president). For approval and the generic ballot only today's value is given, with past cycles as that rank and a median rounded to a whole number.
- Meter card (`datawrapper_meter_card.csv`, one row). `party` there is the president's party by name (`Democrats` or `Republicans`). `meter` is today's headline meter. `zone` is its zone. `rank_from_low` is today's rank among cycles of the same kind, each read the same number of days before Election Day (1 = lowest; equal meters are ordered by the projected margin, `forecast_mean`); it is the same rank as the Meter row of `datawrapper_components_latest.csv`. `n_cycles` is how many cycles are ranked, this one included. `rank_label` is the rank in words, counted from the nearer end (`Lowest of 20`, `2nd highest of 20`). `percentile` is the share of all past daily meters in cycles of the same kind that were below today's, out of 100, with equal ones counted as half. `percentile_label` is that number as an ordinal (`6th`). `as_of` is the day of the reading.

## Historical estimates

Past values are what the model would have said without knowing that election's result. They are not fully real-time: the presidential now-cast's economic input before Dec. 6, 2026, is rebuilt from today's revised data, and the [weekly economic index](../economy/econ_index_weekly.csv) itself is revised. The current cycle uses every past election.

The files are updated daily in the morning (Eastern time). The newest day can move slightly at the next update.

Data: G. Elliott Morris / Strength In Numbers
