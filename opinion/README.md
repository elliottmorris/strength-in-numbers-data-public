# Strength In Numbers Poll Trends

Results from the monthly Strength In Numbers/Verasight poll of U.S. adults: national trends and breakdowns by group for questions asked in more than one wave. Shares are weighted percentages. An empty cell means the question was not asked in that wave, or that a group had too few respondents to show.

| File | Contents |
|---|---|
| `series.csv` | One row per question series: title, exact wording, topics, headline response |
| `observations.csv` | Every estimate: series, field dates, group, response, share, standard error, respondents |
| `<slug>_trend.csv` | National trend for one series, one row per wave, one column per response |
| `<slug>_party.csv` | The headline response by party, one row per wave |
| `<slug>_groups_latest.csv` | The headline response in every group, latest wave |
| `trump-approval_issues_net.csv`, `party-trust_issues_net.csv` | Net approval and net party trust on each issue, latest wave |
| `trump-approval_issues_net_trend.csv`, `party-trust_issues_net_trend.csv` | The same nets over time, one column per issue |
| `index.csv` | One row per series: the page that charts it, the topline document of the most recent poll that asked it, and the latest value and change |
| `featured.csv`, `recent.csv` | Latest value and change for the headline series and for series in the newest wave |
| `shifts_3m.csv`, `shifts_6m.csv`, `shifts_12m.csv`, `shifts_ytd.csv` | Largest measured shifts in each series' headline response |
| `questions.csv` | The questions the poll has asked, one row per question: wording, the result in the most recent poll that asked it, and when it was asked |

**Columns.** `date` and `field_end` are the last day of fieldwork; `field_start` the first; `field_dates` the two in words. `n` is the number of respondents (unweighted) behind an estimate. `pct`, `value`, `latest`, `start_value`, `end_value` and the response columns are percentages; `change` is in percentage points, computed before rounding. `Net` is the first response minus the second for questions with two sides. `se` is a standard error in points; for a combined response (approve = strongly plus somewhat) it is approximate. `breakdown` and `group` name the group (`Overall` / `All adults` for everyone; party counts independents who lean toward a party with that party). `suppressed` and `note` mark groups with fewer than 50 respondents, which are not shown, and groups under 100. `within_sampling_error` says whether a shift is smaller than the sampling error of the two polls combined. `measure` and `headline_response` name the response a series is summarized by. `waves` counts the waves a series was asked in; the columns named for a month (`2025-05`) in `index.csv` give its headline response in that poll, blank where it was not asked. `population` says who was asked.

**`questions.csv`** covers questions asked once as well as the tracked series. A question counts as the same one across polls only when its wording and answer options are the same. Shares are weighted, in whole percentages, among the `n` respondents who were asked the question in the poll named by `last_polled`. `n` is unweighted, and `poll_n` is the number of respondents in that whole poll. Where a question went to only part of the poll, `population` says so and `result` ends with the number asked. `waves` lists every poll that asked the question and `polls` counts them. `result_text` gives every answer and its share. `result` holds the same answers formatted for a table, with a long list cut to its largest answers, and `links` holds the links formatted the same way. For a question where respondents could choose more than one answer (`kind` is `multiple answers`), the shares are of respondents choosing each answer and do not add to 100. `series` names the tracked series, where there is one, and `trend_url` its chart. `toplines_url` is the free topline document of that poll. Questions answered on a number scale, such as feeling thermometers, are not in the file. Results on fewer than 100 respondents are not shown.

Series are joined across waves only where the wording and answer options are comparable. Updated after each monthly poll.

Charts of these series are at [Strength In Numbers Poll Trends](https://www.gelliottmorris.com/p/poll-trends).

Data: G. Elliott Morris / Strength In Numbers. Free to share and adapt for noncommercial use with credit; commercial reuse needs permission. See [LICENSE.md](../LICENSE.md).
