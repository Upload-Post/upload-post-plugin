# Changelog

All notable changes to the Upload-Post plugin for Claude Code.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.14.0] — 2027-01-02

### Added

- Meta Ads: `GEMINI.md` and `EXAMPLES.md` explain how to find an Instagram post to promote (`meta_ads_read`, action `page_posts` with `platform: "instagram"`, MCP 0.52.0) and what `boost` needs for it.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.14.0. The ChatGPT/Codex package (`openai-skills/`, 1.2.0) is unchanged.

## [0.13.0] — 2027-01-02

### Added

- Meta Ads, on Facebook and Instagram (`meta_ads_read`, `manage_meta_ads`, MCP 0.51.0): `FEATURES.md`, `GEMINI.md`, `EXAMPLES.md` and `README.md` cover promoting a published post, campaigns, ad sets, creatives, ads, targeting and metrics on the user's own Meta ad account.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.13.0. The ChatGPT/Codex package (`openai-skills/`, 1.2.0) is unchanged.

## [0.12.1] — 2026-12-31

### Changed

- Publishing on X (posts, threads, articles, replies, quotes, reposts and edits) needs the Basic plan or higher, like TikTok; connecting X and reading it do not. `README.md`, `FEATURES.md`, `post-debugger` and the Hermes package (1.0.1) say so.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.12.1. The ChatGPT/Codex package (`openai-skills/`, 1.2.0) is unchanged.

## [0.12.0] — 2026-12-30

### Added

- Facebook Page live videos and lead forms (`manage_facebook_page`, `facebook_page_read`, MCP 0.49.0): create, schedule, end and delete lives with the user's own encoder; create lead forms and read their leads. `FEATURES.md`, `GEMINI.md`, `EXAMPLES.md`, `README.md` and `manage-channels`.
- `manage-comments`: Messenger replies up to 7 days later with `tag: "HUMAN_AGENT"`, utility templates at any time, and likes on Instagram comments with `like_comment`.
- `manage-channels`: like and unlike an Instagram post with `post_action`.

### Changed

- `unpublish_post` deletes Instagram posts, Reels, Stories and whole carousels, and Threads posts: `schedule-campaign`, `manage-channels`, `FEATURES.md` and `GEMINI.md` no longer say it cannot.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.12.0. The ChatGPT/Codex package (`openai-skills/`, 1.2.0) is unchanged.

## [0.11.0] — 2026-12-24

### Added

- LinkedIn Ads (`linkedin_ads_read`, `manage_linkedin_ads`, MCP 0.47.0): `FEATURES.md`, `GEMINI.md`, `EXAMPLES.md` and `README.md` cover sponsoring a Page post, campaign groups, campaigns, creatives, targeting, reports, lead forms and conversions on the user's own LinkedIn ad account.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.11.0. The ChatGPT/Codex package (`openai-skills/`, 1.2.0) is unchanged.

## [0.10.0] — 2026-12-23

### Added

- X Ads (`x_ads_read`, `manage_x_ads`, MCP 0.44.0): `FEATURES.md`, `GEMINI.md`, `EXAMPLES.md` and `README.md` cover boosting a post, campaigns, line items, targeting and metrics on the user's own X ad account. They now also list the ads tools for TikTok, Pinterest and ChatGPT.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.10.0. The ChatGPT/Codex package (`openai-skills/`, 1.2.0) is unchanged.

## [0.9.3] — 2026-12-13

### Added

- `autodm-setup`: account-wide AutoDM rules on TikTok, YouTube, Threads and Bluesky (`create_autodm_rule` with `platform` `tiktok` / `youtube` / `threads` / `bluesky`): a public reply to each new comment on the account, `reply_messages` rotation and `monitoring_interval`. MCP 0.33.5, outside ChatGPT. README, FEATURES and `post-debugger` no longer say rules are Instagram/Facebook only.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.9.3.

## [0.9.2] — 2026-12-11

### Added

- `autodm-setup`: account-wide AutoDM rules for Facebook Pages (`create_autodm_rule` with `platform: "facebook"`, `reply_mode` private / public / both, `page_id` when the connection manages several Pages). MCP 0.33.4, outside ChatGPT. FEATURES, GEMINI and EXAMPLES no longer say rules are Instagram-only.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.9.2.

## [0.9.1] — 2026-12-11

### Added

- `autodm-setup`: comment-to-DM funnels on Facebook Page posts with `start_autodm` `reply_mode` `private_reply` (one private Messenger message per comment) or `both` (plus a public reply), Meta's limits and the one-time Facebook reconnect (`messenger_reconnect_required` in `get_autodm_logs`). MCP 0.33.2, outside ChatGPT; the ChatGPT/Codex package is unchanged.
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.9.1.

## [0.9.0] — 2026-12-11

### Added

- Facebook Messenger DMs (MCP 0.33.0): `manage-comments`, `FEATURES.md`, `GEMINI.md` and `README.md` cover `send_dm` and `list_dm_conversations` with `platform: "facebook"` from the profile's Facebook Page: PSID recipients, text, attachments, buttons, quick replies, typing and seen actions, the 24-hour window (`dm_window_blocked`) and the one-time Facebook reconnect (`403 messenger_reconnect_required` with a `reconnect_url` to give the user).
- Claude Code, Cursor, Grok, Antigravity and Gemini manifests 0.9.0. The ChatGPT/Codex package (`openai-skills/`, 1.2.0) is unchanged: ChatGPT's reviewed MCP surface does not take Messenger in `send_dm` yet.
- Google Antigravity plugin: `.antigravity-plugin/plugin.json` and `mcp_config.json` register the hosted MCP server (OAuth with Dynamic Client Registration) and load the skills and agents in the Antigravity App, IDE and CLI (`agy plugin install https://github.com/Upload-Post/upload-post-plugin`). Agents use `model: inherit`, the only tier both Claude Code and Antigravity accept.
- `phone-numbers`: fix a declined identity review (`phone_numbers_read` `kyc_review`, `fix_phone_number_kyc` `resubmit` / `reply`; the payment is kept for 30 days and never charged twice) and white-label identity links for your customers (`manage_phone_kyc_links`, `phone_numbers_read` `kyc_links`), with the `phone_number_kyc_comment` and `phone_number_kyc_resubmitted` webhooks (MCP 0.30.0). `FEATURES.md` and `GEMINI.md` list them.
- `phone-numbers` skill: buy an Upload-Post phone number (prices, countries, identity documents, terms), connect WhatsApp on it by phone call and read the code, SMS, call forwarding and voicemail, usage, release and port-out, with the MCP tools `phone_numbers_read`, `purchase_phone_number`, `send_sms`, `manage_phone_number` and `release_phone_number` (MCP 0.29.0). `FEATURES.md`, `GEMINI.md` and `README.md` list them. Not generally available yet (`403 phone_numbers_not_available`).
- WhatsApp DMs: `manage-comments`, `FEATURES.md`, `GEMINI.md` and `README.md` cover reading WhatsApp chats with `list_dm_conversations` (`platform: "whatsapp"`), the 24-hour window and templates, and point sending to the REST API until `send_dm` accepts WhatsApp.

## [0.8.0] — unreleased

Needs the Upload-Post MCP server release with the team, approval, webhook subscription and Telegram payments/Business tools (MCP PR #44 and #45) and the backend release that ships them. Approvals and webhook subscriptions stay not generally available until they are switched on.

### Added

- `team-approvals` skill: `get_team_info` (roles, members, shared accounts, activity log), the approval queue (`list_pending_approvals`, `approve_post` with the reviewed `version`, `reject_post` with a comment, `edit_pending_post`, `withdraw_pending_post`), team permission errors and webhook subscriptions (`list_webhook_subscriptions`, `create_webhook_subscription`, `delete_webhook_subscription`, `test_webhook_subscription`).
- `manage-channels`: Telegram incoming updates and answers (`set_updates`, `updates_status`, `answer_query`), `manage_telegram_payments`, `manage_telegram_business`, `telegram_allow_paid_broadcast` and `telegram_paid_broadcast_not_allowed`.
- `whitelabel-connect`: `clientApproval` on `generate_jwt`; `create_user` 409.
- `post-debugger`: pending approvals are not failures, team permission errors, paid broadcast refusal, disabled webhook subscriptions.
- `FEATURES.md`, `GEMINI.md` and `README.md` list the new tools, `open_social_accounts`, the AI Shorts allowance in `get_account_info` and `manage_webhook_settings`.

### Fixed

- The dashboard page for OAuth connections is **AI Assistants (MCP)** (`/connected-apps`), and API keys live at `/api-keys`.

### Versions

- Claude Code, Cursor, Grok and Gemini manifests 0.8.0. The ChatGPT/Codex package is unchanged (1.2.0): ChatGPT does not see the new tools.

## [0.7.0] — 2026-11-16

Needs the Upload-Post MCP server release with the YouTube tools (0.25.0).

### Added

- `manage-youtube` skill: `youtube_read`, `manage_youtube_playlists`, `manage_youtube_comments`, `manage_youtube_channel`, `manage_youtube_videos`, `manage_youtube_live` — playlists, captions, comment inbox and moderation, channel settings, sections, banner and watermark, search, live broadcasts, streams and chat; the daily YouTube allowance and what costs most; `confirm` on destructive actions.
- `youtubeLocalizations` and `youtubeBrandPartner` on `upload_video`; `edit_post` on YouTube videos.
- `FEATURES.md`, `README.md`, `GEMINI.md` and `manage-channels` point to it.

### Versions

- Claude Code, Cursor, Grok and Gemini manifests 0.7.0. The ChatGPT/Codex package is unchanged (1.2.0).

## [0.6.0] — 2026-11-15

Needs the Upload-Post MCP server release that adds `get_best_times`, `edit_post`, `repost_post`, `post_action`, the Telegram, Bluesky and Google Business tools and the new publishing options (0.24.0).

### Added

- `manage-channels` skill: edit, repost / forward and act on live posts (`edit_post`, `repost_post`, `post_action`); Telegram chat and bot (`manage_telegram_chat`, `manage_telegram_bot`); Bluesky reads, account and drafts (`bluesky_read`, `manage_bluesky_account`); Google Business posts, reviews, performance, gallery and location info (`google_business_read`, `update_google_business_location`, legacy / strict edit mode).
- `posting-queue`: best times to post per network with `get_best_times` (`source`, `confidence`) and the automatic queue (`update_queue_settings` with `slots: "auto"`, `auto_slots_count`, `auto_platforms`).
- `schedule-campaign`: sponsored posts (`paidPartnership`, `facebookSponsorId`), Telegram publishing options (buttons, pin, polls, locations, caption overflow, any file via `upload_document`), Bluesky extras (tags, thread overflow, captions), Google Business recurring posts, several photos and Google scheduling; `edit_post` / `repost_post` after publishing and Telegram `delete_all_messages`.
- `analyze-performance`: Telegram analytics, Google Business performance and search keywords, best times.
- `content-strategist` takes its publish times from `get_best_times`.
- `FEATURES.md`, `README.md`, `EXAMPLES.md` and `GEMINI.md` updated.

### Versions

- Claude Code, Cursor, Grok and Gemini manifests 0.6.0. The ChatGPT/Codex package is unchanged (1.2.0): the new tools are not in ChatGPT's reviewed surface yet.

## [0.5.0] — 2026-11-14

Needs the Upload-Post MCP server release that adds account-wide AutoDM rules, webhook delivery tools, Bluesky DMs and `resolve_linkedin_organization`.

### Added

- `autodm-setup`: account-wide Instagram AutoDM rules (`create_autodm_rule`, `list_autodm_rules`, `pause_autodm_rule`, `resume_autodm_rule`, `delete_autodm_rule`): every post and reel, story replies, story mentions and keyword DMs, no expiry, with limits, cooldowns, webhook health and errors. `autodm-architect` helps choose between a per-post monitor and a rule.
- `manage-comments`: Instagram and Bluesky DMs (`list_dm_conversations`, `send_dm`: handles/DIDs, conversation ids, shared posts, sender actions, the DM-enabled app password and `bluesky_send_unconfirmed`), and the replies under a comment on Instagram, Facebook and LinkedIn with their id formats and errors.
- `post-debugger`: webhooks that did not arrive (`list_webhook_deliveries`, `get_webhook_delivery`, `redeliver_webhook`), silent AutoDM rules, `TEAM_SEAT_SUSPENDED` and Bluesky DM errors.
- `schedule-campaign`: LinkedIn mentions with `resolve_linkedin_organization`; Bluesky galleries of up to 10 images.
- `analyze-performance`: `get_post_analytics` by `platformPostId`, TikTok drafts, AutoDM rule stats.
- The same changes in the ChatGPT/Codex skills (`instagram-auto-dm`, `reply-to-comments`, `schedule-social-posts`, `social-media-analytics`) and in `GEMINI.md`.

### Fixed

- `unpublish_post` is not available on Threads (it was listed as supported); Instagram is explained.
- `FEATURES.md` no longer says TikTok comments are unsupported or that AutoDM posts a public reply, and drops the stale tool count.

### Versions

- Claude Code, Cursor, Grok and Gemini manifests 0.5.0; ChatGPT/Codex plugin 1.2.0.

## [0.4.0] — 2026-10-17

### Added

- `plugin.json` directory listing fields: `documentationUrl`, `privacyPolicyUrl`, `supportUrl`, `termsOfServiceUrl` and `icon`.
- `homepage` points at the Claude landing page (`/claude-social-media/`), which covers Claude.ai and Cowork, where most installs come from.
- README "Try it" section with example prompts.

### Changed

- Shorter plugin description that leads with what it does, for the directory card.
- `setup` skill works on Claude.ai, the desktop app and Cowork as well as Claude Code (connect from Customize → Connectors), connects social accounts through `get_connect_link` instead of sending the user to the dashboard, and ends by offering a first post.
- `setup` no longer suggests the local `npx` server with `UPLOAD_POST_API_KEY`; API-key setups stay documented in the README for CI and headless use.

### Fixed

- `autodm-architect` and the README no longer describe a public reply under the comment: AutoDM sends the DM only, with up to 3 link buttons.

## [0.3.0] — 2026-10-02

### Added

- `.claude-plugin/marketplace.json`: the repo is now a self-hosted Claude Code marketplace (`/plugin marketplace add Upload-Post/upload-post-plugin`).
- `gemini-extension.json` and `GEMINI.md`: install as a Gemini CLI extension with `gemini extensions install https://github.com/Upload-Post/upload-post-plugin`.

### Fixed

- Skills synced with the current MCP server tool parameters:
  - `autodm-setup`: `manage_autodms` takes `profile_username`, `post_url`, `reply_message`, `buttons` (max 3), `monitoring_interval` (≥ 15 min), `trigger_keywords`, `monitor_id` and `include_inactive`. AutoDM sends the DM only; there is no public-reply field.
  - `manage-comments`: comments now cover TikTok (`postId` = video id, needs the `comments` capability), X, Threads and Bluesky, plus reversible moderation with `comment_action`.
  - `repurpose-video`: `submit_ffmpeg_job` takes `input_url` or `files`, a `full_command` starting with `ffmpeg` using `{input}`/`{output}` placeholders, and `output_filename`. FFmpeg quota is monthly minutes.
  - `schedule-campaign`: Reddit publishing is currently unavailable (`reddit_unavailable`).
- Every skill now declares a `name:` frontmatter field matching its folder.

## [0.2.0] — 2026-07-28

### Changed

- **Authentication is now OAuth, not an API key.** `.mcp.json` points at the hosted server (`https://mcp.upload-post.com/mcp`) over OAuth 2.1 with dynamic client registration and PKCE, replacing the `npx @upload-post/mcp` stdio server behind `UPLOAD_POST_API_KEY`. Installing no longer requires exporting an environment variable before the plugin works — run `/mcp`, authenticate, done. API-key setups remain documented for CI and headless use.
- Plugin description now reflects the platforms the MCP server actually exposes.
- Documentation links moved from `upload-post.com/mcp-integration-guide` to `docs.upload-post.com`.

### Added

- `posting-queue` skill — configure recurring weekly slots, days and timezone, and preview what lands in the next slot.
- `manage-comments` skill — read, triage, reply to and moderate comments across Instagram, Facebook, YouTube and LinkedIn, plus Google Business reviews.
- Coverage for tools the plugin never surfaced: `retry_post`, `unpublish_post`, `get_history`, `get_media`, and the full queue and comment families.
- `QUICK_START.md`, `FEATURES.md`, `EXAMPLES.md` and this changelog.

### Fixed

- Removed a reference to `select_google_business_location`, a tool that has never existed in the MCP server. Google Business posting takes the location id via `platformOptions.googleBusinessLocationId` after calling `get_google_business_locations`.
- `post-debugger` pointed users at `connect-accounts`, a skill renamed to `whitelabel-connect` in 0.1.0. It now routes platform reconnects to the dashboard, and distinguishes a platform token expiring from the MCP session itself returning 401.
- Documented that `get_queue_settings` requires `profile_username` despite the schema marking it optional — the API rejects the call without it.
- Corrected the queue field names to `days_of_week` (0 = Monday) and `max_posts_per_slot`, and flagged that `update_queue_settings` replaces the configuration wholesale rather than merging.
- Stopped suggesting `get_platform_metrics` to derive posting times; it takes no arguments and only lists available metric names.

## [0.1.0] — 2026-05-20

### Added

- Initial release: MCP server wiring, six skills (`setup`, `whitelabel-connect`, `schedule-campaign`, `repurpose-video`, `autodm-setup`, `analyze-performance`) and three agents (`content-strategist`, `autodm-architect`, `post-debugger`).

[0.3.0]: https://github.com/Upload-Post/upload-post-plugin/releases/tag/v0.3.0
[0.2.0]: https://github.com/Upload-Post/upload-post-plugin/releases/tag/v0.2.0
[0.1.0]: https://github.com/Upload-Post/upload-post-plugin/releases/tag/v0.1.0
