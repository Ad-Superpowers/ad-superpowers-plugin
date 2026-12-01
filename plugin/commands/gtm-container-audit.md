---
description: "Audit your Google Tag Manager containers for misconfigurations, duplicate tracking, unused tags/triggers, consent compliance gaps, and performance issues, or trace one missing purchase. A full audit returns a prioritized remediation roadmap with health scores."
disable-model-invocation: true
---

> **Platforms:** google_tag_manager
> Included in trial and paid plans. Your existing quota and permissions still apply.
> 
> This command requires the Ad Superpowers MCP connector to access your ad account data.
> Connect at https://app.adsuperpowers.ai if you haven't already.

# GTM Container Audit

Audit Google Tag Manager containers for issues, health scoring, and prioritized remediation.

- Container: all
- Focus: all

> Conditional: if focus == "purchase"

## Trace one missing purchase

Use the advertiser, Ads action, exact event name, dates, time zone and earlier findings from the conversation. Confirm the site's selected web container. If the container is unspecified or set to "all", ask for one matching container before any container-specific read.

Open `skill(action="get", skill_id="cross-gtm-container-auditor", section="Part 2: Deep Container Audit")`. Use the selected container path for the audit and the live entity listing. Record the published version, configured event, tag, trigger conditions and destination. Then open `skill(action="get", skill_id="ga4-ga4-debugging-validation", section="GA4 DebugView Setup")` with the selections and findings in the conversation. Confirm the property and web stream independently. Use whichever connection is available.

Answer with the published configuration, the historical count for the selected property and dates, and the next step for following one test transaction in the browser and DebugView. Identify any failed or incomplete reads and quote explicit zeros with their metric.

> Otherwise

## OUTPUT FORMAT (CRITICAL - follow this EXACT structure)

### Health Score: [N]/100 -- [Excellent/Good/Fair/Poor/Critical]

Score bands: 90-100 Excellent | 75-89 Good | 60-74 Fair | 40-59 Poor | <40 Critical

### Summary
| Metric | Count |
|--------|-------|
| Active Tags | N |
| Paused Tags | N |
| Triggers | N (N unused) |
| Custom Variables | N |
| Built-in Variables | N |
| Workspaces | N |

### Category Scores
| Category | Score | Weight | Weighted |
|----------|-------|--------|----------|
| Tag Health | N/100 | 30% | N |
| Trigger Health | N/100 | 25% | N |
| Variable Health | N/100 | 20% | N |
| Workspace Health | N/100 | 15% | N |
| Governance | N/100 | 10% | N |
| **Overall** | | | **N/100** |

### Critical Issues (fix immediately)
| # | Issue | Tag/Trigger | Impact | Fix |
|---|-------|-------------|--------|-----|

### High Priority (fix within 7 days)
| # | Issue | Tag/Trigger | Impact | Fix |
|---|-------|-------------|--------|-----|

### Consent Compliance
| Metric | Value |
|--------|-------|
| Marketing/Ad tags | N |
| With consent gate | N |
| At risk (no consent) | N |
| EEA defaults 'granted' | none / settings + regions |
| Defaults set from Custom HTML | no / tag name |
| CMP on Consent Initialization | yes / no / later trigger |
Tags at risk: [list tag names firing without consent check]

### Tag Inventory
| Tag Name | Type | Trigger | Status | Issue |
|----------|------|---------|--------|-------|

### Remediation Roadmap
**Week 1 (Critical):** [actions]
**Week 2 (High):** [actions]
**Month 1 (Medium):** [actions]
Estimated effort: X hours

## EXECUTION STEPS

### Step 1: Discover containers

> Conditional: if container_id == "all" or not container_id

```
gtm_list_containers()
```
List all containers. Present container names and IDs. Proceed to audit each (or ask user to pick one if many).

> Otherwise

Audit container: [specify container_id]

### Step 2: Run deep audit
For each container to audit:

> Conditional: if focus == "consent"

```
gtm_audit(container_path="CONTAINER_ID", checks=["consent_mode", "consent_defaults"])
```

> Otherwise

```
gtm_audit(container_path="CONTAINER_ID")
```

This returns entity totals, a health score, the checks that passed, and findings per check and severity (`check`, `severity`, `count`, `items`). Without `checks` it runs every check, including `consent_mode` and `consent_defaults`.

### Step 3: Score Tag Health (30% weight)
Start at 100, deduct:
| Issue | Severity | Deduction |
|-------|----------|-----------|
| Tag with no trigger | Critical | -15 each |
| Duplicate tag names | High | -10 each |
| Tag firing on All Pages without filter | Medium | -5 each |
| Deprecated UA/GA3 tags | High | -10 each |
| More than 80 total tags | Low | -5 |

### Step 4: Score Trigger Health (25% weight)
Start at 100, deduct:
| Issue | Severity | Deduction |
|-------|----------|-----------|
| Conversion tag on All Pages trigger | Critical | -20 |
| Unused triggers (no tags reference them) | High | -10 each |
| Duplicate trigger names | Medium | -5 each |

### Step 5: Score Variable Health (20% weight)
Start at 100, deduct:
| Issue | Severity | Deduction |
|-------|----------|-----------|
| Undefined variable referenced in tag | Critical | -20 each |
| Unused custom variables | Low | -3 each |
| More than 50 custom variables | Low | -5 |

### Step 6: Score Workspace Health (15% weight)
Start at 100, deduct:
| Issue | Severity | Deduction |
|-------|----------|-----------|
| Unpublished changes > 30 days old | High | -15 |
| More than 3 active workspaces | Medium | -10 |

### Step 7: Score Governance (10% weight)
Start at 100, deduct:
| Issue | Severity | Deduction |
|-------|----------|-----------|
| Tags without notes/description | Low | -3 per 10 tags |
| Inconsistent naming conventions | Medium | -10 |
| No folder organization | Low | -5 |

### Step 8: Consent compliance check
Use the `consent_mode` and `consent_defaults` findings from Step 2. To re-check consent alone (e.g. after a fix), call:
```
gtm_audit(container_path="CONTAINER_ID", checks=["consent_mode", "consent_defaults"])
```

**`consent_mode`** lists tags without consent settings. Also identify all advertising/marketing tags (Google Ads conversion/remarketing, Meta Pixel, LinkedIn Insight Tag, TikTok Pixel, any tag type containing "ads", "remarketing", "pixel", "conversion") and flag any that could fire without a consent setting or consent trigger condition as GDPR risk.

**`consent_defaults`** checks what tags see before the visitor answers the banner. Zero `consent_mode` findings is not compliance: tags with correct consent settings can still write `_ga`/`_gcl_au` cookies if the default is `granted`. Findings are configuration risks; only a browser test shows cookies actually set. One container can return a critical and a warning `consent_defaults` finding. Read each item's `reason`:
| Item | Severity | Fix |
|------|----------|-----|
| CMP template or Custom HTML `gtag('consent', 'default', {...})` defaults a category to `granted` for EEA visitors (`granted` = setting + region; region `default` = fallback row) | Critical for marketing/ads, warning for statistics/preferences/personalization or a `region_unresolved` entry | Set those defaults to `denied` for EEA visitors (for `region_unresolved`, check the variable first) |
| Consent defaults set from Custom HTML | Critical when `early_google_tags` lists Google tags firing on page load, else warning | CMP or consent mode template on Consent Initialization - All Pages |
| No CMP tag on Consent Initialization, or consent tag on a later trigger | Warning | Move the CMP tag to Consent Initialization - All Pages (skip if the page sets defaults in code above the GTM snippet) |

EEA visitors includes the UK and Switzerland; defaults granted only outside those are fine and not flagged, as are functionality and security storage. Put critical consent items under Critical Issues.

### Step 9: Calculate overall score and compile
```
overall = (tag_score * 0.30) + (trigger_score * 0.25) + (variable_score * 0.20) + (workspace_score * 0.15) + (governance_score * 0.10)
```
Classify all issues by severity (Critical/High/Medium). Generate the remediation roadmap ordered by severity.

## EDGE CASES
- **No containers found**: User may not have GTM access connected. Advise connecting GTM in the Ad Superpowers dashboard.
- **Empty container (no tags)**: Score as 100/100 for tag/trigger/variable health but note the container is unused. Recommend setting up initial tracking.
- **No access to container**: gtm_audit will return a permission error. Advise user to grant read access to the service account.
- **Very large container (100+ tags)**: Scoring still applies but note that large containers inherently have more governance challenges. Recommend splitting into multiple containers by site section.
- **Multiple containers for same site**: Flag potential duplicate tracking risk. Check if the same conversion tags appear in multiple containers.

> Conditional: if focus != "all" and focus

- **Focused audit ([specify focus])**: Only score and report on the [specify focus] dimension. Skip other category scores but still calculate overall health with available data.