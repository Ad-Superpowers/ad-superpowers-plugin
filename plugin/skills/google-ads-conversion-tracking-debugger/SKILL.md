---
name: google-ads-conversion-tracking-debugger
description: "This skill should be used when the user asks to \"debug conversion tracking\", \"open the Google Ads trackingdebugger\", \"fix missing conversions\", \"resolve duplicate conversions\", \"troubleshoot tag not firing\", or asks whether Google Ads is recording purchases, including GA4 imports, Enhanced Conversions and offline imports. Do NOT use for: initial conversion tracking setup (use google-ads-conversion-tracking-setup), Meta conversion issues, GA4-only event debugging (use ga4-debugging-validation)."
---
# Conversion Tracking Debugger

Answer the advertiser's question in three parts: which conversion action is configured, what Google Ads attributed to it, and whether the intended event actually fired. Work read-only. Give the evidence and the next check for each part. The steps here also work in a Library copy without reference files.

## Select the account, goal and period

In a connector-only chat, open this built-in guide with `skill(action="get", skill_id="google-conversion-tracking-debugger")` if needed. Call `google_ads_list_accounts()`. Confirm the advertiser and its ten-digit customer ID (remove display dashes), the business event (for example a completed purchase), and the inclusive start and end dates in the account's time zone. Reuse an unambiguous account already selected by the user. If multiple advertisers match, show their names and customer IDs and wait for the user to select one before any account-specific read. Choose the advertiser that ran the ads when it sits under a manager.

If the advertiser is absent or access is denied, report which read failed and ask the user to confirm workspace, account selection and read access. A Library platform label conveys the skill's subject. Only a successful account read establishes usable access. Never substitute another client. Continue any independently authorized checks for the intended site, and mark Ads evidence unavailable.

## Identify the conversion action

Use the selected customer ID in both the configuration and reporting steps. The JSON blocks are arguments for `google_ads_run_gaql`. Replace the angle-bracket placeholders with the selected ten-digit account ID, ISO dates, and resource returned by the configuration read.

```json
{
  "customer_id": "<customer-id>",
  "query": "SELECT conversion_action.resource_name, conversion_action.name, conversion_action.category, conversion_action.type, conversion_action.status, conversion_action.primary_for_goal FROM conversion_action"
}
```

Check the returned rows for the intended name, category and collection type. Before treating a match as unique or missing, pass each `next_page_token` as `page_token` with the same account and query. A partial list or failed read leaves the selection unresolved. If two actions represent the same purchase (for example a native website tag and an imported GA4 event), show them separately and confirm which to investigate. Keep the exact returned resource name, including its owning customer. An enabled action is configuration evidence. A primary action can contribute to bidding depending on the campaign's goal settings.

If a complete read has no matching action, check whether the advertiser uses a separate conversion owner. Query `SELECT customer.conversion_tracking_setting.google_ads_conversion_customer FROM customer` on the advertiser. If it identifies another account, inspect that owner's configuration only with authorized access to that account. If access is missing, request the owner's action details and mark configuration unverified. Keep the performance query on the original advertiser.

## Read reported conversions for that action

Use ISO dates and the exact resource name of the selected action. The following report uses ad-interaction dates. Its totals answer how many conversions Ads attributed to the selected interactions, which can differ from the count of orders placed on those calendar dates.

```json
{
  "customer_id": "<customer-id>",
  "query": "SELECT campaign.id, segments.conversion_action, metrics.conversions, metrics.all_conversions FROM campaign WHERE segments.date BETWEEN '<start-date>' AND '<end-date>' AND segments.conversion_action = '<action-resource>'"
}
```

Sum each metric across returned campaigns for this action only. “Conversions” and “All conversions” are separate columns. Follow `next_page_token` with the same account and query before reporting totals. If a dataset is returned, use google-ads-gaql-query-guide. Label incomplete results as partial. Report an explicitly returned zero as zero, an empty successful response as “no rows returned for this action/period”, and a denied or failed read as “unavailable”. Google Ads can omit all-zero rows. Recent data and conversions with a long delay can still change.

## Inspect the implementation where available

- **Expected native Ads destination.** For a direct website conversion, read the selected action's tag setup with `google_ads_run_gaql` on the authorized configuration account. Pass its ten-digit ID as `customer_id`. Use `SELECT conversion_action.id, conversion_action.tag_snippets FROM conversion_action WHERE conversion_action.id = <action-id>`, replacing the placeholder with the numeric suffix of the selected action resource. Extract only the destination ID/label for comparison. Keep snippet contents out of the report. If the expected label is unavailable, ask the operator to read it from the selected action's tag setup in Google Ads and mark the comparison pending.
- **Published GTM container.** For either a direct Ads tag or a GA4 web event, inspect GTM when accessible, even if GA4 property access is missing. For the published-container review, use gtm-container-auditor. In a connector-only chat call `skill(action="get", skill_id="cross-gtm-container-auditor")` when you need the full check. Call `gtm_list_containers()`, identify the matching web container and use its returned `id` (the accounts/…/containers/… path) as `container_path`. If more than one could apply, ask the user. Run `gtm_audit(container_path=container_path, checks=["conversion_linker", "duplicates", "paused_tags", "consent_defaults"])` without a workspace override. Then read `gtm_list_entities(container_path=container_path, source="live", types=["tag", "trigger"], include_config=True)`. Follow pages while `has_more` is true until you can identify the relevant tag and triggers. Match the native tag's destination against the ID/label above, or identify the GA4 tag's event name and measurement destination for an import. Check the purchase trigger, blocking triggers, paused state and consent settings. Record the live version and unresolved variables or failed checks. A missing dedicated conversion linker deserves inspection of the installed Google tag and deployment.
- **GA4 import or comparison requested.** If available, call `ga4_list_properties()`, choose the matching property, then `ga4_run_report(property_id=property_id, metrics=["eventCount"], dimensions=["eventName"], event_name=event_name, start_date=start_date, end_date=end_date)` for the exact GA4 event (often `purchase`). This counts GA4 events from all sources in that property. Check the property time zone, key-event/import mapping and attribution basis before comparing with Ads. For detailed event validation, use ga4-debugging-validation (`skill(action="get", skill_id="ga4-ga4-debugging-validation")`). For an import, verify the GA4 event in the browser and inspect its Ads import path. If GA4 access is missing, report any GTM configuration you observed and leave the property report and import linkage unverified. A direct Ads purchase tag is unnecessary for this path.
- **Ads only, or an optional read fails.** Finish the Ads report. Identify the missing container, property, account permission or live version. For a hardcoded tag, inspect the site's Google tag in Tag Assistant. For an offline import, request the redacted import result for a known test record.

## Verify one event and report the result

For a website purchase or GA4 web import, ask the operator to connect Tag Assistant to the intended site and run an authorized test checkout with a fresh test order ID. Use the actual consent choice. Check the purchase event sequence, intended destination, transaction ID, value and currency. For a direct Ads tag, inspect the matched tag and its firing or blocking reason. For a GA4 import, inspect the GA4 purchase and, if available, the matching event in DebugView. A browser firing confirms the observed test session. Attribution of a purchase to an ad interaction is a separate result. If the browser test has not been performed, label it pending and give this exact next step. For offline, phone or app actions, use the actual collection path: request a redacted import row result, a test call record with the configured qualification criteria, or a test app event in the linked analytics source. Record any remaining matching or attribution check.

When opening a follow-up skill, carry forward the selected advertiser ID, action resource, dates and findings in the chat. Ask only for a missing container, property or other unresolved choice.

Return the account, action and period, then one row per finding:

| Check | Evidence to cite | Result and next step |
|---|---|---|
| Configuration | Action name, resource, type, status, primary/secondary | Does it measure the intended event? Name any ambiguity. |
| Ads reporting | Account, dates, action, both metrics, completeness | Give observed counts or the precise reason they are unavailable. |
| Implementation | Live GTM version and trigger, GA4 property/event, or chosen import path | State what was inspected and what remains to check. |
| Test event | Operator's browser, app, call or import observation | State what happened in this test, or give the pending verification. |

## Optional troubleshooting detail

Use [symptom checks](references/decision-trees.md) for missing or duplicate purchases, lost click IDs, Enhanced Conversions and offline errors; [measurement and browser checks](references/detailed-reference.md) for GA4 discrepancies and Tag Assistant; [report examples](references/api-patterns.md) for interpreting returned values. In a chat or personal copy, get the built-in skill with `skill(action="get", skill_id="google-conversion-tracking-debugger", include_references=true)` and open the named file in `references`. If it is unavailable, continue with the account, report and Tag Assistant checks above.
