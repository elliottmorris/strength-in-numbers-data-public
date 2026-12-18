# Ideology scores for 2026 congressional nominees

Left-right scores for the 872 Democratic and Republican nominees in contested 2026 House and Senate races, from the Strength In Numbers Data Lab post "Who's a moderate, anyway?" (Dec. 18, 2026).

- `house_scores.csv`: 808 House nominees, one Democrat and one Republican in each of 404 districts.
- `senate_scores.csv`: 64 Senate nominees in 32 races. Dan Osborn (NE), Todd Achilles (ID) and Brian Bengs (SD) ran as independents with no Democrat on the ballot. They are scored with the Democrats and marked `I`.

## Columns

- `state`, `district`: two-letter state and, for the House, the district (`AL-1`). At-large seats are numbered 1 (`DE-1`).
- `candidate`, `party`: the nominee and their ballot party (`D`, `R` or `I`).
- `scored_with`: the party the candidate was compared against. Scores only compare candidates within the same party, so a Democrat's score can't be set against a Republican's.
- `score`: standard deviations from the average nominee of the same party in the same chamber. 0 is the middle of the party. **Positive is more moderate in both parties**: for Democrats that means further right, for Republicans further left.
- `score_lo95`, `score_hi95`: 95% interval for the score.
- `comparisons`: how many head-to-head judgments the score rests on.

## How the scores were made

The method follows Wu, Nagler, Tucker and Messing, ["Large Language Models Can Be Used to Estimate the Latent Positions of Politicians"](https://arxiv.org/abs/2303.12057). Claude Opus 5.5 was shown two nominees from the same party at a time, along with up to 1,200 words from each one's campaign website, and asked which was more liberal (Democrats) or more conservative (Republicans), based on their voting records, statements and campaigns. A Bradley-Terry model turned those judgments into a score for each candidate. The Republican scores are flipped so that positive means more moderate for both parties.

Every pair of Senate nominees within a party was judged four times, twice in each order. Each House nominee was compared with about 15 randomly chosen nominees from their own party, with each pair judged in both orders. That's about 16,000 judgments in all.

Among nominees with a voting record in Congress, the scores correlate with DW-NOMINATE at 0.65 for House Democrats, 0.81 for House Republicans, 0.85 for Senate Democrats and 0.81 for Senate Republicans.

Data: G. Elliott Morris / Strength In Numbers
