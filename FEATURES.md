# Features

Everything this plugin exposes, and which platform supports what. Verified against the Upload-Post MCP server tool set of November 2026.

## Platform support by content type

Support differs per content type — a platform in the video column is not automatically in the text column.

| Platform | Video | Photo | Text | Analytics |
| :-- | :-: | :-: | :-: | :-: |
| TikTok | ✅ | ✅ | — | ✅ |
| Instagram | ✅ | ✅ | — | ✅ |
| YouTube | ✅ | — | — | ✅ |
| X | ✅ | ✅ | ✅ | ✅ |
| LinkedIn | ✅ | ✅ | ✅ | ✅ |
| Facebook | ✅ | ✅ | ✅ | ✅ |
| Threads | ✅ | ✅ | ✅ | ✅ |
| Pinterest | ✅ | ✅ | — | ✅ |
| Reddit | ⏸️ | ⏸️ | ⏸️ | ✅ |
| Bluesky | ✅ | ✅ | ✅ | — |
| Google Business | ✅ | ✅ | ✅ | ✅ |
| Discord | ✅ | ✅ | ✅ | — |
| Telegram | ✅ | ✅ | ✅ | ✅ |
| Mastodon | ✅ | ✅ | ✅ | — |
| WordPress | ✅ | ✅ | ✅ | — |
| Lemmy | — | ✅ | ✅ | — |
| Slack | — | — | ✅ | — |
| Nostr | — | — | ✅ | — |
| Dev.to | — | — | ✅ | — |
| Hashnode | — | — | ✅ | — |
| Whop | — | — | ✅ | — |
| Listmonk | — | — | ✅ | — |

⏸️ Reddit publishing is currently unavailable (`reddit_unavailable`) until the Reddit app is restored.

**22 platforms** total: 15 accept video, 15 accept photos and carousels, 18 accept text, 11 report analytics. Documents (PDF carousels) are LinkedIn; Telegram takes any file (audio, voice, sticker, GIF) through `upload_document`. Google Business analytics come from its own performance metrics; Telegram reports subscribers, reactions and boosts (no views).

## Skills

| Skill | What it does |
| :-- | :-- |
| `setup` | OAuth onboarding, connection check, profile discovery |
| `schedule-campaign` | Cross-platform publishing with per-platform validation and options |
| `posting-queue` | Recurring weekly slots, timezone, next-slot preview, best times to post and automatic slots |
| `repurpose-video` | Long video → transcript → viral moments → cut clips → scheduled shorts |
| `manage-comments` | Read, triage, reply and moderate comments and their replies; Instagram, Bluesky and Messenger DMs; WhatsApp chats (read); Google Business reviews |
| `autodm-setup` | Instagram comment-to-DM funnels: one post (monitor) or the whole account (rule: every post, story replies, story mentions, keyword DMs); whole-account rules also on Facebook Pages and, as public replies, on TikTok, YouTube, Threads and Bluesky |
| `analyze-performance` | Analytics across accounts, interpreted, with a concrete next move |
| `manage-youtube` | YouTube after publishing: playlists, captions, comment inbox and moderation, channel settings, search, live broadcasts and chat, daily allowance |
| `manage-channels` | Edit, repost and act on live posts; Telegram chat and bot; Bluesky reads and drafts; Google Business posts, reviews, performance and location info |
| `whitelabel-connect` | JWT connection links so your clients OAuth into your workspace |
| `team-approvals` | Approve or reject team members' posts, team roles and activity log, webhook subscriptions (not generally available yet) |
| `phone-numbers` | Buy and run an Upload-Post phone number: WhatsApp verification by phone call, SMS, call forwarding, voicemail, codes, usage, release |

## Agents

| Agent | Use it for |
| :-- | :-- |
| `content-strategist` | Reads your analytics, proposes 3–5 specific next posts |
| `autodm-architect` | Designs full comment-to-DM funnels end to end |
| `post-debugger` | Root-causes failed uploads, expired tokens, quota errors, missing webhooks, silent AutoDMs |

## Tool families

The MCP server groups its tools as follows (main ones).

**Publishing** — `upload_video`, `upload_photos`, `upload_text`, `upload_document`. Each accepts a fixed schedule (`scheduledDate` + `timezone`), a queue append (`addToQueue`), or immediate publish, plus per-platform `platformOptions` (including `paidPartnership` / `facebookSponsorId` for sponsored posts and the Telegram, Bluesky and Google Business options).

**Scheduling & queue** — `list_scheduled`, `edit_scheduled`, `cancel_scheduled`, `get_queue_settings`, `update_queue_settings` (fixed slots or `slots: "auto"`), `preview_queue`, `get_best_times`.

**Post lifecycle** — `get_status`, `get_job_status`, `get_history`, `get_media`, `retry_post`, `unpublish_post`, `edit_post`, `repost_post`, `post_action`.

**YouTube** — `youtube_read`, `manage_youtube_playlists`, `manage_youtube_comments`, `manage_youtube_channel`, `manage_youtube_videos`, `manage_youtube_live` (`action` plus `params`); `edit_post` also edits YouTube videos and `upload_video` takes `youtubeLocalizations` / `youtubeBrandPartner`.

**Telegram, Bluesky and Google Business** — `manage_telegram_chat`, `manage_telegram_bot` (also incoming updates and answers to button presses and queries), `manage_telegram_payments` (Stars, invoices, gifts), `manage_telegram_business`, `bluesky_read`, `manage_bluesky_account`, `google_business_read`, `update_google_business_location` (an `action` plus `params` with the API's own field names).

**Analytics** — `get_analytics`, `get_total_impressions`, `get_post_analytics`, `get_platform_metrics`, `get_reddit_detailed_posts`.

**Ads** — `tiktok_ads_read` / `manage_tiktok_ads`, `pinterest_ads_read` / `manage_pinterest_ads`, `chatgpt_ads_read` / `manage_chatgpt_ads`, `x_ads_read` / `manage_x_ads`, `linkedin_ads_read` / `manage_linkedin_ads`, `meta_ads_read` / `manage_meta_ads` (an `action` plus `params` with the API's own field names): connect the ad account (ChatGPT Ads: in the dashboard), boost a post, campaigns, targeting, metrics. Spend runs on the user's own ad account.

**Comments & reviews** — `get_post_comments` (replies with `commentId`), `create_comment`, `delete_comment`, `comment_action`, `public_reply_to_comment`, `reply_to_comment`, `get_google_business_reviews`, `reply_to_google_business_review`.

**Facebook Page** — `manage_facebook_page`: create, change, end and delete live videos (it returns the server and stream key for the user's own encoder), create lead forms, and get the link that gives leads access. `facebook_page_read`: live videos, lead forms and leads, plus reviews, tagged posts, Insights and video captions.

**Likes** — `like_comment` (Instagram, Facebook, TikTok, X, Bluesky comments) and `post_action` `like` / `unlike` on an Instagram post.

**DMs & automation** — `send_dm` (Instagram, Bluesky and Messenger), `list_dm_conversations` (Instagram, Bluesky, WhatsApp and Messenger), `manage_autodms` (one post), `create_autodm_rule`, `list_autodm_rules`, `pause_autodm_rule`, `resume_autodm_rule`, `delete_autodm_rule` (whole Instagram account or Facebook Page).

**Phone numbers** — `phone_numbers_read` (config, countries, search_available, kyc_fields, list, get, messages, calls, codes, usage, port_out_info, kyc_review, kyc_links), `purchase_phone_number` (terms + identity; `202 kyc_required` when documents are needed), `send_sms`, `manage_phone_number` (`update_voice`, `prepare_whatsapp`), `fix_phone_number_kyc` (`resubmit` a declined identity review without paying again, `reply` to the reviewer), `manage_phone_kyc_links` (`create` / `revoke` a white-label identity link for your customer), `release_phone_number` (final, `confirm: true`). Paid plans only; not generally available yet (`403 phone_numbers_not_available`).

**Webhooks** — `list_webhook_deliveries`, `get_webhook_delivery`, `redeliver_webhook`, `manage_webhook_settings` (account and per-profile webhook), and webhook subscriptions `list_webhook_subscriptions`, `create_webhook_subscription`, `delete_webhook_subscription`, `test_webhook_subscription` (not generally available yet).

**Team and approvals** — `get_team_info` (roles, members, shared accounts, activity log), `list_pending_approvals`, `approve_post` (needs the item's `version`), `reject_post` (needs a `comment`), `edit_pending_post`, `withdraw_pending_post`. Approvals are not generally available yet.

**Targets & destinations** — `get_facebook_pages`, `get_linkedin_pages`, `resolve_linkedin_organization` (urn and exact name for LinkedIn mentions), `get_pinterest_boards`, `get_google_business_locations`.

**Profiles & white-label** — `list_users`, `create_user` (`409` when the username is already in use), `delete_user`, `get_account_info` (plan and the AI Shorts analyses left), `generate_jwt`, `validate_jwt`, `open_social_accounts` (a view to connect networks from the chat, in clients that support MCP Apps).

**Media staging** — `create_media_upload`, `complete_media_upload`, `get_media_upload`, `delete_media_upload`, `open_upload_studio`.

**Video encoding** — `submit_ffmpeg_job`, `get_ffmpeg_job`, `download_ffmpeg_result`, `get_ffmpeg_consumption`.

## Notable limitations

Worth knowing before you plan around them:

- **Comments**: `reply_to_comment` (private DM to a commenter) and `public_reply_to_comment` are Instagram-only, and Instagram's private-reply window closes after 7 days. Replies under a comment can be read on Instagram, Facebook, LinkedIn Pages, TikTok, Threads and YouTube, not on X or Bluesky.
- **`create_comment` on Instagram** accepts replies only, never top-level comments.
- **`unpublish_post`** does not work on TikTok or Reddit; delete those in the native app. On Instagram it deletes posts, Reels, Stories and whole carousels, not one item of a carousel or a post running as an ad.
- **Instagram deletes and likes** need the newer Instagram connection: `400 instagram_reconnect_required` comes with a `connect_url` to give the user, who reconnects Instagram once. Likes do not cover Stories or private accounts.
- **Facebook Live** works on Pages only, with at least 100 followers and an account older than 60 days (`403 facebook_live_not_eligible`). Upload-Post does not send the video: the user's encoder does.
- **Lead forms** cannot be edited once created, and leads need Facebook connected with leads access (`403 leads_reconnect_required`: `manage_facebook_page` `leads_connect_link`).
- **`edit_post`** works on Facebook, LinkedIn, X (Premium, edit window), Google Business and Telegram; Telegram bots can only delete messages for 48 hours.
- **TikTok and X** need the Basic plan or higher to publish (on X also replies, quotes, reposts and edits): `403 plan_required` with an `upgrade_url`. Connecting X and reading its posts and analytics work on every plan. In a post to several networks X fails on its own and the others go out; TikTok on the free plan refuses the whole request.
- **Bluesky**: likes, reposts, follows, lists and reports are not available; drafts are text only.
- **YouTube management** shares a daily allowance per account (2,000 units on paid plans, 200 on free; searches 5 and 1 a day). Captions are the expensive calls; the free plan cannot upload or download them.
- **AutoDM rules** cover an Instagram account or a Facebook Page and run on Meta's webhooks: up to 10 per account or Page; on Instagram 25 DMs per account every 15 minutes plus the daily DM allowance. Facebook rules answer comments only, by private Messenger reply, public reply or both (`page_id` when the connection manages several Pages).
- **WhatsApp** is a messaging channel, not a publishing destination: a WhatsApp Business number connected from the dashboard or the white-label connect page (Meta's Embedded Signup). `list_dm_conversations` reads its chats (since the number was connected, with `window_open_until`); sending WhatsApp messages and templates goes through the REST API (`POST /api/uploadposts/dms/send` with `platform: "whatsapp"`, https://docs.upload-post.com/api/whatsapp-dms) until `send_dm` takes it. Free text only within 24 hours of the person's last message, approved templates outside it.
- **Facebook Messenger** (`platform: "facebook"` in `send_dm` and `list_dm_conversations`) answers the Messenger inbox of the profile's Facebook Page: `recipient_id` is the person's PSID, messages only within 24 hours of their last message (`400 dm_window_blocked`). Two exceptions: `tag: "HUMAN_AGENT"`, up to 7 days, only for a reply written by a person; and an approved utility `template`, at any time, about something the person already did (`manage_whatsapp_templates` with `platform: "facebook"` lists, creates and deletes them). A Facebook account connected before Messenger was available must reconnect once: `403 messenger_reconnect_required` comes with a `reconnect_url` to give the user.
- **Phone numbers** are for paid plans ($3-$30/month plus usage on the next invoice), cannot call emergency services (112/911) and make no outbound calls. US and Canadian numbers receive SMS but cannot send yet. WhatsApp on an Upload-Post number is verified by phone call: `prepare_whatsapp`, choose **Phone call** in Meta's window, read the code with `phone_numbers_read` `codes`. Releasing is final.
- **Ads** (Meta, TikTok, Pinterest, ChatGPT, X and LinkedIn) are created paused, on LinkedIn as drafts, unless the request says otherwise; turning one on spends the user's money and asks for confirmation. On X the daily budget goes on the line item, amounts are in micros (`5500000` is 5.50) and an ad without targeting is served worldwide. X Ads docs: https://docs.upload-post.com/api/x-ads. On LinkedIn amounts are whole units of the ad account's currency (`20` is 20.00), an ad runs only while its campaign group, campaign and creative are all active, LinkedIn serves nothing to fewer than 300 members, and the user has to declare whether the ads are political. LinkedIn Ads has its own sign-in, separate from the LinkedIn connection used to publish. LinkedIn Ads docs: https://docs.upload-post.com/api/linkedin-ads. On Meta (Facebook and Instagram) amounts are also whole units of the ad account's currency (`25.5` is 25.50), an ad runs only while its campaign, ad set and ad are all active, a boost without an end date runs until it is paused, and ads that reach the EU must say who they promote and who pays (`dsa_beneficiary`, `dsa_payor`). Meta bills the spend, and Meta Ads has its own sign-in, separate from the Facebook and Instagram connection used to publish. Meta Ads docs: https://docs.upload-post.com/api/meta-ads
- **Bluesky DMs** need an app password created with "Allow access to your direct messages". Bluesky galleries take up to 10 images.
- **`update_queue_settings`** replaces the configuration wholesale rather than merging.
- **Analytics** cover 11 of the 22 platforms — the rest publish but do not report back.
