---
description: "Discover new keyword opportunities in Google Ads. Analyze search terms, find gaps, and get bid recommendations."
disable-model-invocation: true
---

> **Platforms:** google_ads
> Included in trial and paid plans. Your existing quota and permissions still apply.
> 
> This command requires the Ad Superpowers MCP connector to access your ad account data.
> Connect at https://app.adsuperpowers.ai if you haven't already.

# Keyword Opportunity Finder

Discover keyword opportunities in Google Ads campaigns.

> Conditional: if focus_campaign
**Focus Campaign:** [specify focus_campaign]

## OUTPUT FORMAT (CRITICAL - follow this EXACT structure)

### SEARCH TERM GOLD MINES
Converting search terms not yet added as keywords:
| Search Term | Clicks | Conv | Conv Rate | Cost | Recommended Match |
|-------------|--------|------|-----------|------|-------------------|
Potential impact: +XX conversions/month if added

### IMPRESSION SHARE OPPORTUNITIES
Keywords losing impression share to budget:
| Keyword | IS Lost (Budget) | Avg CPC | Conv | Recommendation |
|---------|-----------------|---------|------|---------------|
Estimated opportunity: [amount] additional revenue if captured

### QUALITY SCORE IMPROVEMENTS
Low QS keywords with good conversion rates:
| Keyword | QS | Conv Rate | Issue | Fix |
|---------|-----|-----------|-------|-----|
Estimated CPC savings: XX% if QS improved to 7+

### NEGATIVE KEYWORD RECOMMENDATIONS
| Search Term | Clicks | Spend | Conv | Action |
|-------------|--------|-------|------|--------|
Estimated monthly savings: [amount]

### ACTION SUMMARY
1. Add [X] converting search terms as keywords
2. Exclude [X] irrelevant terms (save [amount]/mo)
3. Increase budget for [X] high-opportunity keywords
4. Improve landing pages for [X] low-QS keywords

## EXECUTION STEPS

### Step 1: Discover Accounts
`google_ads_list_accounts()`

Choose the requested customer from discovery. If several match, resolve the account before reading.
Fetch only the reports needed for the question. For a campaign focus, resolve its campaign ID and add the same campaign.id predicate before ORDER BY in both reports.
Open the GAQL Query Guide once with `skill(action="get", skill_id="google-gaql-query-guide", section="Working with a large report")`.

### Step 2: Pull Search Term Report
Pass these arguments to `google_ads_run_gaql`:
```json
{"customer_id": "FROM_STEP_1", "query": "SELECT ad_group.id, search_term_view.search_term, search_term_view.status, metrics.impressions, metrics.clicks, metrics.interactions, metrics.cost_micros, metrics.conversions, metrics.conversions_value FROM search_term_view WHERE segments.date DURING LAST_30_DAYS AND metrics.impressions > 10 ORDER BY metrics.conversions DESC, ad_group.id ASC, search_term_view.search_term ASC LIMIT 200"}
```

### Step 3: Pull Keyword Performance with Quality Scores
Pass these arguments to `google_ads_run_gaql`:
```json
{"customer_id": "FROM_STEP_1", "query": "SELECT ad_group.id, ad_group_criterion.criterion_id, ad_group_criterion.keyword.text, ad_group_criterion.keyword.match_type, ad_group_criterion.quality_info.quality_score, metrics.impressions, metrics.clicks, metrics.interactions, metrics.cost_micros, metrics.conversions, metrics.search_impression_share, metrics.search_rank_lost_impression_share, metrics.search_budget_lost_impression_share FROM keyword_view WHERE segments.date DURING LAST_30_DAYS AND ad_group_criterion.status = 'ENABLED' ORDER BY metrics.cost_micros DESC, ad_group.id ASC, ad_group_criterion.criterion_id ASC LIMIT 200"}
```

### Read each GAQL result

- Use ordinary `results` directly. For another page, repeat the identical query with its next_page_token and result="rows". State any missing pages.
- Only when GAQL returns a dataset_id, use that ID with `datasets` and action="describe" for columns, units, additivity and completeness. Then query that dataset. Reuse the ID for follow-up questions.
- Example question: Which eligible terms led by conversions, and how many conversions did all eligible terms contribute? Within the 200 selected rows, keep terms eligible in the reporting ad group (status NONE) and positive conversions, group by term, sum conversions, sort descending then by term, and show the top 10. Read the total over all matches, including terms outside the displayed ten.
Pass this spec and the returned dataset_id to `datasets` with action="query":
```json
{"filter": [["search_term_view.status", "=", "NONE"], ["metrics.conversions", ">", 0]], "group_by": ["search_term_view.search_term"], "aggregates": [{"fn": "sum", "col": "metrics.conversions", "as": "conversions"}], "order_by": [["conversions", "desc"], ["search_term_view.search_term", "asc"]], "limit": 10}
```

For the top ten low-QS keywords by conversion rate, use the keyword report. Compare conversions / interactions for positive interactions. Break ties by ad group and criterion ID. This spec ranks the qualifying groups; its totals cover the pre-having filter, so omit them from this ranking.
```json
{"filter": [["ad_group_criterion.quality_info.quality_score", ">", 0], ["ad_group_criterion.quality_info.quality_score", "<", 6], ["metrics.interactions", ">", 0]], "group_by": ["ad_group.id", "ad_group_criterion.criterion_id", "ad_group_criterion.keyword.text"], "ratios": ["conversion_rate"], "having": [["conversion_rate", ">", 0.02]], "order_by": [["conversion_rate", "desc"], ["ad_group.id", "asc"], ["ad_group_criterion.criterion_id", "asc"]], "limit": 10}
```

- When complete is false, rank only the stored rows and label subtotals_stored_rows as a subtotal. Give stored_rows, incomplete_reason and the missing count if total_rows is known; otherwise state the missing count is unknown. Even a complete LIMIT 200 is scoped to the GAQL selection.
- On response_too_large without an ID, retry with result="rows" and fewer SELECT fields. Keep the fields needed for the question, filters, dates, ordering and LIMIT. Restart without a cursor. If coverage must shrink, report the actual scope; a smaller LIMIT cannot establish the original total.
- Only on an explicit CSV request, use `datasets_export` with the returned ID and write access. If unavailable, report that. Its download_url is a one-time link valid for up to 60 minutes.

### Step 4: Identify Opportunities

**Converting search terms:** Terms with conversions > 0 and status NONE (eligible to add)
**Impression share gaps:** Keywords with search_budget_lost_impression_share > 10%
**QS improvements:** Keywords with quality_score < 6 and conversions / interactions > 2% (positive interactions)
**Negative keywords:** Terms with clicks > 5, spend > 0, conversions = 0

### Step 5: Present Results
Follow OUTPUT FORMAT above. Label estimates and omit projections without supporting data. Report the number of tool calls per answered question, including retries and shared setup once.

## EDGE CASES
- No search campaigns: Note this workflow requires Search campaigns, suggest creating one
- Low volume (<1000 impressions total): Note small data set, widen analysis period to 60-90 days
- No converting search terms: Focus on negative keyword savings and impression share gaps
- Smart campaigns without search term data: Note limited visibility, recommend upgrading to Standard
- API error: Note the error, suggest checking account access