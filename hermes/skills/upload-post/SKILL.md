---
name: upload-post
description: >-
  Publish, schedule and analyze social media posts through Upload-Post's hosted
  MCP server. Use when the user mentions Upload-Post, or asks to post, schedule
  or cross-post a video, photo, carousel or text to TikTok, Instagram, YouTube,
  LinkedIn, X, Facebook, Threads, Pinterest, Reddit, Bluesky, Google Business or
  Telegram, check a post's status, read analytics, or answer comments and DMs on
  their connected accounts.
---

# Upload-Post

Use the Upload-Post MCP tools (server `upload-post`) for this work. The server's current tool schemas define the accepted fields and per-platform options; read them instead of guessing parameter names.

## 1. Check the connection

Call `get_account_info` first. It validates the session and returns the account's `plan`.

- **The tools are missing or it returns an auth error**: Upload-Post is not signed in yet. Ask the user to add the server with OAuth and sign in, then retry:

  ```bash
  hermes mcp add upload-post --url https://mcp.upload-post.com/mcp --auth oauth
  ```

  A browser tab opens on `app.upload-post.com`; they log in or sign up (there is a free plan) and approve. On a remote host they use `hermes mcp login upload-post` over SSH port forwarding.
- **`plan` is `Default`**: that is the free plan. It has a monthly upload allowance and cannot publish to TikTok, and publishing on X (posts, threads, replies, quotes, reposts, edits) needs the Basic plan or higher too; connecting X and reading its posts and analytics work on every plan. If the user wants to publish to TikTok or X, say so before preparing the post. If they ask to publish on X all the same, send it: the API decides.

## 2. Resolve the profile

Call `list_users`. Upload-Post groups social accounts under profiles (one per brand or client); almost every upload, analytics, comment and DM tool takes the profile name as `user`.

- Never invent a profile name. With one profile, use it. With several, ask which one before anything that writes.
- If there is no profile, or the network the user wants is not connected or needs reconnecting, call `get_connect_link`, give the user its `connect_url`, ask them to say when they are done, and call `list_users` again. Do not try to publish to a network that is not connected.

## 3. Publish safely

Publishing and scheduling are public actions on the user's own accounts.

1. Prepare the exact caption or title per platform, the media, the target networks and the time (or "now").
2. Show that plan to the user and publish only after they confirm, unless they already approved those exact details.
3. Use `upload_video`, `upload_photos`, `upload_text` or `upload_document`. A public HTTPS media URL can go straight to the upload tool. For a local file, call `create_media_upload`, PUT the raw bytes to the returned `upload_url` (same Content-Type and size as declared), call `complete_media_upload`, and pass its `media_url` to the upload tool. Never show upload URLs or credentials to the user.
4. Uploads are asynchronous and return a `request_id`. Poll `get_status` about every 10 seconds, for up to about 15 minutes, until `status` is `completed`, `failed` or `retryable`. `pending_approval` means it waits for a team approval: stop polling and tell the user.
5. Report each platform's result separately, with the post URL when there is one. A partial failure is not a success.

After a timeout, check `get_status` or `get_history` before retrying, so the same post is not published twice. Use `list_scheduled`, `edit_scheduled` and `cancel_scheduled` for posts that are not out yet.

## 4. Other work

- Analytics: `get_analytics`, `get_post_analytics`, `get_total_impressions`, `get_best_times`.
- Comments and DMs: read with `get_post_comments` and `list_dm_conversations`; replies, deletions, hides and DMs are visible to other people, so confirm the exact text and target first.
- Anything that spends money (phone numbers, paid messages, ads) or deletes data (profiles, posts, webhooks) needs the user's explicit confirmation of that exact action.

## Limits and errors

- When a tool returns `upgrade_url` or `next_step` (monthly allowance used up, TikTok or X on the free plan), do not retry: relay the message and the link. In a post to several networks, X can fail with `plan_required` while the others are published.
- X has a daily allowance per plan. Past it, reads return stored data (`from_snapshot`) and posting fails with `x_daily_budget_reached` until 00:00 UTC; tell the user.
- Summarize errors by their `error_code` and message. Never print tokens or API keys.
