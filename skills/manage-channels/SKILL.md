---
name: manage-channels
description: Change what is already live and run the accounts behind it — edit, repost or forward a published post; manage a Telegram chat and bot (members, invite links, topics, commands); read Bluesky profiles, search and notifications and keep Bluesky drafts; read Google Business posts, reviews and performance and edit the location info; create Facebook Page live videos and lead forms and read the leads. Use when the user wants to fix a published post, reshare it, moderate a Telegram group or channel, look something up on Bluesky, update their Google Business listing, go live on a Facebook Page, or collect Facebook leads.
---

# Manage live posts and channels

These tools act on things that already exist: a post that is live, the Telegram chat the bot publishes in, the Bluesky account, the Google Business location. Read first, describe the change, get a yes, then write. Tools that change something public run in two steps: without `confirmed: true` they return `status: "confirmation_required"` and a preview; show it, then repeat with `confirmed: true`.

## 1. Edit, repost and act on a live post

- `edit_post` (`user`, `platform`, `post_id`, `text`): Facebook Page posts, LinkedIn, X (Premium, inside X's edit window; the post id changes), Google Business (`post_id` is the full `accounts/…/locations/…/localPosts/…` name; call to action, event and offer fields in `params`) and Telegram (`text` is the text or caption; `telegram_action`: `pin`, `unpin`, `stop_poll`, `edit_live_location`, `stop_live_location`; buttons with `telegram_reply_markup` in `params`). Instagram, TikTok and Threads posts cannot be edited.
- `repost_post`: LinkedIn (`commentary`, `target_linkedin_page_id`), X, Threads, and Telegram forward or copy (`mode`, `target_chat_id` or `target_user` for another profile's chat, `post_ids` for several messages, `all_messages` to include the caption rest and the first comment).
- `post_action`: Bluesky `bookmark` / `unbookmark`, `pin` / `unpin` on the profile, `reply_settings`, `quote_settings`, `detach_quote` / `reattach_quote`; Telegram `react` (one `emoji`) / `delete_reaction`; Instagram `like` / `unlike` a post, Reel or carousel (`post_id` = its numeric media id).
- Deleting is `unpublish_post` (Telegram: `delete_all_messages: true` for every message of the post). Not on TikTok or Reddit. Instagram: posts, Reels, Stories and whole carousels, by their numeric media id.
- Instagram deletes and likes need the newer Instagram connection: `400 instagram_reconnect_required` comes with a `connect_url`; give it to the user, who reconnects Instagram once. After `502 instagram_write_outcome_unknown` check the post before trying again.

## 2. Telegram chat and bot

`manage_telegram_chat` and `manage_telegram_bot` take an `action` and a `params` object with the API's own field names. The bot needs the matching administrator right in the chat; a missing one answers `403 telegram_not_enough_rights`.

- Chat: `get_info` (members or subscribers, administrators), `update_info` (`title`, `description`, `permissions`…), `get_boosts`, `get_member` / `moderate_member` (`action`: `ban`, `unban`, `restrict`, `promote`, `demote`, `set_title`), invite links (`create_invite_link`, `edit_invite_link`, `revoke_invite_link`, `new_primary_invite_link`), `answer_join_request`, forum topics (`create_topic`, `edit_topic`, `delete_topic`), `unpin_all`, `leave_chat`.
- Bot: `get_profile` / `update_profile` (name, descriptions, menu button), `get_commands` / `set_commands` / `delete_commands`.
- Incoming messages: `manage_telegram_bot` `set_updates` (`enabled`; `replace_existing_webhook` only if the user agrees to replace another service's webhook, otherwise `409 telegram_webhook_in_use`) makes the bot send its updates to Upload-Post; `updates_status` shows the state. Private messages then arrive as `dm_received` (read them with `list_dm_conversations`, `platform: "telegram"`) and every update as the `telegram_update` webhook event; `answer_query` answers a button press or query (`410 telegram_query_expired` when Telegram's time is up). Turning updates off deletes the stored messages: confirm first.
- Payments: `manage_telegram_payments` reads the bot's Stars balance and transactions, sends invoices, refunds, sets automatic pre-checkout answers and lists gifts. `send_gift` and `gift_premium` spend the bot's Stars: only after an explicit yes.
- Telegram Business: `manage_telegram_business` (the Business account connected to the bot: profile, stories, gifts, Stars).
- `telegramAllowPaidBroadcast` in `platformOptions` (the API's `telegram_allow_paid_broadcast`) sends above 30 messages/s for 0.1 Stars per message from the bot's balance. Telegram only allows it for bots with 100,000 Stars and 100,000 monthly active users; otherwise the Telegram result fails with `telegram_paid_broadcast_not_allowed`: send it again without the option.
- Bans, promotions, revoking links, deleting topics and leaving the chat carry the API's `confirm: true`: set it only after the user said yes.

## 3. Bluesky

- `bluesky_read`: `profiles` (handles or DIDs, empty = the connected account), `search_posts` (needs the profile), `search_accounts`, `followers`, `follows`, `post_engagement` (who liked, reposted or quoted a post), `notifications`, `unread_count`, `labels`, `own_profile`, `settings`, `preferences`, `drafts`, and `xrpc` for allow-listed public Bluesky methods.
- `manage_bluesky_account`: `update_profile`, `set_status` / `clear_status`, `update_settings`, `update_preferences`, `mark_notifications_seen`, `update_notification_preferences`, `set_activity_subscription`, and drafts (`create_draft`, `update_draft`, `delete_draft` — text only; images and video are not kept in API drafts). Bluesky never publishes a draft by itself: to publish later, schedule the post.
- Likes, reposts, follows, lists and reports are not available through Upload-Post.

## 4. Google Business

- `google_business_read`: `list_posts`, `get_post`, reviews (`get_review`, `batch_reviews`; the existing review tools list and answer them), `performance` (daily metrics for a range), `search_keywords` (monthly), gallery (`list_media`, `get_media`, customer photos), `location_info`, `google_updates` (changes Google suggested), `list_locations`, `list_accounts`, catalogs (`categories`, `chains`), `available_attributes` / `attributes`, Place Action links, `food_menus`, `services`, `lodging`. `location_id` is optional: by default the location selected for the profile.
- `update_google_business_location` edits the listing. `edit_mode: "legacy"` (default) changes description, website, phone, hours and categories; `"strict"` can also change the business name, address, service area and open status, supports `dry_run` and needs `confirm` for name, address, primary category, phone and closing the business. `validate_only` works in both. Prefer a `dry_run` first and read back what will change: a wrong edit can send the listing to Google review.

## 5. Facebook Page: live videos and leads

`manage_facebook_page` changes, `facebook_page_read` reads; `page_id` picks the Page when the connection manages several.

- `create_live_video`: `status` `LIVE_NOW` (public as soon as the encoder sends video), `UNPUBLISHED` (only the Page sees it, good for a test) or `SCHEDULED_UNPUBLISHED` (announced for `planned_start_time`, 10 minutes to 7 days ahead). It returns `stream_server` and `stream_key` for OBS or any RTMPS encoder; the key is a password, show it only to the user. Then `update_live_video`, `end_live_video` (cannot be resumed) and `delete_live_video` with the `video_id`.
- `403 facebook_live_not_eligible`: Facebook asks for a Page with at least 100 followers and an account older than 60 days. Do not retry.
- `create_lead_form`: `name`, `privacy_policy_url` (ask the user for it, never make one up) and `questions`. Facebook does not let a form be edited afterwards, so confirm it first.
- Read `lead_forms` once per Page to start receiving `lead_received` webhooks; `leads` lists who filled in a form. Leads are personal data.
- `403 leads_reconnect_required`: call `leads_connect_link` and give the user the link; they connect Facebook with leads access once.

## Handing off

- YouTube playlists, captions, comments, channel and live → `/upload-post:manage-youtube`.

- New content for any of these channels → `/upload-post:schedule-campaign`.
- Replying to comments or reviews → `/upload-post:manage-comments`.
- Numbers → `/upload-post:analyze-performance`.
