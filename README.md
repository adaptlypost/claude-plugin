# AdaptlyPost plugin for Claude Code

Draft, schedule, publish and measure posts on Instagram, TikTok, YouTube, X (Twitter), LinkedIn, Facebook, Pinterest, Threads, Bluesky, Mastodon, Google Business Profile, Tumblr, Telegram, WordPress, Reddit and Snapchat, all 16 platforms AdaptlyPost supports, answer comments, mentions, direct messages and Google reviews, and set up workspaces, members and invitations, from Claude Code.

## What this repo is

This repo is the AdaptlyPost plugin for Claude Code, and nothing else: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` and one skill in [`skills/adaptlypost/`](./skills/adaptlypost). The plugin connects to the hosted MCP server at `https://mcp.adaptlypost.com/mcp` and signs in with OAuth. Its skill only calls MCP tools and ships no script.

Hermes Agent has its own plugin in [adaptlypost/hermes-plugin](https://github.com/adaptlypost/hermes-plugin) (`hermes plugins install adaptlypost`). The MCP server, the Gemini CLI extension and the setup for every other client live in [adaptlypost/agent](https://github.com/adaptlypost/agent).

## Install in Claude Code

```
/plugin install adaptlypost --marketplace adaptlypost/claude-plugin
```

On Claude Code older than 2.1.275, add the marketplace first:

```
/plugin marketplace add adaptlypost/claude-plugin
/plugin install adaptlypost
```

## Setup

1. Create an account at [adaptlypost.com](https://adaptlypost.com) and connect your social media accounts.
2. In Claude Code, run `/mcp`, pick `adaptlypost` and sign in with the email you use on AdaptlyPost.

The plugin talks to AdaptlyPost only through its MCP server at `https://mcp.adaptlypost.com/mcp/claude-plugin`, signed in with OAuth. That endpoint serves every AdaptlyPost tool except AI image generation, which the Claude plugin directory doesn't allow; to make images with AI, use the AdaptlyPost app. It never asks for an API key and reads nothing from your environment or config files.

### Workspaces and roles

A sign-in reaches every workspace you belong to. Claude calls `list_workspaces` to see them and passes a workspace id to the other tools; without one it works in the workspace `list_workspaces` marks `current`.

In each workspace Claude acts with your own role there. Admin does everything, Editor creates, schedules and publishes, Contributor creates and edits its own drafts, uploads media and generates captions but cannot schedule or publish, Viewer reads.

An operation outside the role answers 403 with `code: permission_denied`. The skill tells Claude to stop, save a draft where that applies, and ask a workspace member to publish, instead of retrying.

## Example prompts

- "Schedule this announcement on LinkedIn and X for tomorrow at 9am, with a shorter version for X."
- "Turn https://example.com/blog/launch into posts for Instagram, Threads and Bluesky and save them as drafts."
- "Post this video as an Instagram Reel and a TikTok, with a first comment that links to our site."
- "Post this video to YouTube, Instagram and TikTok, and use the 60-second cut for TikTok."
- "Check this post for problems on every platform before you schedule it."
- "Which platforms failed on yesterday's post? Retry only those."
- "Fix the typo in this morning's LinkedIn post: it should say Tuesday, not Thursday."
- "Repeat our weekly tips post every Monday at 10am."
- "Label this post Acme, then show me every scheduled post with the Acme label."
- "Post this to r/SideProject on Reddit with the title 'We shipped dark mode' and the Showcase flair."
- "Post this on my own Reddit profile with the title 'We shipped dark mode'."
- "Post this video to Snapchat Spotlight, and put the launch photo on our Snapchat story for a week."
- "Add these three posts to my Weekday mornings queue, and put the launch post first."
- "Plan this for our Substack on Friday; I'll post it myself. Here's the link now that it's live, mark it done."
- "Create a blue label called Spring launch and put it on my drafts for next week."
- "Post this on Threads tomorrow at 9am with the topic Book club."
- "Connect our blog's RSS feed so every new article becomes a LinkedIn draft."
- "Turn this announcement into a post on our WordPress blog and save it as a WordPress draft so I can finish it there."
- "What were my five best posts last month by engagement, and on which platforms?"
- "Create a connect link my client can use to add their Instagram and Facebook accounts."
- "Set up a workspace for our new client Acme and invite sam@acme.com to it as an editor."
- "What's new in my inbox? Show unread comments and messages from today."
- "Draft friendly replies to the unanswered Instagram comments on yesterday's post, and send them once I approve."
- "Reply to every 5-star Google review from this week that has no reply yet."

## Tools

98 tools. Analytics cover Facebook, Instagram, Threads, TikTok, Pinterest, Bluesky, LinkedIn, YouTube, X and Google Business Profile. Google Business Profile reports location impressions only, with no per-post numbers. Mastodon, Telegram, Tumblr, WordPress, Reddit and Snapchat have no analytics. Connecting an account imports its posts from the last 180 days. The upload box also calls `get_upload_ticket` once per file; that tool is hidden from the model.

### Workspaces and accounts

| Tool | What it does | Changes data |
| --- | --- | --- |
| `list_workspaces` | List the workspaces the sign-in can act in; pass an id as `workspaceId` to any other tool | No |
| `get_me` | What this connection may do in a workspace: role, permission keys, `can { draft, schedule, publish }` and whether the workspace requires approval | No |
| `list_accounts` | List all connected social media accounts and manual channels (places you post to by hand, such as Substack) with IDs, platforms and `status` (`active` or `unauthorized`) | No |
| `check_account` | Re-check a Facebook page with Facebook and get its fresh `status` | Yes |
| `remove_account` | Disconnect an account from the workspace; it comes off pending and recurring posts | Yes |
| `preview_account_move` | Show what moving an account to another workspace of the organization would take along, without moving it | No |
| `move_account` | Move an account to another workspace with its analytics, inbox, drafts and scheduled posts; organization owners and admins only | Yes |
| `create_connect_link` | Create a link a client opens to connect their accounts, optionally private, limited to some platforms, capped or never expiring | Yes |
| `revoke_connect_link` | Revoke a connect link | Yes |

### Team

| Tool | What it does | Changes data |
| --- | --- | --- |
| `create_workspace` | Create a workspace in the organization; organization owners and admins become its admins | Yes |
| `delete_workspace` | Delete a workspace with its posts, feeds, inbox items, API keys and connect links | Yes |
| `list_members` | List the members of a workspace with their workspace role and organization roles | No |
| `remove_member` | Remove a member from a workspace; they stay in the organization | Yes |
| `remove_organization_member` | Remove a member from the organization and every workspace in it | Yes |
| `list_invitations` | List the invitations that include a workspace, newest first | No |
| `send_invitation` | Email an invitation to the organization and one or more workspaces, each with a role | Yes |
| `revoke_invitation` | Revoke a pending invitation | Yes |

### Posts

| Tool | What it does | Changes data |
| --- | --- | --- |
| `create_post` | Create a post: publish immediately, schedule, or save as draft (a draft can carry a planned date). Takes first comments with images, per-platform thumbnails, image shapes and media, Instagram and Facebook story sharing, Instagram collaborators, user tags, AI labels and Reel audio, Facebook text backgrounds and link carousels, LinkedIn reshares, X quotes of the account's own posts, threads of replies with images, Tumblr tags, WordPress titles, categories, tags and draft or pending-review status, Reddit subreddits or the account's own profile, titles and flairs, Snapchat stories and Spotlights, the YouTube audio language, Google Business Profile events and offers, a posting queue's next free time, and manual channels or accounts you post to by hand | Yes |
| `validate_post` | Dry-run `create_post` with the same input: every problem, per account, without creating anything | No |
| `get_post` | Get full details of a single post by ID | No |
| `list_posts` | List posts with filters by status, platform, label, date range | No |
| `list_labels` | List the workspace's labels; pass their `id`s as `labelIds` on a post or as the `list_posts` filter | No |
| `create_label` | Create a label with a name and a hex color, for example one per brand; the name must be new to the workspace | Yes |
| `set_post_labels` | Replace every label of one post in any status, published posts included; nothing changes on the platform | Yes |
| `update_post` | Update a scheduled or draft post, or a post that failed on every platform, which becomes a draft again | Yes |
| `delete_post` | Delete a post record; cancels a draft or scheduled post, never removes content already live | Yes |
| `unschedule_post` | Turn a scheduled post back into an undated draft without deleting it | Yes |
| `list_posting_queues` | List the workspace's posting queues with their weekly times and next free slots; pass an `id` as `queueId` | No |
| `publish_draft` | Publish a draft post immediately or schedule it. Without a date, a draft with a future planned date is scheduled for it and any other draft publishes now; `publishNow: true` publishes now regardless, and `queueId` puts it in a posting queue | Yes |
| `list_post_results` | Check per-platform posting results, success or failure with error details | No |
| `update_published_post` | Change the text of a live post on the platform: caption or message, plus title and tags on YouTube and title on Pinterest. Works on YouTube, Facebook (text and link posts), LinkedIn, Google Business, Mastodon, Telegram and Pinterest | Yes |
| `mark_manual_post_posted` | Mark an entry you posted by hand (a manual channel or a post-it-myself account) as published, with its link | Yes |
| `retry_failed_platforms` | Retry publishing on platforms that failed | Yes |
| `bulk_schedule_posts` | Schedule up to 100 posts at once, at set times or into a posting queue | Yes |
| `validate_bulk_posts` | Dry-run `bulk_schedule_posts`: one validation report per item | No |

### Media

| Tool | What it does | Changes data |
| --- | --- | --- |
| `upload_media` | Upload images, videos or documents from ChatGPT attachments, public URLs or base64 and get `mediaUrls` for a post | Yes |
| `get_upload_urls` | Mint presigned upload URLs for larger files; PUT the bytes, then use `publicUrl` | Yes |
| `open_upload_widget` | Show an upload box in ChatGPT or Claude chat so the user can add files from their device; the box sends back the `mediaUrls`. Where the box can't show (Claude Cowork, Claude Code), it returns an upload link instead; call it again with `uploadId` to get the `mediaUrls` | Yes |

### Platform options

| Tool | What it does | Changes data |
| --- | --- | --- |
| `search_instagram_audio` | Search Instagram music and original sounds to add to a Reel | No |
| `list_pinterest_boards` | List the boards of a Pinterest account; pass a board `id` as `pinterestConfigs[].boardId`, or its name as `boardName` (not both) | No |
| `list_reddit_subreddits` | List the subreddits a Reddit account can post to, with the media each allows and its flairs; pass a `name` as `redditConfigs[].subreddit` and a flair `id` as `flairId` | No |
| `list_youtube_playlists` | List the playlists of a YouTube channel, private and unlisted ones included; pass a playlist `id` as `youtubeConfigs[].playlistId` | No |
| `list_wordpress_categories` | List the categories of a WordPress site; pass their `id`s as `wordpressConfigs[].categoryIds` | No |
| `resolve_linkedin_organization` | Look up a LinkedIn company page by its URL or vanity name and get the `mention` to paste into a LinkedIn post | No |
| `search_linkedin_followers` | Search the people who follow a LinkedIn company page, by name or profile URL, and get the `mention` to paste into a LinkedIn post. Takes a LinkedIn account with `supportsLinkedInFollowerSearch: true` | No |

### Recurring posts

| Tool | What it does | Changes data |
| --- | --- | --- |
| `list_recurring_posts` | List recurring posts (daily, weekly, monthly or yearly series made with `recurrence` on `create_post`) by status | No |
| `get_recurring_post` | Get one recurring post with its schedule, status and next occurrence | No |
| `pause_recurring_post` | Pause a recurring post and delete its upcoming scheduled post | Yes |
| `resume_recurring_post` | Resume a paused recurring post from the next occurrence after now | Yes |
| `delete_recurring_post` | Stop a recurring post for good; posts already published are kept | Yes |

### RSS feeds

| Tool | What it does | Changes data |
| --- | --- | --- |
| `list_rss_feeds` | List the RSS and Atom feeds that turn new items into posts, with why a paused one stopped | No |
| `get_rss_feed` | One RSS feed with its settings and status | No |
| `preview_rss_feed` | Fetch a feed without saving it and show the 5 newest items as posts | No |
| `create_rss_feed` | Connect a feed: each new item becomes a draft, a scheduled post or a published post on the target accounts | Yes |
| `update_rss_feed` | Change a feed's targets, mode, template, keywords or interval | Yes |
| `delete_rss_feed` | Stop a feed for good; its posts stay | Yes |
| `list_rss_feed_items` | What a feed did with each item: posted, filtered, skipped or failed | No |
| `pause_rss_feed` | Pause a feed | Yes |
| `resume_rss_feed` | Resume a paused feed | Yes |
| `check_rss_feed` | Check a feed now instead of waiting for its interval | Yes |

### Analytics

| Tool | What it does | Changes data |
| --- | --- | --- |
| `get_analytics_overview` | Views, likes, comments, shares, followers and engagement rate for a date window, with the change against the previous window | No |
| `get_analytics_timeseries` | The same metrics bucketed by day, week or month | No |
| `get_platform_breakdown` | The same metrics split per platform, with the metrics each platform reports | No |
| `list_post_analytics` | Per-post metrics, sortable by any metric, for top-post and "how did this post do" questions. `includeImages` also returns each post's image so the model can study the visual style | No |
| `list_top_posts` | The best posts in a window by one metric, in one call, with their images on `includeImages` | No |
| `list_discovered_posts` | Posts found on the connected accounts that were not published through AdaptlyPost, with their images on `includeImages` | No |
| `get_analytics_sync_status` | When each account last synced and whether one needs reconnecting for analytics | No |
| `trigger_analytics_sync` | Refresh analytics now (once per 15 minutes per workspace) | Yes |

### Inbox

The inbox holds comments on the account's posts (Facebook, Instagram, Threads, YouTube, Bluesky, Mastodon and LinkedIn), mentions (Facebook, Instagram, Threads, Bluesky and Mastodon), direct messages (Facebook, Instagram, Bluesky and Mastodon) and Google Business Profile reviews. TikTok and X have no inbox. It syncs every 10 minutes per account. An account that lacks a platform permission for a channel shows `RECONNECT_REQUIRED` in `get_inbox_summary`, and a write to it answers 403 `inbox_reconnect_required`: reconnect the account in AdaptlyPost.

| Tool | What it does | Changes data |
| --- | --- | --- |
| `get_inbox_summary` | Unread counts per channel, and per account which channels work, need a reconnect or are unsupported | No |
| `refresh_inbox` | Sync the inbox now instead of waiting for the next 10-minute run | Yes |
| `list_inbox_comments` | Comments on the account's posts, newest first, filtered by account, platform, status, date, text or post | No |
| `get_inbox_comment` | One comment with its parent and the replies under it, and with `includePostVideo` the video file of the commented Instagram or Facebook post | No |
| `reply_to_inbox_comment` | Post a public reply to a comment from the account | Yes |
| `hide_inbox_comment` | Hide a comment on the platform | Yes |
| `unhide_inbox_comment` | Show a hidden comment again | Yes |
| `like_inbox_comment` | Like a comment (Facebook, Bluesky, Mastodon, LinkedIn) | Yes |
| `unlike_inbox_comment` | Take back a like | Yes |
| `delete_inbox_comment` | Delete a comment where the platform allows it | Yes |
| `update_inbox_comments_status` | Mark comments unread, read or done in AdaptlyPost | Yes |
| `list_inbox_mentions` | Posts and comments that mention the account | No |
| `reply_to_inbox_mention` | Post a public reply to a mention | Yes |
| `update_inbox_mentions_status` | Mark mentions unread, read or done | Yes |
| `list_inbox_conversations` | Direct message conversations, most recent first | No |
| `get_inbox_conversation` | One conversation with its messages | No |
| `send_inbox_message` | Send a direct message; Facebook and Instagram allow it within 24 hours of the person's last message | Yes |
| `update_inbox_conversations_status` | Mark conversations unread, read or done | Yes |
| `list_inbox_reviews` | Google Business Profile reviews, filtered by rating and whether they have a reply | No |
| `reply_to_inbox_review` | Post or replace the location's reply to a review | Yes |
| `delete_inbox_review_reply` | Delete the location's reply to a review | Yes |
| `update_inbox_reviews_status` | Mark reviews unread, read or done | Yes |

### Webhooks

| Tool | What it does | Changes data |
| --- | --- | --- |
| `list_webhooks` | List webhook endpoints and their delivery state | No |
| `get_webhook` | One webhook endpoint | No |
| `create_webhook` | Register an endpoint for the post, account and image events, or for the events you pick, inbox events and `post.manual_due` included; the signing secret is shown only in this response | Yes |
| `update_webhook` | Change an endpoint's URL or events, or turn it off and on | Yes |
| `delete_webhook` | Delete an endpoint | Yes |
| `test_webhook` | Send a signed `webhook.test` event and see how the endpoint answered | Yes |

### AI captions

| Tool | What it does | Changes data |
| --- | --- | --- |
| `generate_caption` | Write a caption from a prompt, kept within a platform's character limit; 2 AI credits | Yes |
| `refine_caption` | Rewrite an existing caption from an instruction, or continue a partial one; 2 AI credits | Yes |

## Roles, permissions and safety

- Every call runs under a workspace role: Admin, Editor, Contributor or Viewer. The sign-in acts with your own role in each workspace.
- Admin does everything. Editor creates, schedules and publishes. Contributor creates and edits its own drafts, uploads media and generates captions, but cannot schedule, publish, retry, bulk schedule or delete non-drafts. Viewer only reads. To keep Claude from posting on its own, sign in as a Contributor.
- An action outside the role answers 403 with `code: permission_denied`. The tool tells Claude to save a draft and ask a workspace member to publish, not to retry.
- Read-only tools carry `readOnlyHint`, so Claude Code asks before creating, scheduling, publishing or deleting anything.
- `generate_caption` and `refine_caption` spend AdaptlyPost AI credits on every call: 2 credits per caption.
- Creating and deleting workspaces, removing members and managing invitations need Admin, and creating or deleting a workspace or removing someone from the organization also needs an organization owner or admin. The agent confirms before it deletes a workspace, removes a member or revokes an invitation, and shows what will go.
- Editing a live post needs Admin or Editor and changes what people already see. The agent shows the account, the current text and the new text, and edits only after you confirm.
- Moving an account to another workspace needs Admin and an organization owner or admin. The agent previews the move with `preview_account_move`, names the account and the target workspace, and moves it only after you confirm.
- Every role can read the inbox. Replying, messaging, hiding, liking, deleting and marking inbox items need Admin or Editor. Replies and messages reach real people, so the agent shows the text and what it answers before it sends.
- Without an API-capable plan every call answers 403 with `code: subscription_required`. A 429 carries `Retry-After`.

## FAQ

**Do I need an API key?**
No. Run `/mcp`, pick `adaptlypost` and sign in with the email you use on AdaptlyPost. The plugin never asks for a key.

**Will the agent post without asking me?**
Every tool that creates, schedules, publishes or deletes is marked as a write, so clients that confirm writes ask first. For a hard limit, use a Contributor role: it can only save drafts.

**Which platforms can I post to?**
Instagram, TikTok, YouTube, X (Twitter), LinkedIn, Facebook, Pinterest, Threads, Bluesky, Mastodon, Google Business Profile, Tumblr, Telegram, WordPress, Reddit and Snapchat.

**Can it answer comments and messages?**
Yes. The inbox tools read and answer comments on Facebook, Instagram, Threads, YouTube, Bluesky, Mastodon and LinkedIn, mentions on Facebook, Instagram, Threads, Bluesky and Mastodon, direct messages on Facebook, Instagram, Bluesky and Mastodon, and Google Business Profile reviews. They can also hide, like and delete comments where the platform allows it. Webhooks can send `comment.created`, `comment.replied`, `mention.created`, `message.received` and `review.created` when you list them in `events`.

**Why does a channel say `RECONNECT_REQUIRED`?**
The account was connected before AdaptlyPost asked for that permission, its token expired, or the platform has not approved the permission yet (Messenger and Instagram direct messages and Threads mentions depend on Meta's review). Reconnect the account in AdaptlyPost; retrying the call will not help.

**Can it upload my own photos and videos?**
Yes. `upload_media` takes public URLs, base64 or ChatGPT attachments; `open_upload_widget` shows an upload box in ChatGPT and Claude, or gives an upload link where a box can't show.

**Can it label posts by brand or client?**
Yes. `create_label` makes a label with a name and a color (you can also create them in the AdaptlyPost app), and `list_labels` returns their ids. Pass them as `labelIds` on `create_post` or `update_post`, and filter `list_posts` by them. `set_post_labels` changes the labels of any post, published ones included. Labels stay inside AdaptlyPost and are never sent to a platform.

**What if my video is too long for TikTok, or X takes only 4 images?**
Give that platform its own media with `platformMedia`, such as a shorter cut for TikTok or four of the images for X. The other platforms keep the post's media. AdaptlyPost checks each override against its own platform's limits only.

**How do I post to Reddit?**
Connect the Reddit account in AdaptlyPost, then ask for the post. `list_reddit_subreddits` lists the subreddits the account can post in, the media each one allows and its flairs. Every Reddit post needs a title and either a subreddit or your own profile: ask for "my Reddit profile" and the agent sends `target: "PROFILE"`. A subreddit that requires a flair needs one. Whether a profile takes images or video depends on that profile. Reddit has no first comments, threads or analytics.

**How do I post to Snapchat?**
Connect the Snapchat account in AdaptlyPost. AdaptlyPost connects it through bundle.social, so Snapchat asks you to approve bundle.social when you sign in. Posts go to your Snapchat Public Profile, the only kind AdaptlyPost can post to. A post is one photo (JPEG or PNG) or one video (MP4, 5 seconds to 5 minutes). It goes up as a Public Story for one day unless you ask for two days, three days or a week, and a story carries no text. A video can go to Spotlight instead, with the post text, up to 160 characters, as its description; Snapchat reviews a Spotlight before it goes live. Snapchat has no first comments, threads or analytics.

**Can it plan posts for places AdaptlyPost can't post to, such as Substack?**
Yes. Add a manual channel in the AdaptlyPost app and it shows up in `list_accounts`. A post planned for it, or for a connected account you mark as "post it myself", waits as `AWAITING_MANUAL` at its time and AdaptlyPost reminds you. Once you post it, `mark_manual_post_posted` marks it published with its link.

**Can it use my posting queues?**
Yes. `list_posting_queues` lists the queues you set up in the app with their next free times. Pass a queue's `id` as `queueId` on `create_post`, `publish_draft` or `bulk_schedule_posts` and the post takes the queue's next free slot, or the first one with `queuePosition: FIRST`. Queues are created and edited in the app.

**Can it change a post that's already published?**
Yes, the text. `update_published_post` changes the caption or message of a live post on YouTube, Facebook (text and link posts), LinkedIn, Google Business Profile, Mastodon, Telegram and Pinterest, plus the title on YouTube and Pinterest and the tags on YouTube. Media never changes, and the post keeps its link, analytics and comments. Instagram, X, Threads, TikTok, Bluesky, Reddit, Tumblr, WordPress and Snapchat don't allow it. `editableFields` on each platform entry of `get_post` and `list_post_results` says what can change. The agent shows you the new text and edits only after you confirm.

**Can I use AdaptlyPost outside Claude Code?**
Yes. Hermes Agent has its own plugin in [adaptlypost/hermes-plugin](https://github.com/adaptlypost/hermes-plugin). Claude Desktop, ChatGPT, Cursor, Windsurf, VS Code, Codex and Gemini CLI connect to the same server at `https://mcp.adaptlypost.com/mcp`. The setup for each is in [adaptlypost/agent](https://github.com/adaptlypost/agent#setup-by-client).

## Links

- Product: [adaptlypost.com](https://adaptlypost.com)
- AI agents: [adaptlypost.com/features/agents](https://adaptlypost.com/features/agents)
- Hermes Agent plugin: [adaptlypost/hermes-plugin](https://github.com/adaptlypost/hermes-plugin)
- Skill, MCP server and Gemini extension: [adaptlypost/agent](https://github.com/adaptlypost/agent)
- Privacy policy: [adaptlypost.com/privacy](https://adaptlypost.com/privacy)

## License

MIT
