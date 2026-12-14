# *Strength In Numbers* 2028 Primary Tracker

Results on the 2028 Democratic and Republican presidential primaries from the monthly *Strength In Numbers*/Verasight poll. Democrats and Democratic-leaning independents are asked about the Democratic primary, and Republicans and Republican-leaning independents about the Republican primary. Shares are weighted percentages of everyone asked.

| File | Contents |
|---|---|
| `democratic_trends.csv`, `republican_trends.csv` | Support for each candidate on the list, one row per poll, one column per candidate |
| `democratic_standings.csv`, `republican_standings.csv` | The latest poll: each candidate's share, the share in the previous comparable poll, and the change |
| `democratic_mentions.csv`, `republican_mentions.csv` | The open-ended question: the share naming each person first, latest poll |
| `democratic_wordcloud.png`, `republican_wordcloud.png` (and `.svg`) | The open-ended answers drawn as a word cloud, sized by share |

**Columns.** `date` is the last day of fieldwork and `field_dates` the full dates. `n` is the number of respondents asked (unweighted). Candidate columns, `latest`, `previous` and `pct` are percentages, and `change` is in percentage points, computed before rounding. An empty cell means the candidate was not on the list in that poll. `segment` numbers the runs of polls with a comparable list of candidates, and an empty row separates two runs, so a line is not drawn across a change to the list. `margin_of_sampling_error` is for a single share at 50%, and `margin_top_two_gap` is for the gap between the top two candidates. `within_sampling_error` says whether a change is smaller than the sampling error of the two polls combined. `type` separates candidates from other answers. `status` notes people who cannot run or are not running. `on_list` says whether a person named in the open-ended question was also on the list of candidates. Columns ending in `_shown` are the same values formatted for the tables.

The open-ended files count each respondent once, under the first person named. Every person named is listed, including those named by one respondent. A person is listed only on their own party's side: an answer naming someone from the other party is counted under `Other answers`, as are answers that could not be matched to one person. No individual responses are published.

These are adults who identify with or lean toward a party, not registered or likely primary voters. Updated after each monthly poll.

Charts are at the [*Strength In Numbers* 2028 Primary Tracker](https://www.gelliottmorris.com/p/2028-primary-tracker).

Data: G. Elliott Morris / *Strength In Numbers*. Free to share and adapt for noncommercial use with credit; commercial reuse needs permission. See [LICENSE.md](../LICENSE.md).
