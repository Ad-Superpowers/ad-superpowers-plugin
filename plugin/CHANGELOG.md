# Changelog

All notable changes to the Ad Superpowers Claude plugin will be documented in this file.

## [2.7.11] - 2026-12-14

- Inspect Meta catalogs, feed errors and product sets with `meta_catalog_query`.
  The ad launch playbook checks the selected product set before creating a catalog ad.
- Preview and approve changes to catalogs, feeds and product sets with `meta_catalog_create`.
  The catalog optimizer also walks you through product batches with
  `meta_catalog_batch_items` and checks the results for each product.
- Use the Ad Remake skill to plan an original ad in your own brand style based
  on the format of a public example.
- Pilot workspaces can list and configure client monitors with `monitors` and
  `monitors_update`.

## [2.7.10] - 2026-11-30

- Find the Google Ads conversion tracking debugger by asking for the “trackingdebugger”.
  Select the advertiser, purchase action and reporting period once. The guide separates
  the Ads report from checking a single order in Tag Assistant.
- Carry one media file into campaign concepts for Meta, Google Ads, LinkedIn and TikTok.
  The creative refresh command explains how to handle each platform.
- The GAQL guide, ecommerce ROAS optimizer and keyword opportunity finder work with
  report rows and, where enabled, datasets for larger results.
- Trace a missing purchase from the published Tag Manager container to GA4. The consent
  guides and container audit cover consent defaults.
- The getting-started and connection troubleshooting guides lead from a connected
  platform to a first account report.

## [2.7.9] - 2026-11-17

Auction insights advice matches what the Google Ads API allows.

### Fixed

- Auction insights (competitor domains, overlap, position above, outranking share) are not
  available through the Google Ads API. Skills and agents no longer prescribe a GAQL query for
  them: the account's own impression share comes from the API, competitor rows from an Auction
  insights export you download in Google Ads and add to the chat. The export is read as data only.
- Top of page and absolute top rates use the right metrics.
- Campaign naming examples in `meta-campaign-structure-advisor` use hyphens
  (`SCALE-SALES-ACB-NL`); its structure check accepts hyphens and underscores.

## [2.7.8] - 2026-11-16

Agents work in Cowork, skills point at the right skills, and the advice matches what the platforms offer today.

### Changed

- **Agents** no longer limit themselves to a tool list. In Cowork that list left them without any
  Ad Superpowers tool; they now use the tools of the session. The reporting, creative and strategy
  agents say they only read; media-buyer and tracking-specialist confirm every change first.
- **Agents route by outcome**: decide the strategy, decide the creatives, make changes, get the
  measurement right, report what happened. Each says which agent handles the neighbouring requests.
- **Skill references** use the names the plugin publishes (`meta-campaign-structure-advisor`).
- **Skill triggers** name their platform, and each procedure has one owner.

### Fixed

- AI Max for Search is described as the campaign setting it is, including that search term matching
  does not work with Manual CPC.
- Attribution skills offer only the models Google Ads and GA4 still have (data-driven and last click).
- Search Console skills no longer refer to the Mobile Usability report Google retired in 2023.
- URL inspection uses `gsc_inspect_url`.
- The `cross-platform-comparison` command description fits the 500-character limit.

## [2.7.7] - 2026-11-14

Patch release: a shorter README.

### Changed

- **README** leads with what the plugin does, installs through
  Customize → Plugins (the connector is connected separately), says what
  you control, and lists everything the plugin sends and where it goes.
  The outdated Cowork admin route, host matrix and known limitations are
  gone.

## [2.7.6] - 2026-11-14

Patch release: fixes from a review of the agents, commands and skills.

### Fixed

- **Seven commands called tools the wrong way** and stopped before any
  analysis: TikTok reports at an account level that does not exist
  (channel strategy, account health, budget allocation), audience overlap
  with an old Meta query form, anomaly detection with a TikTok grouping
  parameter that does not exist, and buyer personas with a LinkedIn
  demographic parameter that does not exist. Two commands misspelt the GA4
  channel dimension.
- **Creative fatigue scanner** no longer scores Performance Max on asset
  ratings Google removed in API v22; PMax is scored on trends.
- **Auction Insights**: agents no longer prescribe a GAQL query Google does
  not support; they use impression share and ask for a UI export.
- **Five skill descriptions** pointed at skills that do not exist.
- **first-party-data-strategy** matched the cookie and AEM facts elsewhere.

### Changed

- **creative-analyst** runs the creative strategy X-ray instead of grouping
  ads by hand.
- **media-buyer** can act on LinkedIn and TikTok, and plan Meta video ads,
  with your approval before every change.
- **tracking-specialist** asks before changing Tag Manager and asks again
  before publishing.
- **All agents** read your workspace and client context, and can still plan
  from data you give them when an account is not connected.

## [2.7.5] - 2026-11-14

Patch release: listing description and keywords.

### Changed

- **Description** says what the plugin does for agencies and PPC
  specialists, and names every platform it connects.
- **Keywords** cover every channel, advertising and agency terms.

## [2.7.4] - 2026-11-14

Patch release: listing links.

### Added

- **Terms of service, support and documentation links** in `plugin.json`.
  The directory took support and documentation links from the README
  before, which pointed at pages about single features.

## [2.7.3] - 2026-11-13

Patch release: the package follows the Claude plugin directory's rules for
organizations that are not Verified.

### Changed

- **Skills ship with only `name` and `description`** in their frontmatter.
  Three skills listed MCP tools under `allowed-tools` by their bare names,
  which Claude Code does not match to plugin tools, so nothing changes in use.
- **Commands ship with the standard frontmatter keys only.**
- **Skill scripts are no longer in the package.** They run on the Ad
  Superpowers server when a skill calls them, never from the plugin folder.
- **ga4-api-reporting** examples sign in with Application Default
  Credentials, and the CI example uses keyless Workload Identity Federation
  instead of a stored key file.

## [2.7.2] - 2026-11-13

Patch release: the plugin manifest meets the Claude plugin directory checks.

### Fixed

- **`repository`** in `plugin.json` is now the repository URL as a string.
  The directory refused 2.5.1 because it was an object.
- **The plugin folder has its own README**, so the directory can read the
  plugin from `plugin/`.

### Added

- **`privacyPolicyUrl`** in `plugin.json`, a marketplace description, and a
  plugin icon.

## [2.7.1] - 2026-11-05

Patch release: skill metadata within the Agent Skills limit.

### Fixed

- **connection-troubleshooter** has a shorter description (892 characters).
  2.7.0 shipped it at 1137, over the 1024-character limit of the Agent Skills
  format, so a client that enforces the limit could skip the skill.

## [2.7.0] - 2026-11-03

Minor release: getting started in the chat. This release ships 61 MCP tools
and 124 skills; the command and agent counts are unchanged.
`meta_create_lead_form` and `spend_overview` are counted but listed only
once they are switched on; lead forms wait for Meta's approval.

### Added

- **`get_started`.** A read-only tool for a new workspace: it returns which
  platforms are connected, the one next step with its link, and a first
  question to ask once an account is connected.
- **`getting-started` skill.** The same steps and first questions as a skill,
  for any client.

### Changed

- **Every platform tool is listed.** Tools no longer disappear while a
  platform is not connected. A tool for a platform that cannot be used yet
  answers `platform_not_connected` with what to do: connect, reconnect or
  enable an account, and the link to the integrations page.
- **connection-troubleshooter** now explains that answer instead of missing
  tools.

## [2.6.0] - 2026-10-26

Minor release: Meta lead forms. This release ships 60 MCP tools; the skill,
command and agent counts are unchanged.

### Added

- **Meta lead forms (Instant Forms).** `meta_create_lead_form` creates a lead
  form on a Facebook Page: questions, intro screen, privacy policy, consent
  checkboxes and a thank-you screen. `meta_query` lists a Page's forms with
  `entity_type="lead_forms"`, and `meta_create_ad` attaches a form to an image
  or video ad with `lead_gen_form_id`. Lead forms need Meta's
  `pages_manage_ads` permission and are switched on once Meta has approved it
  for Ad Superpowers; until then the tool is not listed and `meta_query`
  answers `feature_unavailable`.

## [2.5.1] - 2026-10-25

Patch release: measurement guidance that treats every ad platform the same
way, plus two fixes that landed after 2.5.0. This release ships 59 MCP tools;
the skill, command and agent counts are unchanged.

### Changed

- **One date window for every platform.** The commands that compare platforms
  (performance forecaster, cross-platform comparison, budget allocation
  planner, incrementality test designer, client discovery) now pass the same
  start and end date to every platform. Three of them asked Google Ads for
  `LAST_90_DAYS`, a date range Google Ads rejects, and the cross-platform
  comparison fixed Meta and Google at 30 days whatever period was chosen.
- **No platform-specific multipliers on reported numbers.** The performance
  forecaster no longer lowers expected ROAS per platform; platform uncertainty
  now widens the range only. The cross-platform comparison no longer adds 20 %
  to Meta alone, and the LinkedIn revenue attribution skill no longer
  multiplies self-reported LinkedIn by 2 to 3. Modelled factors in the
  attribution reconciler and the LTV/CAC framework are shown as labelled
  estimates beside the reported numbers, never in their place.
- **Totals cover spend only.** The forecaster, the monthly executive summary,
  the e-commerce ROAS optimizer and the onboarding report template keep
  conversions, revenue, ROAS and CPA per platform, because each platform
  counts them its own way. A blended ROAS comes only from one common revenue
  source (GA4 or the shop) and is labelled as such.
- **GA4 is a common yardstick, not the source of truth,** for cross-platform
  comparisons: in the cross-platform comparison and monthly summary commands,
  the attribution reconciler, the TikTok attribution guide and four GA4
  skills.
- **Fixed budget splits are starting points.** The 70/30 Google/Meta split,
  the scenario splits in the budget planner and the per-channel LTV indices
  are labelled illustrative; recommendations rest on the client's own results
  per platform.

### Fixed

- **Creative strategy hub** (`meta-creative-diversification-generator`): the
  hook rate counts video-only ads and says how many ads that mix images and
  video it leaves out; the M0 share is split into listed but unlabelled,
  below the list, and creative not read; and the snapshot keeps each
  motivator's name on a `CODES` line, so the next audit knows what M1 means.
- **`media-buyer` agent:** `ARCHIVED` cannot be undone at Meta, so the agent
  pauses to stop delivery and archives only on an explicit request, with
  `confirm_archive=True` and `confirm_archive_id` set to the entity id.

## [2.5.0] - 2026-10-23

Minor bump for the creative strategy hub, one new MCP tool and five weeks of
skill corrections. This release ships 59 MCP tools; the skill, command and
agent counts are unchanged.

### Added

- **Creative strategy hub** in `meta-creative-diversification-generator`. The
  skill now ships `scripts/creative_map.py` and its references. It builds an
  x-ray of a Meta account's creative mix (spend concentration, effective
  creatives, freshness, formats per ad set), maps the creatives on a
  motivator × angle grid with a gap quadrant, plans the next batch as one-line
  briefs, and reads each cell back after a new wave has run.
- **A fixed report outline** in the same skill: header, integrity, x-ray,
  grid, per angle, three opportunities, next batch and briefs, warnings and
  sources, in that order. Confirmed creative labels can be carried to the next
  audit through the client profile snapshot.
- **`spend_overview`**: spend per account per platform in one call.

### Changed

- **Unsourced claims removed** from the Meta skills and agents, among them a
  fixed minimum number of creative variations attributed to Meta, which Meta's
  own guidance does not give. Rules of thumb are marked as rules of thumb, and
  tool instructions follow the current server, for example the fields Meta
  requires when a campaign is created.
- **Meta measurement checks through `meta_query`**: six Meta skills read Event
  Match Quality, match keys, deduplication and freshness per web event with
  `entity_type="dataset_quality"`, and the catalog skill reads Meta's
  content-id match check with `pixel_da_checks`, where they used to send the
  reader to Events Manager. The ad launch playbook now says what
  `facebook_only=true` does: it sends no Instagram identity, but only the ad
  set's placements keep an ad off Instagram.
- **The README describes the write controls as the server applies them**: new
  Meta and TikTok campaigns and ads start paused, new LinkedIn campaigns and
  ads start as drafts, and a workspace owner can make the workspace or a single
  member read-only. ChatGPT setup points to the published plugin.
- **GA4 reporting**: the default report limit is 2,500 rows, and an oversized
  report is cut at a row boundary.
- **Client context onboarding**: attention points can hold up to 10,000
  characters.

## [2.4.1] - 2026-09-17

### Changed

- Align media instructions with private staging for images up to 20 MB and
  videos up to 500 MB at Meta, TikTok, LinkedIn and Google Ads under current
  workspace and destination-account permissions.
- Restore the local MP4 staging recipe for Meta, including an explicit
  same-stage processing-status check before use. Preserve stop-and-inspect
  behavior for uncertain attempts and separate authorization for ad creation.
- Replace obsolete preview and unresolved-route notices. Keep acceptance,
  readiness and ad approval distinct; record the observed empty daily retention
  recurrence without claiming sustained throughput or every day's execution.

## [2.4.0] - 2026-09-10

### Changed

- Document private staging, client file/HTTP requirements, exact 20 MB image
  limits, source confidentiality and same-stage recovery. Upload admission
  remains closed; installing this plugin does not enable a pilot.
- Report production acceptance of 500 MB videos at TikTok and Google Ads.
  Meta and LinkedIn large-video failures remain unresolved, and the unavailable
  Meta staging recipe is withdrawn. Acceptance is not ad approval.
- Align creative-refresh and ad-launch instructions with the upload guide and
  require separate authorization before creating or activating advertisements.
- Include the current source's bounded Ad Library research guidance and
  operator-enabled Merchant label pilot notice. Neither enables access merely
  by installing the plugin; competitor spend is not inferred from ad counts.
- Refresh generated tool metadata from the current server source.

## [2.3.1] - 2026-08-28

### Fixed

- **Removed the stale "15 writes/hour per account" claim** from the
  `meta-ad-launch-playbook` and `meta-media-upload-guide` skills. That invented
  cap was removed from the server on 2026-06-16; writes are governed by Meta's
  own documented rate model, which the server mirrors — batches need no
  self-imposed pacing, and a throttled write returns an explicit error to back
  off on. The matching MCP tool descriptions were corrected server-side in the
  same change.

## [2.3.0] - 2026-08-07

Minor bump for the tools added since 2.2.0, and for the source-claim corrections
the release compiler blocks on. This release ships 51 MCP tools; the skill,
command and agent counts are unchanged.

### Added

- **Eleven MCP tools, 40 to 51.** `meta_ad_plan` and `meta_ad_execute` (the
  plan-then-confirm route for a Meta ad change), `tiktok_manage`,
  `tiktok_upload`, `skill_update` and `workflow_update` (create and edit custom
  skills and workflows), and `linkedin_manage` (create, update, pause and delete
  LinkedIn campaign groups, campaigns and creatives, gated on a fail-closed
  EU political-advertising declaration), plus read-only
  `merchant_list_accounts`, `merchant_query`, `merchant_get_report`, and
  `workspace_info` for active-workspace and credential-binding visibility.
  Per-platform totals in
  `src/mcp/tool_counts.py` move from meta 12 to 14, TikTok 7 to 9, LinkedIn 4
  to 5, Merchant Center 0 to 3, workflows 1 to 3 and skills 1 to 2. No tool
  was removed or renamed.
- **`tiktok_upload` puts an image or video into an advertiser's ad asset
  library** and returns the id an ad creative needs. Images go by base64 (max
  4 MB raw, an MCP transport limit rather than TikTok's) or by public URL;
  video is URL-only. A video upload also returns candidate cover image ids,
  which a `SINGLE_VIDEO` creative requires. Uploads are gated on the Creative
  Management permissions, a different branch of TikTok's permission tree from
  the campaign write scopes.

### Fixed

- **The marketplace README claimed a ChatGPT listing that does not exist.**
  Ad Superpowers has not been published there. The ChatGPT section now describes
  the custom-connector route it actually supports.
- **Three skills named tools this release does not ship.**
  `client-onboarding-checklist` referenced `linkedin_get_insights`; the tool is
  `linkedin_get_analytics`. `ad-launch-playbook` and `catalog-optimizer` both
  referenced a Meta catalog tool that stays gated off, so neither points at it
  any more.

## [2.2.0] - 2026-07-23

Minor bump for the tools and skills added since 2.1.7, and for count corrections in
the plugin description. Cut ahead of the Claude directory submission so the published
version matches what actually ships.

### Added

- **3 MCP tools, 37 to 40.** `gtm_list_entities` (Google Tag Manager entity paths, IDs
  and fingerprints), `meta_wire_pages` (wire a client's Meta Page and Instagram
  account), and `tiktok_list_advertisers`. Per-platform totals in
  `src/mcp/tool_counts.py` move from meta 11 to 12, Google Tag Manager 3 to 4, and
  TikTok 6 to 7. No tool was removed or renamed.
- **4 skills, 116 to 120.** `connection-troubleshooter` (diagnose a platform that will
  not connect or has gone quiet), `page-instagram-connector`,
  `client-context-onboarding`, and `ad-launch-playbook`.

### Fixed

- **The plugin description claimed 8 platforms while listing 7.** It has always been
  the same 7: Meta, Google Ads, GA4, Search Console, LinkedIn, TikTok and Google Tag
  Manager. No platform was added or dropped, the count was simply wrong.
- **Command count is now split honestly.** Previously "35 workflow commands", now
  "29 workflow commands plus 6 utility commands". The total is unchanged at 35; 6 of
  them were never workflows.
- Generated counts are cross-checked against the `@mcp.tool()` decorators in CI, so a
  tool added without updating the totals now fails the build.

## [2.1.7] - 2026-06-13

### Added

- **`clients` and `clients_update` are live** (35 to 37 MCP tools). Client records
  carry structured channel targets, a metric plus value plus Meta action type, with
  support for multiple targets and a primary pointer.

## [2.1.6] - 2026-04-08

### Fixed

- **Commands are slash-only and are never auto-triggered.** A command whose
  frontmatter allowed model invocation could fire without the user asking for it.

## [2.1.5] - 2026-04-08

### Changed

- **The AdSuperpowers repo is now the sole source of truth for the published plugin.**
  Everything is generated by `scripts/build_plugin.py --unified`, and the published
  repository is never hand edited, so the two cannot drift apart. The build validates
  skill and agent names, directory and frontmatter agreement, allowed frontmatter
  keys, agent colours and name collisions, and fails on any violation.

## [2.1.4] - 2026-04-07

### Changed

- **Repository renamed from `Ad-Superpowers/claude-plugin` to `Ad-Superpowers/ad-superpowers-plugin`.** The old name was too generic and risked collisions if/when this plugin is submitted to the official `anthropics/claude-plugins-official` marketplace — every plugin in that registry needs a distinctive repo name for discoverability. Also avoids any trademark concerns with using "claude" in the plugin's own repository name. GitHub automatically redirects the old URL, so existing installations and `git clone`s continue to work. **New installs should use the new name:**
  ```
  /plugin marketplace add Ad-Superpowers/ad-superpowers-plugin
  /plugin install ad-superpowers@ad-superpowers
  ```
  Users who already have the plugin installed don't need to take any action — GitHub's redirect handles existing references. Updates to `plugin.json` (`"repository"` field) and `README.md` (install instructions, Cowork sync path).

## [2.1.3] - 2026-04-07

### Changed

- **Agents now invoke bundled skills via the built-in `Skill` tool instead of the MCP `skill` tool.** The MCP `skill` tool is designed for custom user skills stored in the SaaS backend database (a Pro+ feature) — the 115 bundled plugin skills are shipped on disk and loaded natively by Claude Code's progressive-disclosure skill runtime. Using the MCP round-trip for bundled skills added latency, required authentication, and was conceptually wrong per the Claude Code plugin architecture. Changes:
  - Removed `mcp__plugin_ad-superpowers_ad-superpowers__skill` from the `tools:` list of all 5 agents (`media-buyer`, `reporting-agent`, `creative-analyst`, `marketing-strategist`, `tracking-specialist`).
  - Added the built-in `Skill` tool to the `tools:` list of all 5 agents.
  - Renamed "Finding the right skill" section to "Using skills" in each agent body and rewrote it to invoke skills directly via `Skill(skill="ad-superpowers:<skill-name>")`, documenting that Claude Code auto-surfaces skill metadata at session start so agents don't need to search the backend.
- The MCP `skill` tool remains available at the workspace level for users who want to manage custom user skills (Pro+).

## [2.1.2] - 2026-04-07

### Requirements

- **Claude Code `2.1.74` or newer is required** for the 5 bundled agents to access MCP tools. Earlier versions hit upstream bug [anthropics/claude-code#21560](https://github.com/anthropics/claude-code/issues/21560) where plugin-defined subagents do not inherit MCP server registrations from the plugin's `.mcp.json`. Anthropic shipped the fix in `2.1.74`. Live-verified against this plugin on `2.1.92` (2026-04-07): `reporting-agent` returns all 16 expected MCP tools and successfully calls `meta_list_ad_accounts`.

### Changed

- **Removed non-standard `skills:` frontmatter from all 5 agent definitions** (`media-buyer`, `reporting-agent`, `creative-analyst`, `marketing-strategist`, `tracking-specialist`). Symptom: `media-buyer` dispatch on Sonnet consistently failed with `Prompt is too long` in under 1 second with 0 tool uses, before the model ever saw the user's prompt — even after stripping the body to 790 bytes with minimal tools. Root cause: Claude Code resolved each skill name in the `skills:` list to its full `SKILL.md` content at session start and bundled them into the in-memory agent definition. For `media-buyer` with 50 listed skills (~878 KB / ~220K tokens), this exceeded Sonnet's 200K context window. Opus (1M context) confirmed the bloat (376K tokens at dispatch, 4× reporting-agent's 110K baseline). Fix: replaced the eager-load `skills:` frontmatter with a concise "Finding the right skill" section in each agent body that instructs the agent to discover skills at runtime via `skill(action="search", query=...)` → `skill(action="get", skill_id=...)` — the progressive-disclosure pattern skills were designed for. Agents still reference skill domains in hints so auto-discovery remains effective. Verification of this fix requires a Claude Code session restart (agent definitions are cached in-memory at session start; mid-session file edits are not picked up). Phase 5 of the Round 3 smoke test will re-verify in a fresh session.

### Fixed

- **`seed_workflows.py` auto-activation now reactivates previously-deactivated workflows.** The Phase 3 query was selecting all `UserWorkflowActivation` records regardless of `is_active`, so users who had workflows deactivated (via dashboard or slug renames) were silently skipped on re-seed. Replaced the SELECT + INSERT pattern with a PostgreSQL UPSERT (`ON CONFLICT DO UPDATE`) that resets `is_active=True` and clears `deactivated_at`. Verified against production: the affected account went from 13 active / 29 inactive → 42 active / 0 inactive after the fix. Backend commit: `94a3f22`.
- **Meta tools no longer abort parallel batches on upstream API errors** (Issue #17). All 7 Meta tool functions (`meta_list_ad_accounts`, `meta_query`, `meta_get_insights`, `meta_get_creatives`, `meta_update`, `meta_create_ad`, `meta_duplicate`, `meta_create`) now wrap their `MetaAPIError` sites in try/except blocks and return structured `{found: false, error, hint}` (reads) or `{success: false, error, hint}` (writes) responses via two new helper functions, `_meta_read_error` and `_meta_write_error`. Previously, a bad entity_id, deprecated creative spec, or permissions issue would raise — FastMCP wrapped that as `Internal error: ...` which Claude Code treats as a hard failure and cancels every sibling parallel call in the same batch. This fixes the same architectural issue v2.1.1 fixed for TikTok in `123e40c`. Hints are deliberately specific (e.g., the `meta_duplicate` hint explicitly names the 191x100 image_crop deprecation and recommends `meta_create_ad` as the workaround). Backend commit: `123e40c`.

### Documentation

- README "Claude Code" install section now states the minimum Claude Code version requirement (`2.1.74`) with a link to the upstream issue.

## [2.1.0] - 2026-04-04

### Added

- **17 new expert skills** filling platform coverage gaps:
  - LinkedIn (+4): ABM targeting strategy, content strategy, lead scoring framework, campaign scaling guide
  - TikTok (+4): Spark Ads strategy, hook optimization guide, shopping ads guide, audience strategy
  - GTM/Tracking (+4): tracking plan builder, conversion setup guide, server-side tagging guide, consent mode guide
  - Cross-Platform (+5): e-commerce funnel optimizer, LTV/CAC modeling, experiment design, client onboarding, local business guide
- **4 new workflow commands**: new-client-launch, ecommerce-health-check, b2b-pipeline-review, quarterly-business-review
- Injected new skills into agent `skills` fields for deeper expertise

### Removed

- 4 redundant skills consolidated: meta-full-funnel-designer, meta-prompt-engineering-library, google-ads-gaql-query-guide, google-ads-pmax-asset-group-optimizer

## [2.0.0] - 2026-04-04

### Changed

- **Consolidated 9 agents into 5 focused specialists** — clearer domains, no overlap:
  - `marketing-strategist` — Strategy, competitive analysis, channel selection, personas
  - `media-buyer` — Campaign execution, budgets, bidding, audiences, scaling, troubleshooting
  - `creative-analyst` — Creative fatigue, A/B tests, refresh strategies
  - `reporting-agent` — Structured performance reports
  - `tracking-specialist` — GTM audits, conversion tracking, SEO vs SEA analysis
- All agents now include `tools` field (principle of least privilege)
- All agents now include `skills` field (platform-specific expertise injected at startup)

### Removed

- Removed 4 overlapping agents: `campaign-auditor`, `campaign-builder`, `budget-optimizer`, `audience-strategist`, `seo-sea-analyst`, `gtm-specialist`, `performance-marketing-agent` (functionality absorbed into the 5 specialists)

## [1.1.0] - 2026-04-03

### Added

- **5 new specialized agents** for focused advertising tasks:
  - `campaign-auditor` — Comprehensive account audits with structured scoring
  - `creative-analyst` — Creative fatigue detection and refresh strategies
  - `budget-optimizer` — Cross-platform budget allocation and pacing
  - `reporting-agent` — Structured performance reports (weekly, monthly, executive)
  - `seo-sea-analyst` — Organic vs paid search overlap and cannibalization analysis
- Updated `performance-marketing-agent` with color coding

## [1.0.0] - 2026-04-03

### Added

- **Unified plugin** combining all 8 platform modules into a single installable plugin
- **98 expert skills** (v2.0) across Meta Ads, Google Ads, GA4, LinkedIn Ads, TikTok Ads, Google Search Console, Google Tag Manager, and cross-platform strategy
- **26 workflow commands** for performance reviews, audits, creative analysis, budget planning, and reporting
- **1 specialized agent** for performance marketing analysis
- **29 MCP tools** via `mcp.adsuperpowers.ai/v1` for direct API access to all platforms
- OAuth authentication for all 8 platforms via the Ad Superpowers dashboard
- Safety confirmations: campaigns create paused, budget changes require approval

### Platforms

| Platform | Skills | Tools |
|----------|--------|-------|
| Meta Ads (Facebook/Instagram) | 23 | 8 |
| Google Ads | 32 | 4 |
| Google Analytics 4 | 18 | 2 |
| Google Search Console | 2 | 3 |
| Google Tag Manager | 1 | 3 |
| LinkedIn Ads | 7 | 4 |
| TikTok Ads | 6 | 6 |
| Cross-Platform | 9 | — |
