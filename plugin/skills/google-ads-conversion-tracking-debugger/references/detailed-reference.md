# Comparing GA4 and Ads, and observing one checkout

## GA4 and Ads describe different populations

Record the advertiser's time zone, GA4 property's time zone, date window, event name and conversion action resource. GA4 eventCount for purchase can include direct, organic and paid visitors. The campaign report in the main skill attributes conversions by ad-interaction date. If comparing purchases by occurrence date, select an appropriate conversion-time metric and label the date basis. Review the source, attribution model, lookback window and counting settings before interpreting a difference. The same percentage difference can have different causes on different accounts.

For an imported action, verify the GA4 key-event name, linked Ads account and imported action. If a native Ads action and a GA4 import measure the same checkout, compare them individually. Only a matched test purchase with consistent, consented evidence can establish whether this purchase appeared at successive steps.

## Tag Assistant and the live version

1. Confirm the site's container ID and the published version. GTM Preview can load unpublished changes; record the version under test. When observing the live site, distinguish its deployed tag from any preview-only fix.
2. Connect Tag Assistant to the checkout, preserve the actual consent state and run an authorized test transaction. Follow any redirect to checkout and the return to the confirmation page.
3. Select the purchase event. Inspect the firing and blocking reasons for the relevant tag, destination ID/label or measurement ID, and the resolved test transaction ID, value and currency. If no purchase event was emitted, inspect the checkout's data layer at order completion. If it fired twice, compare timestamps, order IDs and destinations.
4. State what the operator observed. Browser blockers, consent choices, server-side forwarding and offline imports affect what is visible in a browser. Use the integration's own downstream evidence for the remaining step. Request redacted observations only.

[Preview and debug containers](https://support.google.com/tagmanager/answer/6107056)
