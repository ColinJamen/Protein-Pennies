# A/B Test Plan: Protein Pennies Home Page Headline

MKTG:4400 Digital Marketing, Project Deliverable 3
Author: Colin Jamen
Plan written: 1 December 2026 (see commit timestamp)
Site: https://colinjamen.github.io/Protein-Pennies/
Timeline note: This plan was written after the 9 November plan deadline and the 17 November launch target. No trial data has been collected at the time of this commit.

## 1. Page and element changed

- **Page:** Home page (`index.html`), the page targeting "budget high protein meals."
- **Element:** The H1 headline only. Everything else on the page (body text, menu, notice, images, links, title tag, meta description) is identical in both versions.
- **Version A (current):** "Budget High Protein Meals That Fit a Real Grocery Budget"
- **Version B (variant):** "High Protein Meals for Under $3 a Serving, With the Cost Shown on Every Recipe"

**Why this element:** The headline is the first thing a visitor reads and is where they decide whether the page matches what they searched for. Our audience is price-sensitive (students and people on tight grocery budgets), so a headline that states a concrete price and promises cost transparency should reduce uncertainty about whether the site is affordable. Version A is general ("fit a real grocery budget"); Version B is specific and quantified. This is the single change most likely to affect the first decision a visitor makes.

## 2. Hypothesis

Version B will produce a higher share of "yes, I would click through to browse the recipes" answers than Version A, by at least 10 percentage points, because a specific price and a cost-transparency promise make the value clearer to a budget-conscious visitor than a general budget claim.

This could turn out wrong: the specific price claim may be no more persuasive than the general one, or a model reading the full page may ignore headline differences.

## 3. Method

- **Visitor:** An AI model, one fresh API call per trial (no shared conversation or memory).
- **Model and settings:** OpenAI `gpt-4o-mini`, temperature 1.0, same settings for every trial. The model version string returned by the API is recorded in the data.
- **Persona and prompt (identical in every trial except the page text):**

> You are a college student on a tight grocery budget. You searched Google for high protein meals you can afford and clicked this page from the results. Read the page below and decide whether you would click through to browse the recipes. Answer "yes" or "no" on the first line, then give one sentence of reasoning.
>
> --- PAGE START ---
> [full page text of Version A or Version B]
> --- PAGE END ---

- **Page shown:** The full page text, copied the same way for both versions.
- **Assignment:** Python `random.seed(20261201)`, then a shuffled list of 60 "A" and 60 "B" assignments, saved to `assignments.csv` before any trial runs.
- **Version B protection:** Version B lives at a separate URL with a `noindex` tag and is not listed in `sitemap.xml`.

## 4. Primary outcome

The proportion of trials in each version where the first word of the answer is "yes" (1 = yes, 0 = no). Answers that cannot be parsed are recorded and reported, not dropped.

## 5. Sample size and stopping rule

60 trials per version (120 total), all run in one batch on or about 1 December 2026. All trials will be collected and analyzed. There will be no stopping early, no peeking, and no rerunning to get a different result. Any change after launch will be logged with date and reason.

## 6. Comparison and what counts as support

Compare the "yes" proportion in B against A using a two-sided Fisher exact test (alpha = 0.05), and report the difference in percentage points.

- **Supports the hypothesis:** B is at least 10 percentage points higher than A and p < 0.05.
- **Does not support it:** anything else. A flat or inconclusive result will be reported as such, along with a note that 60 trials per version can only detect fairly large differences.
