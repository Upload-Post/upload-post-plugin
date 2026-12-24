# Upload-Post extension

This extension connects Gemini CLI to the hosted Upload-Post MCP server (`https://mcp.upload-post.com/mcp`). It publishes and schedules content to TikTok, Instagram, YouTube, LinkedIn, Facebook, X, Threads, Pinterest, Reddit, Bluesky, Telegram and Google Business Profile, and reads analytics, comments and DMs.

## Authentication

The server uses OAuth 2.1 with PKCE and dynamic client registration. On first use Gemini CLI opens a browser tab to sign in (a free account needs no card). Run `/mcp auth upload-post` to re-authenticate. An API key also works: send it as the header `Authorization: ApiKey <key>` from a `settings.json` override of the `upload-post` server.

## Using the tools

- Start with `list_users` to see the profiles and which social accounts are connected. Every upload targets a profile (`user`) and a list of `platforms`.
- Publishing: `upload_video`, `upload_photos`, `upload_text`, `upload_document`. Each post is either immediate, scheduled (`scheduledDate` + `timezone`) or appended to the posting queue (`addToQueue`).
- Pages and boards: resolve IDs with `get_facebook_pages`, `get_linkedin_pages`, `get_pinterest_boards` or `get_google_business_locations` before posting there.
- After posting, check `get_status` or `get_history`. Uploads are asynchronous.
- Scheduled posts: `list_scheduled`, `edit_scheduled`, `cancel_scheduled`. Queue: `get_queue_settings`, `update_queue_settings` (`slots: "auto"` follows the best times), `preview_queue`. Best hours per network: `get_best_times` (with `source` and `confidence`).
- Live posts: `edit_post` (Facebook, LinkedIn, X, Google Business, Telegram), `repost_post` (LinkedIn, X, Threads, Telegram forward/copy), `post_action` (Bluesky bookmark/pin/reply and quote settings, Telegram reactions).
- Telegram, Bluesky, Google Business: `manage_telegram_chat`, `manage_telegram_bot` (incoming updates, answers), `manage_telegram_payments`, `manage_telegram_business`, `bluesky_read`, `manage_bluesky_account`, `google_business_read`, `update_google_business_location` (an `action` plus `params` with the API's field names).
- YouTube after publishing: `youtube_read`, `manage_youtube_playlists`, `manage_youtube_comments`, `manage_youtube_channel`, `manage_youtube_videos`, `manage_youtube_live`. They share a daily allowance (check `youtube_read` with `action: "quota"`); destructive actions need the API's `confirm: true`, set only after the user agrees.
- Sponsored posts: `paidPartnership: true` in `platformOptions` (Facebook also needs `facebookSponsorId`).
- Analytics: `get_analytics`, `get_post_analytics`, `get_total_impressions`, `get_platform_metrics`.
- Comments and DMs: `get_post_comments` (`commentId` reads the replies under a comment), `create_comment`, `reply_to_comment`, `public_reply_to_comment`, `send_dm` (Instagram, Bluesky and Messenger) and `list_dm_conversations` (Instagram, Bluesky, WhatsApp and Messenger, `platform: "facebook"`: the Facebook Page's inbox, PSID recipients, 24-hour window, and a one-time Facebook reconnect when it answers `messenger_reconnect_required` with a `reconnect_url` for the user; sending WhatsApp messages and templates goes through the REST API (`POST /api/uploadposts/dms/send` with `platform: "whatsapp"`, https://docs.upload-post.com/api/whatsapp-dms) until `send_dm` takes it), `manage_autodms` (one post), `create_autodm_rule` / `list_autodm_rules` / `pause_autodm_rule` / `resume_autodm_rule` / `delete_autodm_rule` (whole Instagram account, or a Facebook Page with `platform: "facebook"`: private Messenger reply, public reply or both; `page_id` when the connection manages several Pages).
- Phone numbers (paid plans, not generally available yet): `phone_numbers_read`, `purchase_phone_number`, `send_sms`, `manage_phone_number` (`update_voice`, `prepare_whatsapp`: connect WhatsApp by choosing **Phone call** in Meta's window, then read `codes`), `fix_phone_number_kyc` (fix a declined identity review: payment kept 30 days, no second charge), `manage_phone_kyc_links` (white-label identity link for your customer; the number is billed to your account), `release_phone_number` (final). No emergency calls.
- Ads on the user's own ad account: `tiktok_ads_read` / `manage_tiktok_ads`, `pinterest_ads_read` / `manage_pinterest_ads`, `chatgpt_ads_read` / `manage_chatgpt_ads`, `x_ads_read` / `manage_x_ads`, `linkedin_ads_read` / `manage_linkedin_ads` (an `action` plus `params`). On X, `boost` promotes an existing post in one call: `post_id`, `daily_budget_amount_local_micro` (`10000000` is 10.00), `end_time` and `targeting` with values from `targeting_options` (search in English; for a country send `location_type: "COUNTRIES"`); without targeting it is served worldwide. Then `resume_line_item` and `resume_campaign` turn it on. On LinkedIn, `boost` sponsors a post of a LinkedIn Page: `post_urn` (from `page_posts`), `daily_budget` or `total_budget` and `unit_cost` (the bid; `budget_pricing` suggests one) in whole units of the ad account's currency (`20` is 20.00), `targeting_criteria` with URNs from `targeting_entities`, `political_intent`, `POLITICAL` or `NOT_POLITICAL` (ask the user) and `run_schedule` `{start, end}` in epoch milliseconds (no end without it). Then `resume_campaign_group`, `resume_campaign` and `resume_creative` turn it on.
- LinkedIn mentions: `resolve_linkedin_organization` gives the exact name and urn for `@[Name](urn:li:organization:ID)`.
- Webhooks: `list_webhook_deliveries`, `get_webhook_delivery`, `redeliver_webhook` (last 7 days), `manage_webhook_settings`; webhook subscriptions (`list_webhook_subscriptions`, `create_webhook_subscription`, `delete_webhook_subscription`, `test_webhook_subscription`) are not generally available yet (503 `webhook_subscriptions_disabled`).
- Team: `get_team_info` (roles, members, activity log). Approvals (not generally available yet, 503 `post_approvals_disabled`): `list_pending_approvals`, `approve_post` (pass the `version` the user reviewed), `reject_post` (with a `comment`), `edit_pending_post`, `withdraw_pending_post`. An Editor's upload returns `pending_approval: true`: it waits for a reviewer, it did not fail.

## Safety rules

- Publishing, replying, sending DMs and deleting are public or irreversible. Show the user the exact caption, media, target accounts and schedule, and get explicit confirmation before calling any upload, comment, DM, delete or `unpublish_post` tool.
- Default to scheduling or the queue when the user has not asked to post right now.
- `update_queue_settings` replaces the whole configuration; read it with `get_queue_settings` first and send the full object back.
- `unpublish_post` does not work on Instagram, TikTok or Threads: those posts must be deleted in the native app.
- Edits, reposts, Telegram moderation and Google Business location edits change public things: confirm first, and set the API's `confirm: true` only after the user said yes. Never set `paidPartnership` unless the user says the post is sponsored.
- Private replies to commenters are Instagram-only and only within 7 days. AutoDM rules and `redeliver_webhook` act on their own once called: confirm first.
- Bluesky DMs need an app password with DM access (`403 bluesky_dm_scope_missing` otherwise). After `504 bluesky_send_unconfirmed` read the conversation before resending.
- Ads spend the user's money and are created paused (on LinkedIn, as drafts). Show the budget, dates and targeting and get a yes before setting anything active or resuming it. After `write_outcome_unknown` never repeat the call: read what exists first.
- Never approve or reject a team member's post without the user's explicit decision on that post.
- Never print or log API keys or JWTs. `generate_jwt` links let a third party connect accounts to a profile; share them only with the intended person.
- Respect each platform's rules and the user's quota. If a tool returns a quota or token error, report it instead of retrying in a loop.

Docs: https://docs.upload-post.com/guides/mcp-server-integration/
