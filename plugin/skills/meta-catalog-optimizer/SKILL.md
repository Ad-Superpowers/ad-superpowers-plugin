---
name: meta-catalog-optimizer
description: "Use this skill to inspect or manage Meta catalogs, create product sets, update products in batches, refresh feeds, fix catalog feed issues, or improve Advantage+ Catalog Ads performance. Also use it for product set strategy and catalog feed optimization. For campaign structure use meta-campaign-structure-advisor, for creative diversification use meta-creative-diversification-generator, and for full-funnel design use meta-full-funnel-designer."
---
# Catalog Optimizer

## Overview

This skill helps optimize Meta product catalogs for Advantage+ catalog ads and Advantage+ sales campaigns, including feed optimization, product set strategies, and troubleshooting of common issues.

Start with `meta_catalog_query` for live data. Follow **MCP Tool Integration** below for diagnosis and separately approved changes through `meta_catalog_create` or `meta_catalog_batch_items`. For a catalog ad, take the verified product set ID to `ad-launch-playbook`.

## Catalog Fundamentals

### Catalog Ecosystem

```
┌─────────────────────────────────────────────────────────────────┐
│  META CATALOG STRUCTURE                                         │
│                                                                 │
│  DATA FEED (your source)                                        │
│  ├── Shopify, WooCommerce, Magento feed                         │
│  ├── Google Merchant Center feed                                │
│  └── Custom CSV/XML feed                                        │
│         │                                                       │
│         v                                                       │
│  PRODUCT CATALOG (Meta)                                         │
│  ├── All products from feed                                     │
│  ├── Product sets (filtered subsets)                            │
│  └── Catalog settings                                           │
│         │                                                       │
│         v                                                       │
│  AD TYPES                                                       │
│  ├── Advantage+ Catalog Ads (formerly dynamic ads)              │
│  ├── Advantage+ Sales Campaigns                                 │
│  └── Collection Ads with catalog                                │
└─────────────────────────────────────────────────────────────────┘
```

**Naming:** Meta now calls Advantage+ catalog ads "Products from your catalog" in sales campaigns. You select the catalog under Product data at the campaign level, then choose Products from your catalog as the creative source at the ad level ("Meta Advantage+ Catalog Ads", Meta for Business, https://www.facebook.com/business/ads/meta-advantage-plus/catalog-ads). Help Center articles, and this skill, still say Advantage+ catalog ads.

## Feed Optimization

### Required Fields

```
REQUIRED FIELDS
===============

Field           │ Description               │ Best Practice
────────────────┼───────────────────────────┼────────────────────
id              │ Unique product ID         │ Consistent with pixel
title           │ Product name              │ Keywords first
description     │ Product description       │ Plain text, 30-9,999 chars
availability    │ in stock / out of stock   │ Real-time sync
condition       │ new / refurbished / used  │ Accurate
price           │ Price with currency       │ Format: "29.99 USD"
link            │ Product URL               │ Deep link to PDP
image_link      │ Main image URL            │ Min 500x500px
brand           │ Brand name                │ Consistent spelling
```

Source for the required fields and their limits: "Product data specifications for catalogs in Commerce Manager", Meta Business Help Center. Meta's feed troubleshooting guide asks for at least one of brand, gtin or mpn per product ("Troubleshoot data feed errors in your catalog").

### Recommended Fields (High Impact)

```
RECOMMENDED FIELDS
==================

Field               │ Impact │ Use
────────────────────┼────────┼────────────────────────────
additional_image_link│ High   │ Up to 20; 4+ images for slideshow/shops
sale_price          │ High   │ Strikethrough pricing
product_type        │ High   │ Categorization for sets
google_product_category│Med  │ Better matching
internal_label      │ High   │ Segmentation (see below)
color               │ Medium │ Filter option
size                │ Medium │ Filter option
gender              │ Medium │ Filter option
age_group           │ Medium │ Filter option
shipping            │ Low    │ Free shipping highlight
```

Rules of thumb, not Meta figures: check them against the account's own history. That covers the Impact column; the field facts are Meta's: up to 20 additional images (`additional_image_link`; "Product data specifications for catalogs"), and 4 or more images recommended for carousel slideshows and shops ("Product image specifications for catalogs"); `shipping` with a price of 0.0 enables the Free shipping overlay, and `sale_price` feeds the Strikethrough price and Percentage off overlays ("Add dynamic overlays in Advantage+ catalog ads").

### Custom Labels Strategy

```
CUSTOM LABEL BEST PRACTICES
===========================

For product set filters, Meta recommends internal_label over
custom_label_0 to custom_label_4: internal labels can change without
a policy review. Custom labels hold text for the ad creative. Feeds that
already use custom_label_0 to custom_label_4 for filters can keep them: the
scheme below works with either field.

RECOMMENDED SETUP (internal_label values, one from each group):

MARGIN
├── "high_margin" (>40% margin)
├── "medium_margin" (20-40%)
└── "low_margin" (<20%)

BESTSELLER STATUS
├── "bestseller" (top 20% sales)
├── "regular"
└── "slow_mover" (bottom 20%)

PRICE RANGE
├── "budget" (<$25)
├── "mid_range" ($25-75)
├── "premium" ($75-150)
└── "luxury" (>$150)

SEASONAL
├── "evergreen"
├── "summer"
├── "winter"
└── "holiday"

INVENTORY STATUS
├── "plenty" (>50 units)
├── "limited" (10-50)
└── "almost_gone" (<10)
```

Rules of thumb, not Meta figures: check them against the account's own history. That covers the cut-offs above. Sources for internal_label: "Product data specifications for catalogs in Commerce Manager" and "Tips for creating and managing product sets in your catalog".

## Title & Description Optimization

### Title Best Practices

```
TITLE OPTIMIZATION
==================

FORMAT: [Brand] + [Product Type] + [Key Feature] + [Variant]

EXAMPLES:
Bad: "Nice dress"
Good: "Zara Maxi Dress Floral Print Blue Size M"

Bad: "iPhone case"
Good: "Apple iPhone 15 Pro Silicone Case Midnight Black"

RULES:
├── Max 150 characters per the Help Center (the catalog API reference allows 200);
│   Meta recommends under 65 so titles are not cut off
├── Most important keywords first
├── No ALL CAPS
├── No promotional text ("SALE", "BEST DEAL")
└── Include variant info (size, color)
```

Source: "Product title specifications for catalogs", Meta Business Help Center. It also asks for no keyword stuffing.

### Description Best Practices

```
DESCRIPTION OPTIMIZATION
========================

STRUCTURE:
1. Opening with key benefit
2. Product features (plain text only, no HTML: use clear sentences)
3. Specifications (material, dimensions)
4. Use case / scenario

EXAMPLE:
"Stylish maxi dress with floral print, perfect for summer days.
Made from breathable viscose for optimal wearing comfort. The
dress features a flattering A-line silhouette and adjustable
shoulder straps. Suitable for casual outings and beach vacations."

LENGTH: 30-9,999 characters (Meta's limits), longer than the title
```

Source: "Product description specifications for catalogs", Meta Business Help Center.

## Product Set Strategies

### High-Performance Product Sets

```
PRODUCT SET TYPES
=================

SET 1: BESTSELLERS
├── Filter: internal_label contains "bestseller"
├── Use: Prospecting campaigns
└── Why: Proven performers

SET 2: HIGH MARGIN
├── Filter: internal_label contains "high_margin"
├── Use: ROAS-focused campaigns
└── Why: More profit per sale

SET 3: SALE ITEMS
├── Filter: sale_price is greater than 0
├── Use: Retargeting, promotions
└── Why: Urgency

SET 4: NEW ARRIVALS
├── Filter: internal_label contains "new_arrival" (your feed sets it
│   for products added in the last [30] days)
├── Use: Email subscribers, loyal customers
└── Why: Novelty, FOMO

SET 5: PRICE BASED
├── Filter: price > $50 AND price < $100
├── Use: Segmented audiences
└── Why: Match with target audience purchasing power

SET 6: CATEGORY SPECIFIC
├── Filter: product_type contains "Dresses"
├── Use: Interest-based targeting
└── Why: Relevance for specific interest
```

### Dynamic Product Set Logic

```
ADVANCED FILTERS
================

COMBINATION FILTERS (match All filters = AND, At least one filter = OR):
├── Bestseller + High Margin
│   └── internal_label contains "bestseller" AND
│       internal_label contains "high_margin"
│
├── Premium products for High-Value audiences
│   └── internal_label contains "premium" OR
│       internal_label contains "luxury"
│
└── Urgency set (almost sold out)
    └── internal_label contains "almost_gone"

Out-of-stock products are already left out of ads, so a filter on
availability = "in stock" is not needed.
```

Source: "Tips for creating and managing product sets in your catalog", Meta Business Help Center, for the filter options, the sale price filter and out-of-stock products. Meta also advises against very narrow filters, which limit product recommendations.

## Advantage+ Catalog Ads Campaign Structure

Rules of thumb, not Meta figures: check them against the account's own history. That covers the audience windows and budget splits below.

### Retargeting Setup

```
ADVANTAGE+ CATALOG ADS RETARGETING STRUCTURE
=============================================

CAMPAIGN: [Brand]_CatalogAds_Retargeting
├── Objective: Sales
├── Optimization: Purchase
└── Catalog: [Your Catalog]

AD SET 1: Viewed Not Purchased (3d)
├── Audience: ViewContent 3d, exclude Purchase 7d
├── Product Set: All products
├── Budget: 40% of catalog ads budget
└── Expected ROAS: [from this account's own history]

AD SET 2: Add to Cart (7d)
├── Audience: AddToCart 7d, exclude Purchase 7d
├── Product Set: All products
├── Budget: 35% of catalog ads budget
└── Expected ROAS: [from this account's own history]

AD SET 3: Past Purchasers - Cross-sell (30d)
├── Audience: Purchase 30d
├── Product Set: Complementary products
├── Budget: 25% of catalog ads budget
└── Expected ROAS: [from this account's own history]
```

### Prospecting Setup

```
ADVANTAGE+ CATALOG ADS PROSPECTING STRUCTURE
=============================================

CAMPAIGN: [Brand]_CatalogAds_Prospecting
├── Objective: Sales
├── Optimization: Purchase
└── Catalog: [Your Catalog]

AD SET 1: Broad Prospecting
├── Audience: Broad (demographics + geo only)
├── Product Set: Bestsellers only
├── Budget: 50% of prospecting budget
└── Expected ROAS: [from this account's own history]

AD SET 2: Interest-Based
├── Audience: Relevant interests
├── Product Set: Category specific
├── Budget: 30% of prospecting budget
└── Expected ROAS: [from this account's own history]

AD SET 3: Lookalike Purchasers
├── Audience: LAL 1-3% purchasers
├── Product Set: High margin products
├── Budget: 20% of prospecting budget
└── Expected ROAS: [from this account's own history]
```

## Advantage+ Sales Campaigns

### Advantage+ Sales Campaign Optimization

Rules of thumb, not Meta figures: check them against the account's own history. That covers the volumes, budget and timing below; the product names and levers are Meta's (sources under the block).

```
ADVANTAGE+ SALES CAMPAIGN SETUP
================================
(Meta renamed Advantage+ shopping campaigns to Advantage+ sales campaigns.
Since Marketing API v24.0 (8 October 2025), and in all API versions since
19 May 2026, Advantage+ shopping campaigns can't be created, duplicated or updated.)

WHEN TO USE:
├── E-commerce with 50+ conversions/week
├── Catalog with 20+ products
├── Willing to give up control
└── Focus on volume + efficiency

SETUP:
├── Objective: Sales, with Advantage+ on for budget, audience and placements
├── Catalog: Full catalog (or bestseller set), under Product data
├── Budget: at least [target CPA x 50 / 7] per day, so about 50 results
│   a week is possible
├── Existing customers: the existing customer budget cap is no longer
│   available. To limit spend on them, use a campaign budget with one
│   ad set for existing customers that has an ad set spending limit,
│   and a second ad set that excludes them (Meta's method limits the
│   first ad set to that audience with Use as a suggestion unchecked,
│   which usually turns Advantage+ off for audience on that ad set)
└── Countries: Focus markets

CREATIVE INPUT:
├── Distinct creative concepts, not cosmetic variants of one ad
├── Mix: lifestyle images, product images, video (Reels-format 9:16)
├── Strong hooks in the first 3 seconds of video
└── Headlines & primary text variations

AUTOMATION LEVERS (Advantage+ stays on when all three are on):
├── Budget automation: Advantage+ campaign budget (shown as Campaign budget)
├── Audience automation: Advantage+ audience (your audience settings act
│   as suggestions)
└── Placement automation: Advantage+ placements (the Threads feed is one
    of the placements)

OPTIMIZATION TIPS:
├── Give campaign at least 7 days without changes
├── Review "Audience segments" for insights
├── Limit spend on existing customers with an ad set spending limit, if needed
└── Combine with separate retargeting if needed
```

Sources: "Meta Advantage+ Shopping Campaigns" (Meta for Business, https://www.facebook.com/business/ads/meta-advantage/advantage-plus-shopping-ads) for the rename; Marketing API v25.0 changelog, 18 Feb 2026; "How to replicate existing customer budget cap"; "What turns Advantage+ on and Advantage+ off"; "About Advantage+ campaign budget"; "Extend Meta Campaigns With Ads in Threads" (https://www.facebook.com/business/ads/threads).

## Catalog Troubleshooting

### Common Problems

```
TROUBLESHOOTING GUIDE
=====================

PROBLEM: Products not approved
├── Check: Policy violations (alcohol, adult, etc.)
├── Check: Missing required fields
├── Check: Image quality issues
└── Fix: Commerce Manager > Catalog > Products, filtered by Issues

PROBLEM: Feed sync errors
├── Check: Feed URL accessible?
├── Check: XML/CSV format correct?
├── Check: Encoding issues (UTF-8)?
└── Fix: Commerce Manager > Catalog > Data sources: open the feed and
    download its issue report

PROBLEM: Low delivery in Catalog Ads
├── Check: Product set too small? (Meta's minimum: 2 unique, valid
│   products for carousel, 4 for collection; variants count once)
├── Check: Audience too narrow?
├── Check: All products in stock?
└── Fix: Expand product set, broaden audience

PROBLEM: Wrong products shown
├── Check: Product matching correct?
├── Check: Content IDs in pixel = feed IDs?
├── Check: Pixel events firing correctly?
└── Fix: Verify the content_ids mapping (the parameter is content_ids,
    with an s, even for one product)

PROBLEM: High CPA in Catalog Ads
├── Check: Product set quality
├── Check: Catalog completeness
├── Check: Image quality
└── Fix: Focus on bestsellers, optimize feed
```

Sources: "Troubleshoot products not showing in your ads, shop or product tags on Facebook and Instagram", "Troubleshoot data feed errors in your catalog", "Troubleshoot not enough products in product set or product set is empty in Meta Ads Manager" and "Troubleshoot catalog match rate issues", all Meta Business Help Center.

### Catalog Health Checklist

```
CATALOG AUDIT CHECKLIST
=======================

□ FEED QUALITY
├── All required fields present?
├── Titles optimized (keywords first)?
├── Descriptions plain text, 30+ characters and longer than the title?
├── Images high quality (500x500+)?
└── Prices correct and up-to-date?

□ SYNC STATUS
├── Last upload on schedule (hourly, daily or weekly)?
├── No feed errors?
├── Update schedule configured?
└── Out of stock items correct?

□ PRODUCT SETS
├── Each set has enough unique, valid products (2+ carousel, 4+ collection)?
├── Bestseller set present?
├── High margin set present?
├── Sets regularly updated?
└── No empty sets?

□ PIXEL MATCHING
├── Content IDs match feed IDs?
├── Catalog match rate 90% or higher (Meta's recommendation)?
├── ViewContent, AddToCart, Purchase events OK?
├── Microdata and pixel checked (Meta Ads Data Advisor, formerly
│   Meta Pixel Helper)?
└── Deduplication correct?

□ PERFORMANCE REVIEW
├── CTR per product set monitored?
├── Low performers identified?
├── Best performers scaled?
└── Regular feed optimization?
```

Sources: "About scheduled data feed uploads for catalogs" for the schedule options, "Troubleshoot catalog match rate issues" for the 90% match rate, and "Meta Ads Data Advisor" (Meta for Developers).

## MCP Tool Integration

### Select the account and inspect the catalog

Use `meta_list_ad_accounts()` to resolve the client's ad account. Catalog tools require `catalog_management`. If that permission is missing, ask the user to reconnect Meta and grant it. Keep the same workspace and account throughout.

```python
meta_catalog_query(account_id="act_...", entity_type="catalogs")
```

Match the requested catalog by ID, name and `source` (`owned` or `client`). Ask the user to choose if the account or catalog is ambiguous. The list pages internally. If `truncated=true`, report incomplete coverage and never assume a missing catalog needs to be created.

Use the selected catalog ID for the first two calls below. For the third, use the ID of the intended set from the second call.

```python
meta_catalog_query(account_id="act_...", entity_type="diagnostics", entity_id="<catalog_id>")
meta_catalog_query(account_id="act_...", entity_type="product_sets", entity_id="<catalog_id>")
meta_catalog_query(account_id="act_...", entity_type="product_set_items", entity_id="<set_id>")
```

To check a specific SKU, filter by the merchant's retailer ID. Request plain field names. For paged product results, follow the returned cursor with `after` before reporting totals from rows.

```python
meta_catalog_query(account_id="act_...", entity_type="products", entity_id="<catalog_id>",
                   fields=["retailer_id", "name", "price", "availability"],
                   filter={"retailer_id": {"is_any": ["SKU-123"]}})
```

- For dynamic ads, inspect diagnostics whose `affected_channels` include `da`. Pass a nested item issue's `diagnostics[].type` as `error_type` on `products` or `product_set_items`. A zero count cannot rule out event-source or attribute issues.
- Check `event_sources` and `event_stats` with the catalog ID to compare connected pixels and apps with matched and unmatched content IDs.
- List `product_feeds` with the catalog ID. Use the feed ID for `feed_uploads` and `feed_upload_errors`. Errors refer only to the newest upload.

If a product read or batch check returns Meta `#200 Permissions error`, report the result as unavailable. Never infer an empty catalog or missing SKU. Stop dependent changes, check account and catalog access, and avoid retry loops.

### Make only the requested change

For either write tool, first omit `confirmation_token`. Show the entire preview, including scope, warnings and irreversible effects. Wait for the user to return that preview's token. Never supply it on their behalf. Repeat the same arguments with the returned token. Get a fresh preview and approval for each change, expired token or changed input.

- Use `meta_catalog_create` with `account_id`, `entity_type` and `action`. To create a `catalog`, supply its name and the account's `business_id`. To create a `product_set`, supply its name, `catalog_id` and `filter`. Check the resulting membership before using the set in ads.
- For a `scheduled_feed`, establish the mode explicitly. A replace run can remove missing products permanently. Update mode preserves them. For `action="refresh"`, use the catalog ID and the feed's `entity_id`. Track the returned `upload_id` in `feed_uploads` before reporting ingestion.
- To connect or disconnect a pixel, use `entity_type="event_source"`, `action="connect"` or `"disconnect"`, `catalog_id` and `pixel_id`. The pixel must belong to this ad account. Verify the link in `event_sources`.
- Management deletes require an owned catalog. Deleting a catalog removes its products, sets and feeds. Deleting a feed also removes products loaded through it. On confirmation add `confirm_delete=True` and `confirm_delete_id` equal to the exact target ID (the set or feed ID for those deletes).
- Use `meta_catalog_batch_items` with `account_id`, `catalog_id`, `item_type="PRODUCT_ITEM"` and `requests`. Each entry has a `method` (`CREATE`, `UPDATE` or `DELETE`) and `data` with the retailer ID in `id`. For deletes send only the ID in `data`. Keep `allow_upsert=False` unless the user explicitly wants updates to create missing products. Overwrites and deletes have no undo.

Limit each batch to 5,000 operations, 500 deletes and 28 MB. After batch submission, call `meta_catalog_query(account_id="act_...", entity_type="batch_status", entity_id="<job_id>")`. Report per-item outcomes. Check pending items again and verify warnings, unknown results and `timed_out` or `indeterminate` jobs against the actual SKUs. Never resubmit an uncertain write. Reconcile in Commerce Manager if reads remain unavailable.

### Diagnosing Catalog Ad Performance with Live Data

```
1. Check the selected catalog's diagnostics, feed uploads and product set membership as above.

2. Check catalog campaign ROAS and delivery:
→ meta_get_insights(account_id="...", fields=["spend","purchase_roas","cost_per_action_type","impressions","frequency"], date_preset="last_14d", level="campaign")

3. Ad set level — check audience segments:
→ meta_get_insights(account_id="...", fields=["spend","purchase_roas","cost_per_action_type","reach","frequency"], date_preset="last_14d", level="adset")

4. Creative performance of one catalog campaign (scope="account" ranks ads
   across the whole account, not only catalog ads):
→ meta_get_creatives(account_id="...", scope="campaign", campaign_id="...")
```

`meta_get_insights` returns one page: while a response has `paging.next`, fetch the next page with `meta_query(account_id, "adsets", pagination_url=<paging.next>)` and add its rows.

Compare delivery and ROAS by ad set against product set membership, event matching and the timing of feed errors.

## Example Interaction

**User**: "My Advantage+ Catalog Ads are performing poorly. The ROAS is only 1.5x while I expected 3x. What can I do?"

**Claude response**:

"Let's systematically troubleshoot your Catalog Ads performance:

---

**DIAGNOSTIC QUESTIONS:**

1. **Feed Quality:**
   - How many products are in your catalog?
   - Do you have internal labels (or custom labels) set up?
   - Are titles optimized?

2. **Campaign Setup:**
   - Retargeting or prospecting catalog ads?
   - Which product sets are you using?
   - What is your audience window?

3. **Creative:**
   - Are you using catalog-only or custom creative overlay?
   - Are product images high-quality?

---

**QUICK CHECKS (do now):**

1. **Catalog diagnostics** (use `meta_catalog_query` with `diagnostics` and `feed_uploads`):
   - Which issues affect the advertised products?
   - Did upload errors start when ROAS fell?

2. **Events Manager → Test events** (in Events Manager only; not available through MCP)
   - Are ViewContent/ATC/Purchase firing correctly?
   - Do content_ids match the feed? (meta_query(account_id, "pixel_da_checks", entity_id=<pixel_id>) reports Meta's match check)

3. **Ad performance data** (use `meta_get_insights` with `level="adset"`):
   - Check frequency and delivery metrics
   - Identify underperforming ad sets

---

**THINGS TO TEST (measure the ROAS effect in this account):**

1. **Product Set Focus**
   ```
   Create a "Top Performers" set:
   - Filter: Bestsellers + High Margin (out-of-stock products are
     already left out of ads)
   - Test this separately from full catalog
   ```

2. **Audience Narrowing**
   ```
   Retargeting: Shorten window from 30d → 14d
   More recent = higher intent
   ```

3. **Creative Overlay**
   ```
   Turn on dynamic overlays: Free shipping (needs a shipping price
   of 0.0 in the feed), Strikethrough price or Percentage off (need
   sale_price). They show on Facebook Feed only. Keep this text out
   of the product images themselves.
   ```

Share your specific setup and I'll give more targeted recommendations!"
