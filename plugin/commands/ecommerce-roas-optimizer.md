---
description: "Deep-dive analysis for e-commerce businesses. Analyze product-level ROAS via Meta Shopping, Google Shopping/PMax and GA4 e-commerce data, identify winners/losers, and get actionable recommendations."
disable-model-invocation: true
---

> **Platforms:** meta, google_ads, google_analytics
> Included in trial and paid plans. Your existing quota and permissions still apply.
> 
> This command requires the Ad Superpowers MCP connector to access your ad account data.
> Connect at https://app.adsuperpowers.ai if you haven't already.

# E-commerce ROAS Optimizer

Analyze e-commerce ad performance for last 30 days
> Conditional: if product_category
, focusing on [specify product_category].

## OUTPUT FORMAT (CRITICAL - follow this EXACT structure)

### REVENUE OVERVIEW
| Platform | Ad Revenue | Ad Spend | ROAS | Orders from Ads | AOV | vs Prior Period | vs Target |
|----------|------------|----------|------|-----------------|-----|-----------------|-----------|
| Meta | | | | | | | |
| Google Ads | | | | | | | |
| **Total ad spend (per currency)** | | | | | | | |

Revenue, ROAS and orders are each platform's own reported numbers; never sum them across platforms. If GA4 or the shop gives one common revenue figure, add one blended ROAS from it under the table, labelled with the source.

### PRODUCT PERFORMANCE - WINNERS
| Product/Category | Revenue | ROAS | Orders | Platform | Action |
|------------------|---------|------|--------|----------|--------|
(Sorted by ROAS descending, top 10)

### PRODUCT PERFORMANCE - LOSERS
| Product/Category | Spend | ROAS | Issue | Recommendation |
|------------------|-------|------|-------|----------------|
(ROAS < 1.5x or below target, sorted by spend descending)

### CATALOG CAMPAIGN BREAKDOWN
| Campaign Type | Platform | Spend | ROAS | Top Products |
|---------------|----------|-------|------|-------------|
| Advantage+ Sales | Meta | | | |
| Shopping / PMax | Google | | | |

### OPTIMIZATION ACTIONS
1. SCALE: [Products with ROAS > target + sufficient volume]
2. PAUSE: [Products with ROAS < 1x after 50+ clicks]
3. FIX: [Products with high spend but low ROAS - bid/creative/landing page]

### BENCHMARKS
Your actual ROAS vs industry:
| Category | Your ROAS | Industry Avg | Status |
|----------|-----------|-------------|--------|

## Industry Benchmarks (Reference)
| Category | Typical ROAS |
|----------|-------------|
| Apparel | ~4.5x |
| Garden/Outdoor | ~6.7x |
| Electronics | ~3.2x |
| Beauty | ~5.1x |
| Home & Furniture | ~3.8x |
| Health & Wellness | ~4.2x |

## EXECUTION STEPS

### Step 1: Discover Accounts
- `meta_list_ad_accounts()`
- `google_ads_list_accounts()`
- `ga4_list_properties()`

### Step 2: Pull Meta Shopping Campaign Data

`meta_get_insights(account_id="FROM_STEP_1", date_preset="last_30d", level="campaign", fields=["campaign_name","spend","impressions","clicks","actions","action_values","purchase_roas","cpm","cpc","ctr"])`

Then drill into top campaigns at ad level:
`meta_get_insights(account_id="FROM_STEP_1", date_preset="last_30d", level="ad", fields=["ad_name","spend","actions","action_values","purchase_roas"], filtering=[{"field":"campaign.name","operator":"CONTAIN","value":"shopping"}])`

### Step 3: Pull Google Ads Shopping/PMax Data

For a Google Ads question, discover the named Google customer and fetch only the reports needed. Resolve an ambiguous account first. Use its currency. Open `skill(action="get", skill_id="google-gaql-query-guide", section="Working with a large report")` once. Use the requested period in both calls. The examples cover 30 days; replace LAST_30_DAYS with LAST_7_DAYS or LAST_14_DAYS for those windows. The connector may supply the equivalent explicit dates. When a product category is requested, filter product_type_l1 in GAQL before the LIMIT. Label campaign totals as covering all products.

Campaigns in the Shopping/PMax selection:
Pass these arguments to `google_ads_run_gaql`:
```json
{"customer_id": "FROM_STEP_1", "query": "SELECT campaign.id, campaign.name, campaign.advertising_channel_type, metrics.cost_micros, metrics.conversions, metrics.conversions_value, metrics.impressions, metrics.clicks, metrics.ctr, metrics.average_cpc FROM campaign WHERE campaign.advertising_channel_type IN ('SHOPPING', 'PERFORMANCE_MAX') AND segments.date DURING LAST_30_DAYS ORDER BY metrics.cost_micros DESC, campaign.id ASC"}
```

Product rows within that selection, limited to the 50 highest-spend rows:
Pass these arguments to `google_ads_run_gaql`:
```json
{"customer_id": "FROM_STEP_1", "query": "SELECT segments.product_item_id, segments.product_title, segments.product_type_l1, metrics.cost_micros, metrics.conversions, metrics.conversions_value, metrics.clicks, metrics.impressions FROM shopping_performance_view WHERE campaign.advertising_channel_type IN ('SHOPPING', 'PERFORMANCE_MAX') AND segments.date DURING LAST_30_DAYS ORDER BY metrics.cost_micros DESC, segments.product_item_id ASC, segments.product_title ASC, segments.product_type_l1 ASC LIMIT 50"}
```

- For ordinary results, read all pages needed for the question with the same query, next_page_token and result="rows". If pages are missing, label the figures partial.
- Only when the report returns a dataset_id, pass its ID to `datasets` with action="describe". Check columns, units, complete, additive and ratios_available. Query each report using its own ID.
- For the top campaigns by ROAS and overall Shopping/PMax ROAS, use positive-spend campaigns. Sum value and spend per campaign, divide value by spend in account currency, and order by ROAS descending then ID. Report total value, spend and weighted ROAS over the same positive-spend selection, including campaigns outside the displayed top ten.
Pass this spec and the returned dataset_id to `datasets` with action="query":
```json
{"filter": [["cost", ">", 0]], "group_by": ["campaign.id"], "aggregates": [{"fn": "sum", "col": "metrics.conversions_value", "as": "value"}, {"fn": "sum", "col": "cost", "as": "spend"}], "ratios": ["roas"], "order_by": [["roas", "desc"], ["campaign.id", "asc"]], "limit": 10}
```

- Product segments can overlap. For additive=false, query the individual product rows with the spec below. On both paths compute each row's ROAS as value / (cost_micros / 1,000,000), with zero spend undefined. Rank eligible rows locally within the 50 (break ROAS ties by item ID, then title); use the campaign report for overall ROAS. Identify missing rows if a size-limited response prevents ranking the full selection. Use this product query spec:
```json
{"select": ["segments.product_item_id", "segments.product_title", "metrics.cost_micros", "metrics.conversions", "metrics.conversions_value", "metrics.clicks"], "limit": 50}
```

Only label conversion value as revenue and conversions as orders when purchase tracking supports that interpretation.
- If complete=false, label rankings as within stored rows and subtotals_stored_rows as a subtotal. Give stored_rows, incomplete_reason and how many are missing if total_rows is known. Otherwise state the missing count is unknown. A complete product result is still bounded by the source LIMIT.
- On response_too_large without an ID, retry with result="rows" and just the fields needed for the question, keeping filters, period, ordering and LIMIT. Restart without a cursor. If a smaller scope is necessary, label it in the answer.
- Only on an explicit CSV request, call the separate `datasets_export` with the returned ID and write access. If unavailable, report that. Its download_url works once for up to 60 minutes.
- Report Google Ads tool calls per answered question, counting retries and shared setup once. Compare cross-platform figures only for matching periods.

### Step 4: Pull GA4 Revenue Data

`ga4_run_report(property_id="FROM_STEP_1", start_date="30daysAgo", end_date="yesterday", metrics=["totalRevenue","ecommercePurchases","averagePurchaseRevenue","transactions"], dimensions=["sessionDefaultChannelGroup"])`

For product-level:
`ga4_run_report(property_id="FROM_STEP_1", start_date="30daysAgo", end_date="yesterday", metrics=["itemRevenue","itemsPurchased","itemsViewed"], dimensions=["itemName"])`

### Step 5: Analyze

**ROAS Calculation:**
```
Product ROAS = Revenue attributed to ads / Ad spend on product   (per platform)
Platform ROAS = That platform's reported revenue / That platform's spend
Blended ROAS = Revenue from ONE common source (GA4 or the shop) / Total ad spend in that currency
               (never the sum of each platform's reported revenue)
Efficiency Score = ROAS * Volume Factor (orders > 10 = 1.0, 5-10 = 0.8, <5 = 0.5)
```

**Winner/Loser Thresholds:**
- Winner: ROAS > category benchmark AND orders >= 5
- Loser: ROAS < 1.5x AND spend > €100 AND clicks > 50
- Inconclusive: < 50 clicks (insufficient data)

**Cross-Platform Reconciliation:**
- Compare Meta-reported revenue vs GA4 Paid Social revenue
- Compare Google-reported conversions_value vs GA4 Paid Search revenue
- Flag if variance > 30%

### Step 6: Present Results
Follow OUTPUT FORMAT above EXACTLY. Fill all tables with real data.

## EDGE CASES
- No shopping/PMax campaigns: Analyze all campaigns with purchase conversions instead
- Zero revenue reported: Flag as tracking issue - check purchase event setup in GA4 and platform pixels
- Single platform only: Run analysis for that platform, skip cross-platform comparison
- New account (<7 days data): Note "Insufficient data for reliable ROAS analysis" and show available metrics
- Product-level data unavailable: Fall back to campaign-level analysis