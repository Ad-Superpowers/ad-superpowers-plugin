---
name: getting-started
description: 'Use when someone is new to Ad Superpowers, asks "how do I get started?", says "nothing is connected", or wants their first answer about an ad account. Guide them from connecting a platform to reading their own data. For a broken connection use connection-troubleshooter. For an agency portfolio use client-context-onboarding.'
---

# Getting started

Call `get_started` for this workspace. Pass `platform` if the user named one. Give only the next step that fits their answer.

- **Nothing connected.** Ask which platform they use. Once they name it, call `get_started` with that platform and give them its link to **Dashboard → Integrations**. They approve access in their browser, select the accounts and return to this chat. Check again with `get_started`.
- **An account needs attention.** Use the returned next step. If a previously working account fails, use `connection-troubleshooter`. If the status is unknown, check `skill(action="connection_health")` before asking the user to reconnect.
- **One usable account in scope.** Use the account and first question from `get_started`. Answer with a read from that account. If the user already asked a specific question, answer theirs.
- **Several usable accounts.** Use the account the user named when it matches. Otherwise show the choices returned by `get_started` and ask “Which account should I use?” Continue with the selected account.

For an ad account, report average daily spend and total clicks for the last seven full days through yesterday in the account's reporting time zone. Divide total spend by seven, including days with zero spend. Give the dates and currency. For Meta, read `currency` and `timezone_name` for the selected account with `meta_query`. If the reporting time zone or currency cannot be verified, say which is missing. If the read is incomplete, report the available dates and leave the seven-day average open. For analytics, search, catalog or tagging, use the platform's first question from `get_started`.

## Save a client profile

After the first answer, offer to save a client profile in chat only if the workspace exposes `clients_update` and the user has write access. Otherwise point them to [Clients](https://app.adsuperpowers.ai/dashboard/clients) if they ask about profiles. Ask “Which client does this account belong to?” when they want to do this. Look up the account with `clients(action="get", account_id=...)` and check existing names with `clients(action="list")`. Confirm the client and account before saving.

Create a new profile with `clients_update(action="create", name=..., status="draft", linked_accounts=[...])`. Each link uses the selected platform and account ID. For an existing client, pass just the agreed links to `clients_update(action="update", client=..., linked_accounts=[...])`. The user can review and activate the draft in chat or in [Clients](https://app.adsuperpowers.ai/dashboard/clients). Use `client-context-onboarding` for a full portfolio.

## See what changed

Offer to look up platform changes in chat when the user is an owner or admin and `change_history_query` is available in this workspace. Use it for that account and date range, and report the coverage with the results. The same history appears in [Activity → Platform changes](https://app.adsuperpowers.ai/dashboard/activity?tab=platform). **Logging settings** shows the available sources.

Logging starts off for a client created in chat. An owner or admin with write access can choose sources under **Clients → Logging** and grant extra permission when prompted. Collection starts once the client is active and a usable account is linked. To stop it, open **Activity → Logging settings**, select the client and choose **Pause Logging**. New dashboard clients also start with Logging off unless an admin saves a default in [Settings → General → Client defaults](https://app.adsuperpowers.ai/dashboard/settings/workspace#new-clients).
