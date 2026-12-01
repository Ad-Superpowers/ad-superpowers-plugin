# Symptom checks

Use the account, conversion action and dates from the main audit.

## Missing purchases

1. Identify the collection type. For a website tag, check the Ads destination and its purchase trigger. For an imported key event, verify the GA4 property, event and import. For offline orders, request the source system's redacted import result.
2. Read Ads reporting for the selected action. If the source reports purchases that day, check interaction date versus purchase date, the applicable conversion window, reporting delay, and whether an ad interaction could be attributed.
3. A received test event in Tag Assistant isolates the next investigation to delivery, matching, import or attribution. When the event is absent in the test, locate the first missing step between checkout, event emission and destination.

## Duplicate purchases

Compare a single authorized test purchase against the order system. Record one pseudonymous test order ID and timestamp. Inspect the event sequence on checkout completion and when the confirmation page is revisited. Verify that the transaction ID is stable for that order and unique across distinct orders. Check for multiple implementations sending to the same destination and for separate native and imported actions measuring the same purchase. Report each action's role and counts separately. A duplicate-tag warning is a lead that needs event-level evidence.

## Lost click ID or checkout handoff

Ask the operator to follow the actual landing-page redirect and checkout path in a test session. Check whether auto-tagging is enabled for the advertiser, whether the landing page receives the expected click-ID parameter for the integration, and where it disappears before collection. Check cross-domain linking when checkout uses a different domain. Record presence or absence at each hop without copying identifier values or full URLs. A direct test visit can exercise the tag without having an ad click to attribute.

Record the consent defaults at page load and the update after the user makes their real choice. Inspect the trigger and destination under that choice. A denied or blocked signal can affect what is observable. Do not override the user's choice to make the test pass.

## Enhanced Conversions

Ask the operator to view the selected action's enhanced conversions diagnostics in Google Ads. Record the diagnostic label and its observation date. In the test session, inspect which consent state applied and whether the integration reports that the intended user-provided data fields were present at the conversion. Keep customer identifiers, hashes and raw payloads out of chat. A baseline purchase tag can fire even when its enhanced matching data is unavailable.

## Offline conversion imports

Ask for the intended conversion action, source system, import method, timestamp with offset and the redacted row-level outcome. Check that the upload targeted the action owner and that the test record satisfies the selected import method's identifier and timing requirements. Separate accepted rows, rejected rows and pending jobs. If the source reports a partial failure, identify the failed rows and their error reasons before proposing a retry. For an identifier or hash rejection, check which identifier the method accepts, whether normalization is required for that field and whether hashing happened exactly once at the expected boundary. Verify normalization and hash format using synthetic input. Keep raw identifiers, hashes and full provider payloads out of the report. This diagnosis does not submit or replay uploads.
