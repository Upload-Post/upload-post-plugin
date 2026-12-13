---
name: autodm-setup
description: Set up an Instagram or Facebook comment-to-DM funnel, on one live post or on the whole account (Instagram, Facebook Pages, and public auto-replies on TikTok, YouTube, Threads and Bluesky). The user picks the post (or every post, story replies, story mentions and keyword DMs with an account-wide rule), optional trigger keywords, and a private DM (with up to 3 link buttons). People who match get the DM automatically. Use when the user mentions comment funnel, auto-DM, lead magnet from comments, keyword-triggered DM, DM automation, or wants to capture leads from Instagram comments.
---

# Set up a comment-to-DM funnel

The Upload-Post AutoDM feature watches an Instagram post for new comments. When a comment matches the trigger keywords, the commenter gets a private DM with whatever payload the creator wants (a link, a lead magnet, a discount code). AutoDM sends the DM only — it does not post a public reply under the comment.

## 0. One post or the whole account?

Ask which one the user means. One post (a launch, a lead magnet on a single reel) → a monitor, steps 1-6. Every post, or stories and DMs too → an account-wide rule, see [the rules section](#whole-account-instead-of-one-post-autodm-rules).

## 1. Pick the post and profile

- `post_url` — the Instagram post URL. The post must already be live; there is no way to pre-arm a monitor for a post that does not exist yet.
- `profile_username` — the Upload-Post profile that owns the Instagram account (from `list_users`).

## 2. Pick the keywords

`trigger_keywords` takes one keyword or an array. Without it, every commenter gets the DM. Good keywords:

- One word: `GUIDE`, `RECIPE`, `LINK`.
- Specific enough that random comments do not match: prefer `GUIDE` over `YES`.
- Avoid words that appear in normal conversation about the topic.

Suggest the caption tells people what to comment ("Comment GUIDE and I'll send it to you").

## 3. Write the DM

- `reply_message` — the DM body. Short, with the actual deliverable.
- `buttons` — optional, up to 3 link buttons, each `{ title, url }`. Use these for the link rather than pasting a raw URL into the text.

If the user also wants a public "Sent! Check your DMs" under each comment, that is not part of AutoDM — it would have to be done separately with `public_reply_to_comment` (see `/upload-post:manage-comments`).

## 4. Start the monitor

The Upload-Post MCP exposes a single tool for AutoDMs: `manage_autodms`. To create one, call it with:

- `action: "start"`
- `profile_username`, `post_url`, `reply_message` (required)
- `trigger_keywords`, `buttons` (optional)
- `monitoring_interval` — optional polling interval in minutes, minimum 15.

Read back the post, keywords, and DM text before starting. Every later action needs the `monitor_id`; if it is not in the start response, `action: "status"` lists it.

Other actions on the same tool take `monitor_id`: `logs`, `pause`, `resume`, `stop`, `delete`. `status` lists monitors (add `include_inactive: true` to include stopped and expired ones). Manage the existing monitor rather than spinning up a second one on the same post, and confirm before `stop` or `delete`.

## 5. Validate

Suggest the user test it themselves: comment the keyword on the post from a second Instagram account and confirm the DM arrives (allow for the polling interval). Then run `manage_autodms` with `action: "logs"` and the `monitor_id` to confirm the trigger fired.

## 6. Monitor over time

After it is live:

- `manage_autodms` with `action: "status"` → monitors and their counters.
- `manage_autodms` with `action: "logs"` + `monitor_id` → list of triggers (who commented, when).
- `list_dm_conversations` → broader view of all DMs the profile has sent, including manual ones.

Surface the unique-commenters count, not just total DMs sent — repeat commenters skew the headline number.

## Facebook Page posts: private replies by Messenger

`start_autodm` also works on a post of the profile's Facebook Page (`platform: "facebook"`, `post_id` = `{pageId}_{postId}`). Pick `reply_mode` (MCP 0.33.2, not on ChatGPT):

- `private_reply` — each matching commenter gets ONE private Messenger message from the Page (`reply_message`, up to 3 link `buttons`). This is the comment-to-DM funnel on Facebook.
- `both` — the private message plus a public reply under the comment (`public_reply_message`, e.g. "Sent you the link in Messenger!").
- `public_reply` (default) — public reply only.

Meta's limits: one private reply per comment, only comments from the last 7 days, never the Page's own comments. Facebook checks for new comments every `monitoring_interval` minutes (15 minimum), not in seconds like Instagram. If the Facebook connection is older than Messenger (before 11 December 2026), `get_autodm_logs` shows `messenger_reconnect_required` and a `private_reply` monitor stops: ask the user to reconnect Facebook on the profile, then start it again.

## Whole account instead of one post: AutoDM rules

A monitor watches **one** post and stops after 15 days. When the user wants "every post", "all my reels", story replies, story mentions or DMs with a keyword, create an **account-wide rule** instead (Instagram; a Facebook Page or TikTok, YouTube, Threads and Bluesky, below). A rule covers every post and reel of the Instagram account, present and future, never expires and does not count toward the 2 monitors per profile per day.

- `create_autodm_rule` with `profile_username`, `reply_message` (up to 1000 characters, 640 with `buttons`), optional `triggers`, `trigger_keywords`, `buttons` (up to 3) and `per_user_cooldown_hours`.
- `triggers`: `comment` (default), `story_reply`, `story_mention`, `dm_keyword`. `dm_keyword` needs `trigger_keywords`, otherwise every DM would be answered. A story mention carries no text, so keywords do not apply to it.
- `per_user_cooldown_hours`: whole hours, 0-720, default 24. The same person gets at most one DM from the rule in that window, whatever they comment on. Story and DM triggers never go below 24 hours, so two bots cannot answer each other in a loop.
- Limits: up to 10 rules per Instagram account; 25 DMs per account every 15 minutes plus the plan's daily DM allowance (overflow is queued for up to 24 hours); one DM per comment. A post that has its own monitor is answered by that monitor, not by the rule.
- Rules run on Instagram webhooks only. Creating one subscribes the account; if Instagram refuses, nothing is created and the call returns `502 webhook_subscription_failed`: the user has to reconnect Instagram. Other errors: `409 duplicate_rule` (an identical rule exists, its `rule_id` comes back), `rule_limit_reached`, `rule_creation_in_progress` (retry in a few seconds), `503 account_rules_disabled`.
- `list_autodm_rules` (optional `profile_username`) shows each rule's `status` (`active`, `paused`, `reconnect_required`, `stopped` with a `stop_reason` such as `account_moved`, `disabled`), its `stats`, queued `pending` DMs and `webhook` health. If `webhook.receiving_events` is false or `webhook.hint` is set, tell the user plainly: Instagram is not sending events for that account, so the rule cannot fire.
- `pause_autodm_rule`, `resume_autodm_rule`, `delete_autodm_rule` take `rule_id`. A `stopped` rule only resumes once its Instagram account is connected to the same profile again (`409 rule_stopped` otherwise). Confirm before deleting.

**Facebook Pages** (MCP 0.33.4, not on ChatGPT): `create_autodm_rule` with `platform: "facebook"` watches every post of the profile's Facebook Page, present and future, and answers each new top-level comment (only the `comment` trigger; `trigger_keywords` still filter) by `reply_mode`:

- `private_reply` (default) — ONE private Messenger message from the Page per comment (`reply_message`, up to 2000 characters, 640 with up to 3 link `buttons`).
- `both` — the private message, then `public_reply_message` under the comment (skipped if Facebook refuses the private one).
- `public_reply` — a public reply only.

If the Facebook connection manages several Pages, call `get_facebook_pages` and pass `page_id`; without it the call fails with `messenger_page_unresolved`. Up to 10 rules per Page. Meta's limits are the same as for one post: one private reply per comment, within 7 days, never to the Page's own comments. `403 messenger_reconnect_required` means the Facebook connection predates Messenger: ask the user to reconnect Facebook on the profile.

**TikTok, YouTube, Threads, Bluesky** (MCP 0.33.5, not on ChatGPT): `create_autodm_rule` with `platform` `tiktok`, `youtube`, `threads` or `bluesky` answers each new comment on the account with a **public reply** under it (only the `comment` trigger and `reply_mode: "public_reply"`, no `buttons`; `trigger_keywords` and `per_user_cooldown_hours` still apply).

- `reply_message` up to 150 characters (TikTok), 1000 (YouTube), 500 (Threads) or 300 (Bluesky); `reply_messages` adds texts (up to 5 in total) that are rotated so the account does not repeat itself.
- No comment webhooks here: the rule checks the account every `monitoring_interval` minutes (default and minimum 15, YouTube 30, up to 1440). TikTok, Threads and Bluesky watch the account's posts of the last 7 days (newest 10); YouTube reads the channel's newest comment threads. So replies come minutes later, not in seconds.
- Only comments written after the rule was created (or resumed) are answered, never the account's own. At most 25 replies per check (YouTube 10), each counting toward the daily allowance. Up to 10 rules per account.
- TikTok needs a TikTok Business connection with comment access (`400 reconnect_required` otherwise); Threads needs permission to read replies (`threads_read_replies_required`): ask the user to reconnect that network. `stop_reason: reconnect_required` means the same: reconnect, then `resume_autodm_rule`. `list_autodm_rules` shows `polling` (`last_poll_at`, `next_poll_at`, `last_error`).
- X and LinkedIn have no account-wide rules.

Read back the triggers, keywords and DM text before creating a rule: it sends DMs as the user, with nobody reviewing each one, until it is paused.

## Compliance

Instagram requires that the recipient has interacted with the account first (commenting counts). Do not promise the user 100% delivery — Instagram silently drops a fraction of automated DMs, especially to new accounts. Set the expectation upfront.
