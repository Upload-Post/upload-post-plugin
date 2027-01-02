# Examples

Real prompts, and what the plugin does with them. You do not need to invoke skills explicitly — Claude picks the right one from context — but the slash command is shown where it helps.

## Publishing

**Cross-post a video**

```text
Post ~/Videos/launch.mp4 to TikTok, Reels and Shorts.
Caption: "We shipped it. Here's what changed."
```

Claude validates the aspect ratio and length per platform, then calls `upload_video` with the three platforms in one call and polls `get_status` until each returns.

**Per-platform copy**

```text
Same video everywhere, but on LinkedIn make the caption professional
and add a line about the engineering tradeoffs.
```

One call per platform instead of one shared call, so each gets its own `title`/`description`.

**Post as a company page**

```text
Publish this to our LinkedIn company page, not my personal profile.
```

Calls `get_linkedin_pages` first, then passes the organization id as `targetLinkedinPageId`.

**Schedule for later**

```text
Schedule this for Tuesday 10am Madrid time.
```

Sets `scheduledDate` in ISO 8601 plus `timezone: "Europe/Madrid"`.

## Posting queue

```text
/upload-post:posting-queue

I want to post weekdays at 9am and 6pm, Madrid time, one post per slot.
```

Reads the current config, shows you the grid it is about to write, confirms, then calls `update_queue_settings`. Remember `days_of_week` runs 0 = Monday.

```text
When does my next queued post go out?
```

`preview_queue` with `nextSlot: true` — answers with the local time, not UTC.

```text
When should I post on Instagram and TikTok? Make my queue follow that.
```

`get_best_times` per network (hours, `source`, `confidence`), then `update_queue_settings` with `slots: "auto"` and `auto_platforms: ["instagram", "tiktok"]` after you confirm.

## Live posts and channels

```text
Fix the typo in yesterday's Telegram post and pin it.
```

`/upload-post:manage-channels` — `edit_post` with `platform: "telegram"`, the new `text` and `telegram_action: "pin"`.

```text
Forward my last Telegram post to @my_other_channel.
```

`repost_post` with `mode: "forward"` and `target_chat_id`.

```text
How did my Google Business listing do last month, and update the opening hours for Christmas.
```

`google_business_read` with `action: "performance"`, then `update_google_business_location` with the special hours after you approve the change.

```text
This reel is a paid partnership with Acme.
```

`paidPartnership: true` in `platformOptions`; on Facebook it also asks for Acme's Page id (`facebookSponsorId`).

## Repurposing long video

```text
/upload-post:repurpose-video

Take ~/Videos/podcast-ep12.mp4 and pull the best short-form moments out of it.
```

Transcribes, identifies viral moments, cuts them with FFmpeg, optionally burns a hook overlay, shows you the candidates, and schedules the ones you approve.

```text
Cut clips from this but only ones where I'm answering a question,
and drip them into my queue instead of scheduling exact times.
```

## Comments and reviews

```text
What are people saying on my last Instagram post?
```

`get_post_comments`, then triaged into questions / buying signals / praise / spam rather than dumped raw.

```text
Reply to the ones asking about pricing. Send them a DM with the link,
and leave a short public reply so others see it's answered.
```

Uses `reply_to_comment` (private) and `public_reply_to_comment` (public) — both Instagram-only, within the 7-day window.

```text
We got a 2-star Google review yesterday. Draft a reply.
```

`get_google_business_locations` → `get_google_business_reviews` → drafts a response that names the specific complaint, and waits for your approval before `reply_to_google_business_review`.

## Comment-to-DM funnels

```text
/upload-post:autodm-setup

On my last reel, DM anyone who comments "GUIDE" with the link to my
lead magnet, and reply publicly so it looks alive.
```

Sets up an AutoDM monitor: keyword trigger, public reply text, private DM payload.

```text
How many DMs did my funnels send this week?
```

`manage_autodms` with `action: "status"`.

```text
Send my free guide to anyone who comments GUIDE on any post, now or in the future,
and to anyone who replies to my stories with GUIDE.
```

`create_autodm_rule` with `triggers: ["comment", "story_reply"]` and `trigger_keywords: ["GUIDE"]`: an account-wide rule that never expires. `list_autodm_rules` later shows its counters and whether Instagram is sending events.

```text
Send a private Messenger message with my price list to everyone who comments on any post of my Facebook Page.
```

`create_autodm_rule` with `platform: "facebook"` and `reply_mode: "private_reply"` (add `page_id` from `get_facebook_pages` if the connection manages several Pages): one Messenger message per comment, on every post of the Page.

```text
Answer my unread Bluesky DMs.
```

`list_dm_conversations` with `platform: "bluesky"` and `read_state: "unread"`, drafts the answers for approval, then `send_dm` with the `conversation_id`.

## Facebook live videos and leads

```text
I go live on my Facebook Page on Friday at 18:00. Announce it and give me what I paste into OBS.
```

`manage_facebook_page` with `action: "create_live_video"`, `status: "SCHEDULED_UNPUBLISHED"` and `planned_start_time`: shows a preview, then returns the server and the stream key.

```text
Make a Facebook lead form for my newsletter that asks for name and email.
```

Asks for the link to your privacy policy, then `manage_facebook_page` with `action: "create_lead_form"`. `facebook_page_read` with `action: "leads"` shows who filled it in.

## Analytics

```text
How did last month go?
```

Pulls `get_analytics`, `get_total_impressions` and `get_history`, then leads with the headline number and delta, what worked, what did not, and one concrete next move.

```text
Which format is actually working for me?
```

Compares engagement rate rather than raw impressions — view counts are not comparable across TikTok, Shorts and Reels.

## Ads

```text
Boost my last X post in Spain with 10 EUR a day until next Friday.
```

`x_ads_read` with `action: "accounts"` (if none is connected, `manage_x_ads` with `action: "connect"` returns the link to open), `posts` for the post id and `targeting_options` (`kind: "locations"`, `params: {"q": "Spain", "location_type": "COUNTRIES"}`). Then `manage_x_ads` with `action: "boost"` and `params` with `post_id`, `daily_budget_amount_local_micro: 10000000`, `end_time` and `targeting`. It is created paused: after you approve the budget, `resume_line_item` and `resume_campaign` turn it on.

```text
How are my X ads doing this week?
```

`x_ads_read` with `action: "campaigns"`, then `insights` with their ids. Spend is `billed_charge_local_micro`, in micros.

```text
Sponsor the last post of my LinkedIn Page in Spain with 20 EUR a day until next Friday.
```

`linkedin_ads_read` with `action: "accounts"` (if none is connected, `manage_linkedin_ads` with `action: "connect"` returns the link to open), `pages` and `page_posts` (`organization_id`) for the `post_urn`, `targeting_entities` (`params: {"facet": "locations", "query": "Spain"}`) and `budget_pricing` for the bid. Claude also asks you whether the ad is political, because LinkedIn wants that declared. Then `manage_linkedin_ads` with `action: "boost"` and `params` with `post_urn`, `daily_budget: 20`, `unit_cost`, `targeting_criteria`, `political_intent` and `run_schedule`. It is created as a draft: after you approve the budget, `resume_campaign_group`, `resume_campaign` and `resume_creative` turn it on.

```text
Which job titles did my LinkedIn campaign reach this month?
```

`linkedin_ads_read` with `action: "campaigns"`, then `insights` with the `campaign_id` and `params: {"breakdown": "job_title"}`. `totals.spend` is in the ad account's currency.

```text
Promote the last post of my Facebook Page in Spain with 10 EUR a day until next Friday.
```

`meta_ads_read` with `action: "accounts"` (if none is connected, `manage_meta_ads` with `action: "connect"` returns the link to open), `pages` and `page_posts` (`page_id`, `params: {"eligible_only": true}`) for the `boost_post_id`. Claude also asks you who the ad promotes and who pays for it, because ads shown in the EU must say so. Then `manage_meta_ads` with `action: "boost"` and `params` with `platform: "facebook"`, `post_id`, `budget: {"amount": 10, "type": "daily"}`, `schedule: {"end_date": "..."}`, `targeting: {"countries": ["ES"]}`, `dsa_beneficiary` and `dsa_payor`. It is created paused: after you approve the budget, `resume_campaign`, `resume_adset` and `resume_ad` turn it on, and Meta bills the spend to your ad account.

```text
Promote my latest Instagram reel in Spain with 10 EUR a day until next Friday.
```

The same steps, with `platform: "instagram"` in the `params` of `page_posts`, which then lists the posts and reels of the Instagram account linked to that Page, and `platform: "instagram"` and `page_id` in `boost`. To send people to a website, add `goal: "traffic"` and `link_url`.

```text
Which ages did my Meta campaign reach last week?
```

`meta_ads_read` with `action: "campaigns"`, then `insights` with `params: {"object_id": "...", "date_preset": "last_7d", "breakdown": "age"}`. `spend` is in the ad account's currency.

## Debugging

```text
My Tuesday post never went out.
```

The `post-debugger` agent checks `get_status` / `get_job_status`, inspects `social_accounts` for `reauth_required`, categorises the failure, and gives you one fix — not a checklist.

```text
This upload failed twice with the same error.
```

It will stop retrying and investigate instead. `retry_post` replays the same payload, so if the payload is what is broken, retrying cannot help.

```text
My server never got the webhook for this morning's upload.
```

`list_webhook_deliveries` filtered by `request_id` shows each attempt and the HTTP code your server answered; once your endpoint is fixed, `redeliver_webhook` sends it again.

## Agency / white-label

```text
/upload-post:whitelabel-connect

I need my client Acme to connect their Instagram into my workspace.
```

Creates the profile and generates a JWT connection URL you send them. They run the OAuth themselves; the account lands under a profile you administer.
