# Interpreting conversion reports

## Worked example

An advertiser selects its website Purchase action and a completed seven-day window. The action is enabled and primary. A complete campaign report for that action returns two rows:

| Campaign | Conversions | All conversions |
|---|---:|---:|
| A | 2 | 3 |
| B | 1 | 1 |

Report **3 Conversions** and **4 All conversions**, attributed in the selected interaction-date window. These columns overlap. A single browser checkout has not been observed. The next step for a firing question is a test order in Tag Assistant.

## Other outcomes

| Observation | What to report |
|---|---|
| A returned row has Conversions 0 and All conversions 2 | Quote both values and inspect which actions count in the campaign's goals. |
| The selected action exists and a successful campaign report returns no rows | No reported rows for this action and period. Google Ads can omit all-zero rows. Check a longer completed window or test the implementation. |
| The response has another page | Fetch the next page with the same query and account, or label the result partial. |
| The agency can read Ads but cannot read GTM | Report the Ads evidence and request the published container or a Tag Assistant test from the site operator. |
| The requested advertiser is missing or the Ads read is rejected | Mark Ads unavailable. Keep independently available evidence from the intended site separate. |

Google Ads API documentation: “Enable conversion tracking in your Google Ads conversion account” and “Conversion reporting” (Google for Developers).
