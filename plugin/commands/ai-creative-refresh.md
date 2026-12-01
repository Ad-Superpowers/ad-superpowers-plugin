---
description: "Build a brief from Meta performance or bring your own creative. Prepare one image or video for selected Meta, Google Ads, LinkedIn and TikTok accounts and track each upload, media ID and non-serving campaign concept through review."
disable-model-invocation: true
---

> **Platforms:** meta, google_ads, linkedin, tiktok
> Included in trial and paid plans. Your existing quota and permissions still apply.
> 
> This command requires the Ad Superpowers MCP connector to access your ad account data.
> Connect at https://app.adsuperpowers.ai if you haven't already.

# Creative Refresh

Prepare a creative brief from Meta performance, or start with the user's existing brief or finished media. Take one approved JPEG, PNG or MP4 to the selected Meta, Google Ads, LinkedIn and TikTok accounts. Return one campaign concept and its verified status per destination.

## Execution Steps

### Step 1. Select the scope

Ask which accounts are destinations and which campaign, ad set or group each concept is for. List the relevant accounts and show names with exact IDs. The optional Meta audit account (select if needed) is a source of performance evidence. Select it as an upload destination only if requested. A client without Meta can start with a brief or file. For an existing upload or unfinished run, start at step 3 with its checkpoints.

### Step 2. Build or use the brief

For a requested Meta audit, use the selected source account. Call `meta_get_creatives` with scope="account", or with scope="campaign" and the selected campaign ID (ask if a campaign was requested). With `meta_get_insights`, compare two adjacent seven-day periods at ad level using actual calendar dates in the account time zone. Match ad IDs and inspect spend, impressions, frequency, CTR, CPM and the objective's outcome. Separate low-volume or missing evidence from observed deterioration. Inspect a top performer's creative before describing its style.

For a fatigue audit, show the top performers (ad ID/name, CTR, CPC, ROAS where measured, impressions and days delivering) and candidates for refresh (weekly frequency, CTR and CPM change, age and evidence). For comparable weeks with enough delivery, the playbook's triage score adds 30 points for frequency above 4/week, 25 for a CTR decline above 15%, 25 for a CPM increase above 25% and 20 for over 14 days delivering. Flag 30–49 for review and 50+ for priority review. Show missing inputs and use the account's objective and history to interpret the score. Creative creation time alone cannot establish days delivering. Agree a brief covering the offer, audience, visual hook, copy and destination placements. Use 4:5 as a proposed aspect ratio and 2 as the proposed number of variations. If the brief is the deliverable, stop here. Otherwise wait for the user's file, existing destination media ID or approved direct URL. Production of new artwork happens in the user's chosen client or design tool.

### Step 3. Prepare the media in each selected account

Open **Prepare the selected destinations** in the meta-media-upload-guide skill. Reuse the brief and any saved checkpoints. In the connector call:

```python
skill(action="get", skill_id="meta-media-upload-guide", section="Prepare the selected destinations")
```

Follow the account rows in that section. Verify file and client PUT capability before reserving. With a local file, make a separate `assets_stage` reservation, private client PUT, platform finalization and account-scoped read-back for each approved destination. An existing library ID, a supported direct URL or a manual handoff can also complete a row. Record refusals and continue independent accounts. Resume with the saved stage, media and concept IDs. For Google video obtain the chosen channel and PUBLIC/UNLISTED visibility before upload, then verify processing and the separate Ads asset association. Wait for readiness or the required creative inputs before attaching media.

### Step 4. Review and attach the concept

Show each parent, verified media, copy, click target and proposed non-serving status. For a Meta row, verify the ad set (select in this account). Review the proposed headline (from brief), body (from brief), click target (select for this ad type) and CTA (LEARN_MORE).

### Attachment approval

With attachment approval, use the guide's platform-specific gates and read-backs. Meta uses `meta_create_ad` with status="PAUSED". A LinkedIn inline DRAFT also publishes a dark post and requires permission for that post. For an upload-only request, keep the proposed association local. An uncertain attachment needs reconciliation on that account.

## Output Format

| Platform / account | Stage / PUT | Media ID / latest observation | Parent / concept ID / verified status | Missing input or approval |
|---|---|---|---|---|

## Edge Cases

If the audit finds no fatigue, report that result and let the user decide whether to refresh. With no file or no PUT capability, keep each new upload manual and provide the destination-specific next step. Give every selected destination a row, including pending processing, refusal or manual work. An upload receipt may precede a ready asset. A linked concept needs its own evidence. End at review. Activation (including Meta via `meta_update()`) and spend require a separate explicit instruction.