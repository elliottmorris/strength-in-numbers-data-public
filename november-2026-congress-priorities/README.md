# What people wanted Congress to do in 2027

In the November 11–13, 2026 SIN/Verasight survey, 1,528 U.S. adults were asked this question:

> The newly elected members of Congress will take their seats in January next year. If you had to pick just one thing for the new Congress to do, what would it be?

- `q7_raw_responses.csv` contains the 1,299 written answers, one per row in the `response` column. The answers appear as respondents typed them, including spelling and punctuation. The 229 people who checked “Not sure” instead of writing an answer are excluded.
- `q7_categories.csv` lists the categories used to code the answers. Each row gives a category name and a description of what belongs in it, including an “Other” category for answers that fit nowhere else.

The original analysis used Claude Opus 5.5 through the Anthropic API in two passes. The model first read the full set of written answers and proposed 10 categories. It then coded each answer individually, assigning it to one of those categories or to “Other.”
