---
name: google-ads-performance-troubleshooter
description: "This skill should be used when the user asks to \"troubleshoot Google Ads performance\", \"diagnose CPA increase\", \"fix conversion drops\", \"investigate impression share decline\", or mentions \"ROAS degradation\", \"budget issues\", or \"performance problems\". Do NOT use for: full account audits (use google-ads-account-auditor), keyword strategy planning (use google-ads-keyword-strategy-planner)."
---
# Performance Troubleshooter

Systematic guide for diagnosing and resolving Google Ads performance problems. Start with the quick diagnosis below, then follow the detailed decision trees in references.

## Quick Diagnosis Guide

```
WHAT PROBLEM DO YOU HAVE?
│
├─► CONVERSIONS DROPPED
│   ├── Check 1: Is tracking intact? (tag firing, consent mode)
│   ├── Check 2: Have clicks dropped? (traffic issue vs conversion rate)
│   ├── Check 3: Landing page changed? (speed, mobile, form broken)
│   ├── Check 4: Traffic quality changed? (search terms, device mix)
│   ├── Check 5: Competition/seasonality? (inspect Auction Insights in the Google Ads UI)
│   └── Detailed tree: See references/decision-trees.md "Conversion Drop Diagnosis"
│
├─► CPA INCREASED / ROAS DECREASED
│   ├── Check: Which changed: spend, conversion volume, or both?
│   ├── Check: New keywords/audiences? (lower intent traffic diluting efficiency)
│   ├── Check: Auction competition? (competitor CPCs rising)
│   ├── Check: Smart Bidding learning? (recent strategy change = 2-week volatility)
│   └── Detailed tree: See references/decision-trees.md "Efficiency Degradation"
│
├─► IMPRESSIONS / CLICKS DROPPED
│   ├── Check: Budget sufficient? (Limited by budget status)
│   ├── Check: Impression Share Lost (Budget vs Rank)
│   ├── Check: Ad disapprovals? (Policy violations)
│   ├── Check: Keyword status? (Low search volume, below first page bid)
│   └── Detailed tree: See references/decision-trees.md "Volume Decline"
│
├─► NO DELIVERY (0 impressions)
│   ├── Check: Campaign/ad group/ad enabled?
│   ├── Check: Budget > €0 and not exhausted?
│   ├── Check: Targeting not too narrow?
│   ├── Check: Negative keywords blocking all traffic?
│   └── Detailed tree: See references/decision-trees.md "Delivery Problems"
│
├─► QUALITY SCORE DROPPED
│   ├── Check: Expected CTR (ad relevance vs competition)
│   ├── Check: Ad Relevance (keyword-to-ad alignment)
│   ├── Check: Landing Page Experience (speed, relevance, mobile)
│   └── Detailed tree: See references/decision-trees.md "Quality Score"
│
└─► SMART BIDDING NOT WORKING
    ├── Check: Sufficient conversions? (check recent volume and the bid strategy report)
    ├── Check: Learning period? (2 weeks after changes)
    ├── Check: Targets realistic? (not > 20% from actual performance)
    ├── Check: Conversion lag? (report may not yet show recent conversions)
    └── Detailed tree: See references/decision-trees.md "Bidding Problems"
```

## Diagnose a Search campaign from a week review

Keep the advertiser, campaign ID, account time zone, currency, two inclusive date ranges and purchase definition from the review. Match the advertiser against `google_ads_list_accounts()` and use its ten-digit `id` as `customer_id`. If access is denied, identify the unavailable source and stop that read. Keep other platforms’ attributed results separate.

Use `skill(action="get", skill_id="google-gaql-query-guide", section="Working with a large report")` for GAQL pages and datasets. Use GAQL for historical performance. Use `google_ads_run_keyword_planner` for keyword ideas and forecasts when planning a campaign.

Identify which purchase action resources counted for this campaign in both periods. Use the customer that owns the conversions for the settings lookup if the advertiser uses cross-account tracking. The JSON blocks are arguments for `google_ads_run_gaql`. Replace the placeholders with the selected IDs, ISO dates and returned action resource.

```json
{"customer_id":"<conversion-customer-id>","query":"SELECT conversion_action.resource_name, conversion_action.name, conversion_action.category, conversion_action.status, conversion_action.primary_for_goal, conversion_action.counting_type, conversion_action.click_through_lookback_window_days, conversion_action.attribution_model_settings.attribution_model FROM conversion_action WHERE conversion_action.category = 'PURCHASE'"}
```

Check the effective campaign goals (including custom goals), counting method, attribution model, window and reporting lag. Current settings describe today. Use the handoff or change history for settings during the comparison. If access or history is missing, qualify the comparison.

Run each report below once per period with the same campaign ID and exact account-local dates. Use the purchase resource returned above, including its owning customer. For several verified purchase actions, use an `IN` filter containing their resource names. Read delivery separately so action segmentation never multiplies cost or clicks.

```json
{"customer_id":"<customer-id>","query":"SELECT campaign.id, campaign.name, ad_group.id, ad_group.name, metrics.cost_micros, metrics.clicks FROM ad_group WHERE campaign.id = <campaign-id> AND campaign.advertising_channel_type = 'SEARCH' AND segments.date BETWEEN '<start-date>' AND '<end-date>'"}
```

```json
{"customer_id":"<customer-id>","query":"SELECT campaign.id, ad_group.id, segments.conversion_action, metrics.conversions FROM ad_group WHERE campaign.id = <campaign-id> AND campaign.advertising_channel_type = 'SEARCH' AND segments.date BETWEEN '<start-date>' AND '<end-date>' AND segments.conversion_action = '<action-resource>'"}
```

Sum purchase credit by ad group ID for each period and match it to delivery. Reconcile both periods against the campaign totals in the handoff. If they differ, show the unexplained amount and first reconcile the action selection, dates and coverage before attributing the decline. Carry zero-purchase delivery groups through the comparison once purchase coverage is complete. Divide cost micros by 1,000,000 for account currency. Calculate purchases per click and cost per purchase from the sums, leaving a rate undefined for a zero denominator. Google Ads assigns `metrics.conversions` to the interaction date. Recent weeks can still accrue credit.

## Key Thresholds

```
WHEN TO WORRY (vs normal fluctuation)
──────────────────────────────────────
├── CPA: > 30% increase sustained 7+ days
├── Conversions: > 25% drop week-over-week
├── CTR: > 20% decline (ad fatigue or relevance issue)
├── Impression Share: > 15% drop (budget or competition)
├── Quality Score: Drop of 2+ points on key keywords
├── Smart Bidding: No improvement after 2-week learning period
└── ROAS: > 25% decline for 7+ consecutive days
```

## Answer the specialist

Give the campaign, both periods, source, purchase definition and coverage. Show spend, clicks and reported purchases side by side, then quantify each segment’s contribution to the change. Distinguish changes in total clicks, each segment’s click share and its purchases per click. With partial rows, report the observed subtotal and which comparison is still open.

Give one check that would distinguish a plausible explanation. For example, when a single ad group has stable clicks and fewer purchases, compare the click shares of its visible search terms across the two periods, filtered to that campaign and ad group. State how many clicks the visible terms cover. A change in query intent remains a hypothesis until that check provides evidence.
