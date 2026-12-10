# PostDaily for Antigravity and Gemini CLI

Draft, schedule and publish social media posts from
[Antigravity](https://antigravity.google) or [Gemini CLI](https://geminicli.com)
with [PostDaily](https://www.postdaily.app):
Instagram, Facebook, TikTok, YouTube, X, Threads, Pinterest, Bluesky and
Mastodon. Ask in plain words. Each post is checked against the network's
rules before it is saved, drafts are the default, and publishing a post
immediately always needs your clear yes first.

You need a PostDaily account with at least one connected social channel.

This repository is both an Antigravity plugin (`plugin.json`,
`mcp_config.json`) and a Gemini CLI extension (`gemini-extension.json`). Both
use the same MCP server and the same `posting` skill.

## Install and connect

### Antigravity CLI

1. Download the plugin and install it:

   ```bash
   git clone https://github.com/GalaxyWayAI/postdaily-gemini-extension.git
   agy plugin install ./postdaily-gemini-extension
   ```

   Or, inside Antigravity, open `/plugin` and choose
   **+ Install from local directory...**.
2. In Antigravity, open `/plugin`, expand **postdaily** under **Installed**
   and choose **Sign in...**.

### Gemini CLI

1. Install the extension:

   ```bash
   gemini extensions install https://github.com/GalaxyWayAI/postdaily-gemini-extension
   ```

2. Start Gemini CLI and run `/mcp auth postdaily`.

Either way, PostDaily then opens in your browser: sign in, pick the
workspaces the app may use and what it can do (Full access, Drafts only or
Read only). Antigravity then shows a code on an antigravity.google page:
paste it into the CLI where it asks for the authorization code.

Change or revoke the connection any time in PostDaily under
**Settings → AI agents** (Antigravity is listed there as
**Google Antigravity**).

## Try it

- "List my PostDaily channels"
- "Draft a Bluesky and a Mastodon post about our new feature"
- "How did my posts do last month?"
- "When is the best time to post on Instagram?"

## What you get

- **PostDaily's MCP server** (`https://mcp.postdaily.app/mcp`): up to 22
  tools for channels, posts, the queue, media and analytics, and prompts
  such as planning a week of posts. Auth is OAuth; there is no API key to
  configure.
- **A skill** (`skills/posting`) that tells the agent how to use those
  tools well: look up channels before writing, write one text per network,
  check a post with `validate_post` before saving it, save drafts unless you
  asked to schedule or publish, and get your clear yes before anything goes
  out now.

## What this plugin runs and sends

- **MCP server:** the only network destination is PostDaily's own server,
  `https://mcp.postdaily.app/mcp`, reached after you sign in with OAuth. It
  receives the requests the agent makes with PostDaily's tools and nothing
  else. The app keeps the sign-in token on your computer.
- **Skill:** instructions only. It runs no commands.
- No local programs, no hooks, no telemetry, no credentials stored by the
  plugin, no other downloads.

## Safety

- **Publishing is live to real social accounts.** A post published now, or a
  scheduled post when its time comes, goes out on the network. Deleting a
  published post in PostDaily does not remove it from the network.
- PostDaily's server refuses to publish now, reply to a comment, or write
  into a second workspace unless the call carries an explicit confirmation,
  and the skill tells the agent to send it only after your clear yes. The
  app also asks you to allow tool calls unless you have told it to trust
  them.
- Drafts stay in PostDaily until you schedule or publish them there or ask
  the agent to.

## Development

This repository is published from PostDaily's main codebase, where the
plugin is kept in step with the MCP server it wraps. To check and try a local
copy:

```bash
agy plugin validate . --strict
gemini extensions link .
```

## Help

- [Connecting AI apps to PostDaily](https://www.postdaily.app/help/connect-ai-apps)
- [Privacy policy](https://www.postdaily.app/privacy)
- support@postdaily.app

## License

[MIT](./LICENSE)
