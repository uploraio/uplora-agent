# Uplora for AI agents

[![mcptry](https://mcptry.com/badge/io.uplora/uplora)](https://mcptry.com/servers/io.uplora/uplora)

Let Claude, ChatGPT, Cursor, Codex and other assistants write, check and schedule your social media posts, in your own
[Uplora](https://uplora.io) workspace. One post goes to TikTok, Instagram, YouTube, Facebook, X, LinkedIn, Threads, Bluesky,
Pinterest, Mastodon, Google Business Profile, Telegram, Discord, Tumblr, WordPress and Slack, and each of the 16 platforms can
have its own words.

- **MCP server:** 26 tools at `https://uplora.io/api/mcp`. Your assistant signs in with Uplora, so there's no key to paste. In the
  [MCP registry](https://registry.modelcontextprotocol.io/?q=io.uplora) it's `io.uplora/uplora`.
- **Skill:** [`SKILL.md`](skills/uplora/SKILL.md) teaches an assistant to draft first, check before it schedules, and every
  platform's rules.
- **CLI:** [`uplora`](https://www.npmjs.com/package/uplora) for agents that work in a terminal. Every command answers JSON.

## Claude Code

The plugin has the server and the skill:

```text
/plugin marketplace add uploraio/uplora-agent
/plugin install uplora@uplora
```

Then type `/mcp`, choose Uplora's server and sign in.

## Claude, ChatGPT and other assistants

Add this address as a connector or an MCP server, then sign in:

```text
https://uplora.io/api/mcp
```

Where that is, for each one: [Claude](https://developers.uplora.io/integrations/claude) ·
[ChatGPT](https://developers.uplora.io/integrations/chatgpt) · [Cursor](https://developers.uplora.io/integrations/cursor) ·
[VS Code](https://developers.uplora.io/integrations/vs-code) · [Codex](https://developers.uplora.io/integrations/codex) ·
[Gemini](https://developers.uplora.io/integrations/gemini) · [Grok](https://developers.uplora.io/integrations/grok) ·
[Perplexity](https://developers.uplora.io/integrations/perplexity) · [Devin](https://developers.uplora.io/integrations/devin) ·
[OpenClaw](https://developers.uplora.io/integrations/openclaw) ·
[any other MCP client](https://developers.uplora.io/integrations/any-mcp-client)

## Only the skill

```bash
npx skills add uploraio/uplora-agent
```

## In a terminal

```bash
npm install -g uplora
uplora login
uplora draft --text "Studio tour, part 2" --to instagram,linkedin --media studio-tour.mp4
```

[The CLI's guide](https://developers.uplora.io/guides/cli) has every command.

## Things to ask

- "What's scheduled this week, and did anything fail?"
- "Turn this blog post into a LinkedIn post and an X thread. Drafts only."
- "Post this picture on Friday at my next open time, everywhere but X."
- "There's a typo in yesterday's Facebook post. Fix it."
- "Which posts did best this month, and when should I post next?"

## YouTube takes drafts only

YouTube wants a person to approve every video. So an assistant writes and checks the draft, and you schedule it in Uplora. Your
channel's name, playlists and numbers stay in Uplora.

## You decide what it may do

You pick one when you connect. Uplora lists every connected assistant with what it may do, and **Disconnect** stops it at once.

| | It can |
| --- | --- |
| **Drafts only** | read your accounts, posts and numbers, write drafts, check them, and send them for review |
| **Drafts and scheduling** | all of that, and schedule, move and take back posts |
| **Everything** | all of that, and post right away, and change or delete posts that are live |

It never has more rights than you have in the workspace.

## What you need

An Uplora workspace on a [paid plan](https://uplora.io/pricing). The whole REST API, webhooks, n8n, Zapier and Make are in the
[developer docs](https://developers.uplora.io).

Questions: [hello@uplora.io](mailto:hello@uplora.io) · [Help](https://help.uplora.io)

[MIT](LICENSE)
