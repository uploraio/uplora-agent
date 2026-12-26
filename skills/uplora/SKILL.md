---
name: uplora
description: Draft, check and schedule social media posts to TikTok, Instagram, YouTube, Facebook, X, LinkedIn, Threads, Bluesky, Pinterest, Mastodon, Google Business Profile, Telegram, Discord, Tumblr, WordPress and Slack through Uplora, and report how posts are doing. Use when the person asks to post, schedule, plan, move or check social posts, or asks what's scheduled or what failed.
---

# Uplora

Uplora is the person's posting studio: their connected social accounts (TikTok, Instagram, YouTube, Facebook, X, LinkedIn, Threads, Bluesky, Pinterest, Mastodon, Google Business Profile, Telegram, Discord, Tumblr, WordPress and Slack), a library of videos, photos and documents, drafts, a schedule, a posting plan and analytics. You act as one person in one workspace, never with more rights than they have there.

## Connect

Use one of these, in this order:

1. **MCP server (best):** `https://uplora.io/api/mcp` (Streamable HTTP). The client signs in with Uplora and the person picks what you may do. The tools are listed below.
2. **CLI, when you work in a terminal:** `npm install -g uplora`, then the person runs `uplora login` themselves and picks what you may do. Every command answers JSON with `--json`, `uplora help` lists them, and `uplora skill` prints how to work with them.
3. **REST API:** ask the person for an API key. They make one in Uplora under **AI agents and API**; it starts with `upl_`. Send it as `Authorization: Bearer <key>` to `https://uplora.io/api/v1/...`. JSON in, JSON out. Keep the key out of files you share or commit.
4. An MCP client that only takes an address can use `https://uplora.io/api/mcp?key=<key>`. Use the header whenever you can.

What a connection may do is set by the person, and never goes past their role:

- **Drafts only**: read accounts, files, posts and their numbers; add files from a web address; make, change and check drafts; send them for review.
- **Drafts and scheduling**: all of that, and schedule, add to the queue, move and take back scheduled posts and reposts.
- **Everything**: all of that, and post right away, retry what failed, and change or delete posts that are live.

## How to work

1. Start with `get_workspace` (`GET /api/v1/me`): the time zone, the person's role and what you may do. Then `list_accounts` (`GET /api/v1/accounts`) for account ids.
2. Make drafts first (`create_draft`, `POST /api/v1/posts`). A draft never posts, and the person sees it in Uplora.
3. Check before you schedule (`check_post`, `POST /api/v1/check`) and fix every issue it reports. When one caption won't suit every platform, give an account its own caption (`per_account` in MCP, `targets` in REST).
4. Schedule only when asked (`schedule_post`, `POST /api/v1/posts/{id}/schedule`). `at` is an ISO 8601 time, `"next"` for the next open time in their posting plan, or `"now"` only when they asked to post right away. A time without an offset is read on the workspace's clock, and `taken_as` in the answer says how it was read.
5. Say what happened: which accounts, when (in their time zone), and anything left out and why (`left_out`).
6. Files come from the Uplora library (`list_media`, `GET /api/v1/media`). One that's on the web goes in with `import_media` (`POST /api/v1/media/import`): the address of the file itself, one that opens without a login. For a file on the person's own device, ask them to add it in Uplora, or use `uplora upload` in a terminal.
7. A refusal says why and what to do. Pass it on in plain words; don't send the same request again unchanged.
8. Never delete a draft or a live post, change a live post, post now or retry without the person asking for it.
9. YouTube takes drafts only. Draft and check it, then give the person the post's `open_in_uplora`: they schedule it there. If other accounts should go out by themselves, give YouTube a draft of its own. Its channel, playlists, links and numbers stay in Uplora.

## Common asks

- "What's scheduled this week?": `list_posts` with status `scheduled`, then say each one's time in their time zone.
- "Did anything fail?": `list_posts` with status `failed`, `get_post` for each account's reason, and offer `retry_post` (needs Everything).
- "There's a typo in yesterday's post": `get_post`, show the person the new words, then `edit_live_post` (needs Everything). Say where it couldn't change.
- "Take that post down": say it can't be undone, ask which platforms, then `delete_live_post`.
- "Move Thursday's post to Friday": `reschedule_post` with the new time. It stays scheduled.
- "Post this picture: https://...": `import_media` with the address, then `create_draft` with the id it gives.
- "Repost this on Friday morning": `schedule_repost` with the post's link, the accounts on that platform and the time.
- "Post this PDF on LinkedIn": find it with `list_media` (kind `document`) or bring it in with `import_media`, then `create_draft` for the LinkedIn account alone. LinkedIn shows it as pages to swipe through, and its title is `options.title`.
- "Check this caption everywhere": `check_post` with the caption and every account id; report each platform's issues.
- "Plan next week from these videos": `list_media`, then `list_open_times`, then one draft per video. Schedule only if they asked.
- "How are my posts doing?": `get_insights`, with `list_posts` for anything that failed. For one post, `get_post_insights`.
- "Pin this to my recipes board": `list_choices` with the Pinterest account shows its boards; the board's id goes in `options.board`. It also shows TikTok audiences and WordPress categories.

## Each platform's rules

- TikTok: takes up to 35 photos, a video; caption up to 2,200 characters; videos over 10 min may be refused; at most 5 hashtags; no first comment; links in captions aren't clickable.
- Instagram: takes up to 20 photos, a video; caption up to 2,200 characters; videos up to 15 min; at most 5 hashtags; takes a first comment; links in captions aren't clickable.
- YouTube: takes a video (a video only); caption up to 5,000 characters; at most 60 hashtags; takes a first comment.
- Facebook: takes text alone, up to 10 photos, a video; caption up to 63,206 characters; takes a first comment.
- X: takes text alone, up to 4 photos, a video; caption up to 280 characters (links count as 23; longer goes out as a thread); a monthly allowance of X posts and of X posts with a link (each thread part and reply counts; check_post shows what's left); videos over 2 min may be refused; takes a first comment.
- LinkedIn: takes text alone, up to 20 photos, a video, or one document with nothing beside it (PDF, Word or PowerPoint, up to 300 pages, shown as pages to swipe through, with a title of up to 58 characters in options.title); caption up to 3,000 characters; videos up to 30 min; takes a first comment.
- Threads: takes text alone, up to 20 photos, a video; caption up to 500 characters; videos up to 5 min; takes a first comment.
- Bluesky: takes text alone, up to 4 photos, a video; caption up to 300 characters; videos up to 3 min; takes a first comment.
- Pinterest: takes up to 5 photos, a video; caption up to 500 characters; videos up to 15 min; no first comment; links in captions aren't clickable.
- Mastodon: takes text alone, up to 4 photos, a video; caption up to 500 characters; takes a first comment.
- Google Business: takes text alone, one photo; caption up to 1,500 characters; no first comment; an update unless options.gbp.type is offer or event, which need a title (58 characters at most) and start and end dates; no phone numbers in the text; links in captions aren't clickable.
- Telegram: takes text alone, up to 10 photos, a video; caption up to 4,096 characters; no first comment.
- Discord: takes text alone, up to 10 photos, a video; caption up to 2,000 characters; no first comment.
- Tumblr: takes text alone, up to 10 photos, a video; caption up to 10,000 characters; videos up to 10 min; at most 30 hashtags; no first comment.
- WordPress: takes text alone, up to 20 photos, a video; caption up to 60,000 characters; at most 20 hashtags; no first comment.
- Slack: takes text alone, up to 10 photos, a video; caption up to 4,000 characters; no first comment.

## MCP tools

- `get_workspace`: Who this connection acts as: the Uplora workspace and its time zone, the person's role, the accounts they may post as, and what this connection may do (drafts only, drafts and scheduling, or everything). Use it to know what can be done here, and whose clock times are on.
- `list_accounts`: The social accounts connected to the workspace: id, platform, handle, the groups they're in, whether each needs a fresh login, and whether this connection can schedule or post to it. A YouTube channel comes without its name, and takes drafts only. The ids are what account_ids takes.
- `list_choices`: What one account has to choose from for settings only its platform knows, read there now: a Pinterest account's boards (options.board; a pin needs one), a WordPress site's categories (options.wordpress.categories), and who TikTok lets the account post to and whether comments, duets and stitches can be on (options.tiktok). Use it when a post needs one of these settings.
- `list_media`: Videos, photos and documents (PDF, Word, PowerPoint) in the Uplora library, newest first: id, name, size, shape, length or pages, and alt text. Use it to find a file for a post: the ids are what media_ids takes. When has_more is true, next_cursor sent as cursor gives the ones before.
- `import_media`: Copies a picture, video or document from a web address into the person's Uplora library, and answers its id for media_ids. It has to be the file's own address, one anyone can open: not a web page with a picture on it, and not one behind a login. Share links from Dropbox and Google Drive work when anyone with the link can open them. MP4, MOV, JPEG, PNG, WebP, PDF, Word or PowerPoint. A big video can take a few minutes. For files the person owns or may use.
- `update_media`: Changes a file in the library: its alt text (what's in a picture, for people who can't see it), its name, or the moment a video's cover is taken from. What's sent replaces what was there, and posts that aren't out yet go out with it. Use it to describe a picture or pick a video's cover frame.
- `list_posts`: The workspace's posts, most recently changed first: status, how the caption starts, when each goes or went out, and where. Use it for questions like "what's scheduled next week?" (status, from and to), "did anything fail?" (status failed) or "when did we last post about the summer sale?" (search, which looks through every post however old and says where the words were found). A long caption is cut here; get_post has all of it. When has_more is true, next_cursor sent as cursor, with the same filters, gives the ones before.
- `get_post`: One post in full: its words, files, each account's own words and settings, how it went out on each (the link, or why it failed), and where it stands in review.
- `check_post`: Checks a caption and files against each platform's rules, without saving or posting anything: what each account gets (a Reel, a thread of 2...), whether it can go out, the characters used against the limit, and every issue with its fix. Use it on a post before it's scheduled, or to see what a change would do: with post_id it checks a saved post, with whatever else is sent on top.
- `create_draft`: Saves a new draft in Uplora, for one account or many. Nothing is posted: it waits in Posts, where the person can see it and change it. One caption goes to every account, and per_account gives an account its own words and settings where one caption won't fit them all.
- `update_draft`: Changes a saved draft. Only what's sent changes, and it replaces what was there: per_account changes the accounts it names and leaves the rest, and account_ids, when sent, is the whole list of where the post goes. For drafts only: a scheduled post has to be a draft again first.
- `delete_draft`: Deletes a draft for good. It can't be undone. Its files stay in the library. Only drafts can be deleted.
- `send_for_review`: Hands a draft to the workspace's owner and managers to approve, and tells them it's there. A time can be suggested with it. For people whose role doesn't post, or who can't post as one of its accounts.
- `schedule_post`: Schedules a saved draft to go out on its accounts, or posts it right away. These are real posts on real accounts. at is a time, "next" for the next open time in the person's posting plan, or "now". It goes through the same checks as in Uplora: an account that isn't ready is left out and listed in left_out with why, and the rest go out. A draft that goes to YouTube isn't scheduled from here: the answer has the link where a person does it.
- `reschedule_post`: Moves a scheduled post to another time. Its words, files and accounts stay as they are. Works as long as nothing of it has gone out yet. One that goes to YouTube is moved by a person, in Uplora.
- `unschedule_post`: Takes a scheduled post off the calendar: it won't go out, and is a draft again. Works as long as nothing of it has gone out yet.
- `retry_post`: Tries a post again, right away, on the accounts where it failed. Where it already went out nothing changes, and a person retries YouTube in Uplora. With target_id it tries just one account.
- `edit_live_post`: Changes the words of a post that's already live, on the platforms themselves, where everyone sees it. Works on Facebook, LinkedIn, Telegram, Discord, Slack, Mastodon, Tumblr, WordPress and Google Business; a person changes a YouTube video in Uplora, and the others don't let apps change a post. Without account_ids it changes every account that shows the post's own caption. The answer says how it went on each.
- `delete_live_post`: Deletes a post that's already live from the platforms themselves. It can't be undone, and its likes and comments go with it (WordPress keeps it in the site's trash). Uplora can't delete a post on Instagram, Threads or TikTok, and a person deletes a YouTube video in Uplora. Its page and numbers stay in Uplora. The answer says how it went on each account.
- `list_reposts`: Reposts set in Uplora: what didn't go out first, then what's waiting, soonest first, then the last few that went out. Each says whose post it is, the account that reposts it, when, and why it failed if it did.
- `schedule_repost`: Presses a platform's own Repost on a post, at a set time or right away, from one or more accounts on that platform: X, Threads, Bluesky, Mastodon, LinkedIn or Tumblr. The post can be the person's own or anyone's (on Threads, only their own). It isn't a new post and takes no words. Everyone who follows those accounts can see it.
- `reschedule_repost`: Moves a repost that's still waiting to another time, or tries one that failed again, at a set time or right away.
- `delete_repost`: Takes away a repost that hasn't gone out yet, or one that failed. One that went out stays on the platform.
- `list_open_times`: The coming open times in the person's posting plan, soonest first, in UTC and in their time zone. A time is open when none of these accounts has a post then. Use it to offer times to choose from, or to spread a few posts over the coming days. The first one is where "next" puts a post.
- `get_insights`: How the workspace's accounts did against the period before: views, engagement and followers, each account's numbers, the top posts, takeaways in plain words and each account's best time to post. For the last 7, 28 or 90 days, or 12 months. null means the platform doesn't share that number, and numbers_read_at says how old they are. YouTube isn't counted: its numbers are only in Uplora.
- `get_post_insights`: One post's views, likes, comments, shares and saves on each account it went out on but YouTube, and when they were read. With what only some platforms share (reach, watch time, clicks), a poll's results and the last 14 days. null means the platform doesn't share that number, and note says why there are none. Uplora reads them on its own, often in a post's first days and less after.

## REST API

Base: `https://uplora.io`. Every call needs `Authorization: Bearer upl_...`. Full reference: https://developers.uplora.io/reference. OpenAPI: https://uplora.io/openapi.json.

| Method | Path | MCP tool | What it does |
| --- | --- | --- | --- |
| GET | `/api/v1/me` | `get_workspace` | The workspace, its time zone, the person's role and what the key may do. |
| GET | `/api/v1/accounts` | `list_accounts` | Connected accounts with their ids, groups, and whether the key can schedule or post to each. A YouTube channel comes without its name, and takes drafts only. |
| GET | `/api/v1/accounts/{id}/boards` | `list_choices` | A Pinterest account's boards, for options.board. A pin needs one. |
| GET | `/api/v1/accounts/{id}/categories` | `list_choices` | A WordPress site's categories, the most used first, for options.wordpress.categories. |
| GET | `/api/v1/accounts/{id}/audiences` | `list_choices` | Who TikTok lets this account post to right now, for options.tiktok.privacy, and whether comments, duets and stitches can be on. |
| GET | `/api/v1/media` | `list_media` | Library files, newest first, a page at a time. |
| GET | `/api/v1/media/{id}` |  | One library file, with a link to download the original. |
| PATCH | `/api/v1/media/{id}` | `update_media` | Changes a library file: alt_text, name, or cover_ms, the moment a video's cover is taken from. Posts that aren't out yet go out with it as it is then. |
| POST | `/api/v1/media/import` | `import_media` | Copies a picture, video or document from a web address into the library: url, with name, alt_text and cover_ms if you like. Answers the file, ready to go on a post. |
| POST | `/api/v1/uploads` |  | Starts putting a file in the library: checks its type, size and the plan's room, and answers links to send it straight to storage, in parts. |
| POST | `/api/v1/uploads/{id}/parts` |  | More part links for an upload, up to 50 at a time. |
| POST | `/api/v1/uploads/{id}/complete` |  | Checks every part arrived; the file is then ready in the library. |
| DELETE | `/api/v1/uploads/{id}` |  | Throws away an upload that stopped part way. |
| GET | `/api/v1/posts` | `list_posts` | Posts, most recently changed first, a page at a time. Ask for only some: by where they stand, words in them, accounts, platforms, or when they go or went out. |
| POST | `/api/v1/posts` | `create_draft` | Makes a draft. Nothing is posted. |
| GET | `/api/v1/posts/{id}` | `get_post` | One post in full: words, files, each account's settings, how each went out, review state. |
| GET | `/api/v1/posts/{id}/insights` | `get_post_insights` | One post's numbers on each account it went out on but YouTube: views, likes, comments, shares, saves, what only some platforms share, a poll's results, and when they were read. |
| PATCH | `/api/v1/posts/{id}` | `update_draft` | Changes a draft. Only what you send changes: targets changes only the accounts it names, and options only the settings it names. accounts, when it's sent, is the full list of where it goes. |
| DELETE | `/api/v1/posts/{id}` | `delete_draft` | Throws a draft away. Its files stay in the library. |
| POST | `/api/v1/check` | `check_post` | Runs every platform's checks without saving: a draft in the body, or post_id with changes on top. |
| POST | `/api/v1/posts/{id}/review` | `send_for_review` | Sends a draft to the owner and managers to approve, with an optional suggested_at. |
| POST | `/api/v1/posts/{id}/schedule` | `schedule_post` | Schedules after the same checks as the app. at: a time, "next", or "now" (needs Everything). A draft that goes to YouTube is refused, with the link where a person schedules it. |
| POST | `/api/v1/posts/{id}/unschedule` | `unschedule_post` | A scheduled post goes back to being a draft, if nothing went out yet. |
| POST | `/api/v1/posts/{id}/reschedule` | `reschedule_post` | Moves a scheduled post to another time, if nothing went out yet. at: an ISO 8601 time with its offset. A person moves one that goes to YouTube, in Uplora. |
| POST | `/api/v1/posts/{id}/retry` | `retry_post` | Tries the accounts that failed again, or one with target_id. A person retries YouTube, in Uplora. |
| POST | `/api/v1/posts/{id}/edit-live` | `edit_live_post` | Changes the words of a post that's live, or its title on WordPress, on the platforms themselves. A person changes a YouTube video, in Uplora. accounts: only on these; everywhere that shows the post's own caption when left out. |
| POST | `/api/v1/posts/{id}/delete-live` | `delete_live_post` | Deletes a live post on the platforms themselves, for good, all but YouTube. accounts: the ids to delete it from, or "all". Its page and numbers stay in Uplora. |
| GET | `/api/v1/reposts` | `list_reposts` | Reposts: what didn't go out first, then what's waiting, soonest first, then the last few that went out. |
| POST | `/api/v1/reposts` | `schedule_repost` | Sets the platform's own Repost of a post, yours or anyone's, by its url, from one or more accounts on that platform: X, Threads, Bluesky, Mastodon, LinkedIn or Tumblr. at: a time, or "now" (needs Everything). |
| POST | `/api/v1/reposts/{id}/reschedule` | `reschedule_repost` | Moves a repost that's waiting to another time, or tries one that failed again. at: a time, or "now" (needs Everything). |
| DELETE | `/api/v1/reposts/{id}` | `delete_repost` | Takes a repost away before it goes out, or one that failed. |
| GET | `/api/v1/insights` | `get_insights` | How the accounts are doing against the period before: totals, every day, each account, the top posts, takeaways in words and each account's best times. YouTube isn't counted. |
| GET | `/api/v1/webhooks` |  | The workspace's webhooks: where each one sends, what it's told about, for which accounts, and whether its messages arrive. The owner's key only. |
| POST | `/api/v1/webhooks` |  | Adds a webhook: url, events, and accounts when it's only for some. Answers it with its signing secret. The owner's key only. |
| DELETE | `/api/v1/webhooks/{id}` |  | Deletes a webhook, and its messages with it. The owner's key only. |
| GET | `/api/v1/slots/next` | `list_open_times` | The next open time in the posting plan. |
| GET | `/api/v1/slots` | `list_open_times` | The posting plan's times, day by day, each saying whether a post has it, and how many posts go out each day. |

A draft body: `{ "caption": "...", "first_comment": "...", "comment_delay": 5, "media_ids": ["..."], "accounts": ["<account id>"], "targets": [{ "account_id": "...", "caption": "...", "options": { ... } }] }`.
`PATCH` changes only what's sent. `targets` changes the accounts it names and adds new ones, `options` changes the settings it names, and null
clears one. `accounts`, when sent, is the full list. A field Uplora doesn't know is refused with the one you probably meant.
`"markdown": true` reads `**bold**` and `*italic*` in the words sent with it: real formatting on Telegram, Discord, Slack, Tumblr,
WordPress and YouTube, and letters that look it everywhere else, so keep them to a few words. Without it stars go out as typed.
`comment_delay` is how many minutes the first comment waits after the post is live (0 to 120; new posts wait 1).
`followup` is a reply posted under the post once its likes pass `followup_likes` (new posts start at 50), checked for 3 days
after it's live; each destination's `followup_state` says how it stands.
`poll` is `{ "answers": ["...", "..."], "days": 3 }`, 2 to 4 answers and 1, 3, 7 or 14 days: a real poll on X, LinkedIn, Threads,
Mastodon, Telegram and Discord, and a numbered list under the caption everywhere else. X, LinkedIn, Threads and Mastodon take a
poll or files, not both (`"options": { "media": [] }` on that account sends the poll alone). Null removes it.
A cover picked for a video goes on YouTube and Facebook once it's up: `cover_at` is set until then, and `cover_error` says why
one didn't go on. The post is live either way.
`options.youtube.playlists` is up to 3 of the channel's playlists, by id or link, the video goes in once it's up: `playlist_at` is set until it's in them all, and `playlist_error` when one didn't take it: which one, and why, is in Uplora.
`options.youtube.related` is the video a Short should lead to. YouTube lets only a person set it: `related_to_set` is true, and
Uplora reminds them, until they say it's done.
A document (PDF, Word or PowerPoint, up to 100 MB and 300 pages) goes on LinkedIn, one a post with no other files beside it.
`options.title` is the title LinkedIn shows on it, 58 characters at most, made from the file's name when left out. No other platform
takes one: `"options": { "media": [] }` on that account sends the words alone.
A YouTube video goes out public unless that account's `options.privacy` says `unlisted` or `private`. Say it for each YouTube
account on the post, and never send `public` for a hidden one without asking the person.

Lists answer with `has_more` and `next_cursor`; send the cursor back as `cursor` for the rest. A call that makes something takes an
`Idempotency-Key` header, a word of your own: sent again with the same one, it gives back the first answer instead of a second post.

Errors come as `{ "error": { "code": "...", "message": "..." } }`. After a 429, wait as long as `Retry-After` says:

| Status | Code | Means |
| --- | --- | --- |
| 400 | `bad_input` | Something in the request is missing, misspelled or the wrong shape. The message names the field, where it is, and what it should be. Nothing was done. |
| 401 | `no_key` | No key was sent. Send Authorization: Bearer upl_... |
| 401 | `bad_key` | The key or token isn't one Uplora knows, or was sent in the address. |
| 401 | `key_off` | The key was switched off, the app was disconnected, or its person left the workspace. |
| 401 | `expired` | A sign-in token ran out. The app gets a new one with its refresh token. |
| 402 | `plan` | The workspace is on Free. The API, MCP and webhooks come with every paid plan: Starter, Creator and Studio. |
| 403 | `access` | The key's limit doesn't allow it (a drafts-only key scheduling, say). |
| 403 | `not_allowed` | The person's role doesn't allow it (an editor posting, a manager on someone else's account). |
| 403 | `paused` | The workspace's plan has no room for this person on its team right now. The key works again once it does. |
| 404 | `not_found` | That post, repost, account, file, upload or webhook isn't in this workspace, or there's no call at that address. |
| 409 | `incomplete` | An upload was finished before all of its parts arrived. Send the missing parts, then finish again. |
| 409 | `idempotency_key_in_use` | The first call with this Idempotency-Key is still running. Send it again in a few seconds for its answer. |
| 422 | `refused` | Uplora said no for a reason in the message, like a check that failed or a post that already went out. |
| 422 | `idempotency_key_reused` | This Idempotency-Key already came with a different call. Give each thing you do a key of its own. |
| 429 | `rate_limited` | Too many for now. Retry-After says how many seconds to wait, and the message what there was too much of. |
| 500 | `server_error` | Something broke on Uplora's side. Try again in a moment. |
| 503 | `try_again` | Uplora couldn't finish just now, or a platform didn't answer. Try again in a moment. |
