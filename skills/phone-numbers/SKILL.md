---
name: phone-numbers
description: Buy and run an Upload-Post phone number (paid plans) to connect WhatsApp Business, receive and send SMS, forward calls and take voicemail. Covers prices, countries and identity requirements, the WhatsApp verification by phone call, reading one-time codes, voice settings, usage and releasing a number. Not for publishing posts.
---

# Upload-Post phone numbers

Use this skill when the user wants a phone number from Upload-Post: to connect WhatsApp Business on a number they do not have, to receive SMS or calls (with voicemail transcripts), to forward calls, or to manage, check the cost of or release a number they already bought.

Tools: `phone_numbers_read` (read only), `purchase_phone_number`, `send_sms`, `manage_phone_number` (`update_voice`, `prepare_whatsapp`), `fix_phone_number_kyc` (`resubmit`, `reply`), `manage_phone_kyc_links` (`create`, `revoke`) and `release_phone_number`. `purchase_phone_number`, `send_sms`, `fix_phone_number_kyc`, `manage_phone_kyc_links` and `release_phone_number` first return a preview: show it to the user and call again with `confirmed: true` only after their explicit OK.

## Before anything

- **Paid plans only.** Free plans and trials get `402 phone_numbers_paid_plan_required` with an `upgrade_url`: give the user the link, do not retry.
- **No emergency calls.** These numbers cannot call 112 / 911 and make no outbound calls at all. Say it before buying.
- While phone numbers are not available for the account yet, every action answers `403 phone_numbers_not_available` and `phone_numbers_read` `config` says `enabled: false`. Tell the user; nothing turns it on from their side.
- Buying, identity documents, releasing and moving a number are for the account owner (team members get `403 phone_numbers_owner_only`).

## Buy a number

1. `phone_numbers_read` `config`: `can_purchase` (or `reason`: `phone_numbers_paid_plan_required`, `phone_numbers_limit_reached`, `purchase_velocity`...), `max_numbers`, and the `terms_version` + `terms_url` the purchase needs.
2. `phone_numbers_read` `countries`: countries and types on sale, cheapest first, with the monthly price, `needs_kyc`, `sms` (can receive) and `sms_send` (can send). On sale: US, GB, ES, FR, DE, IT, MX, BR; types `local`, `mobile`, `national` (no toll-free).
3. `phone_numbers_read` `search_available` (`country`, optional `number_type`, `area_code`, `locality`, `contains`, `sms: true`): pick a number.
4. Show the user the number, the monthly price and the terms (https://docs.upload-post.com/resources/phone-number-terms): no emergency calls, acceptable use (no spam, no adult/SHAFT/crypto content, no receiving one-time codes for third parties, no bulk account creation, no traffic pumping, no spoofing), porting authorization, data processed by our carrier in the United States, calls recorded and transcribed for voicemail, SMS and recordings kept 90 days. Only with their explicit OK, call `purchase_phone_number` with `accept_terms: true`, the `terms_version`, a new `purchase_intent_id` (8-100 characters; reuse it to retry the same purchase, it never charges twice) and `end_user`:
   `{type: individual | business, first_name, last_name, business_name (business), phone (E.164), email?, address: {street_address, locality, postal_code, country_code, ...}}`. ES, DE, FR and IT numbers need an address in that country. **Consumers** (`type: individual`) must also give `immediate_start_consent: true`: show them that they ask to start now within the 14-day withdrawal period, that days already provided are paid if they withdraw, and that the right is lost once the service is fully provided (`400 immediate_start_consent_required` otherwise). Withdrawal goes through support.
5. Answers:
   - `200`: active.
   - `202 status: kyc_required`: nothing charged yet. `phone_numbers_read` `kyc_fields` lists what that country needs (ID or company certificate, tax id, proof of address under 3 months...). Call `purchase_phone_number` again with the same arguments and `purchase_intent_id` plus `values` / `documents`.
   - `202 pending_payment`: paid, the order with our carrier is still being confirmed. It becomes `active` or `failed` (charge refunded) within about 15 minutes: check `phone_numbers_read` `get`, never buy again (the same `purchase_intent_id` returns the same number).
   - `202 pending_regulatory`: paid, our carrier is reviewing the documents. The `phone_number_activated` or `phone_number_declined` webhook tells when it is done. If it is declined, see **Fix a declined identity review** below.
   - `409 purchase_velocity` (one purchase every 10 minutes), `409 phone_numbers_limit_reached`, `402 phone_numbers_payment_failed`.

**Price:** it varies by country and number type; never quote a fixed price. It is 1.5x our carrier's monthly cost for that country and type, rounded up to the next whole dollar, between **$3 and $30 a month** (e.g. carrier cost $2.40 → $3.60 → $4; $7.30 → $10.95 → $11; under $2 → $3; anything that would go over $30 is not offered). Quote the real price from `countries` or `search_available` (the same amount in EUR or GBP for accounts billed in those; other currencies get `409 phone_numbers_currency_unsupported`), no setup fee, added to the account's subscription (prorated now). **Usage** is billed on the next invoice: outbound SMS, forwarded minutes, recording and transcription at 2x carrier cost, inbound minutes at cost, inbound SMS free (`phone_numbers_read` `usage`). Over the daily usage limit, outbound SMS, forwarding and recording stop until midnight UTC.

## Connect WhatsApp with the number

There are no pre-verified numbers; Meta sends the code by phone call.

1. `manage_phone_number` `prepare_whatsapp` (`number_id`, optional `language`): for 30 minutes calls to the number are answered, recorded (up to 90 s) and transcribed.
2. The user opens the WhatsApp connection (dashboard, or `get_connect_link` with `platforms: ["whatsapp"]`), adds the number in Meta's window and chooses **Phone call**, not SMS.
3. Poll `phone_numbers_read` `codes` (`number_id`) every few seconds and give the user the code to type in Meta's window. The code also shows in the dashboard.

Guide: https://docs.upload-post.com/guides/connect-whatsapp-phone-number

## Use the number

- **SMS:** `phone_numbers_read` `messages`; send with `send_sms` (`to` in E.164, `text` up to 1600 characters) after the user confirms the exact text. US and Canadian numbers receive SMS but cannot send yet (`403 sms_registration_required`); some numbers have no SMS (`sms_not_supported`). Recipients who replied STOP are refused (`409 recipient_opted_out`); 10 messages per recipient per 24 h; spam, adult, gambling, drugs, crypto and loan content is refused (`422 sms_content_blocked`).
- **Calls:** `manage_phone_number` `update_voice`: `forward_to` (`tel:+E164`, `null` stops forwarding; only geographic or mobile numbers in the number's country or the end user's country), `voicemail_enabled`, `voicemail_greeting`, `recording_enabled`, `transcription_enabled`, `transcription_language`. Voicemail always tells callers the call is recorded and transcribed. `phone_numbers_read` `calls` gives transcripts and a recording link valid 1 hour.
- **Webhooks** (opt-in by name in `manage_webhook_settings` or a webhook subscription): `sms_received`, `call_received`, `voicemail_received`, `phone_number_activated`, `phone_number_declined`, `phone_number_released`, `phone_number_port_out`, `phone_number_kyc_comment`, `phone_number_kyc_resubmitted`.

## Fix a declined identity review

A declined review does **not** lose the money: the payment is kept and the monthly charge is paused (the user gets an email and `phone_number_declined`).

1. `phone_numbers_read` `kyc_review` (`number_id`): which requirements were rejected (`needs_fix`), the fields to send again and the reviewer's comments.
2. `fix_phone_number_kyc` `resubmit` with ONLY the corrected `values`, `documents` (base64) and/or `end_user` (new address). It is never charged again; the number goes back to `pending_regulatory` (`phone_number_kyc_resubmitted`). If the number is no longer available (`409 phone_number_unavailable`, `keeps_payment: true`), pick another of the same country and type at no higher price with `search_available` and resubmit with `phone_number`. Never buy again. `409 phone_number_remediation_in_progress` = another correction is already being sent; `503 phone_numbers_capacity` = try again later, the payment is kept.
3. To answer the reviewer: `fix_phone_number_kyc` `reply` (`text`, optional `attachments`). New reviewer comments arrive as `phone_number_kyc_comment`.
4. Not fixed within 30 days (or released) = the purchase is cancelled, refunded and the number released. The number's `remediation_deadline_at` is that last day: tell the user the date.

## Let your customers verify their identity with a link

For integrators whose end user must provide the identity: `manage_phone_kyc_links` `create` (`profile_username`, `country`, `number_type`, optional `phone_number`, `redirect_url` https, `language` en | es | pt-BR, `branding` company name, logo URL, `#RRGGBB` color) returns a hosted page URL: no login, single use, valid 7 days, up to 20 active links. The customer fills in their identity and documents and accepts the phone-number terms there; **the number is bought and billed on the user's own account** when they submit (paid plan checked again then), and they land on `redirect_url?kyc=submitted&country=XX`. Track links with `phone_numbers_read` `kyc_links` (status and the `number_id` bought) and the webhooks; revoke an unused link with `manage_phone_kyc_links` `revoke` (a used link cannot be revoked: release the number instead). Guide: https://docs.upload-post.com/guides/phone-number-kyc-link

## Release or move a number

- `release_phone_number` (`confirm: true`) is **final**: WhatsApp on that number stops working and the number may be given to someone else later. The monthly charge stops. Always get the user's explicit OK first.
- When the subscription ends, numbers are suspended at once and released after 7 days.
- To keep the number with another carrier: `phone_numbers_read` `port_out_info` gives what the new carrier asks for.
- A number flagged for abuse (for example codes from many different services every day) can be suspended; suspended numbers are not released on their own.

Reference: https://docs.upload-post.com/api/phone-numbers
