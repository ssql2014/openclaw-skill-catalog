# TweetClaw

## Summary
OpenClaw skill and plugin for X/Twitter automation: search tweets, search tweet replies, export followers, look up users, upload or download media, manage direct messages, monitor tweets, send webhook events, run giveaway draws, and post tweets or replies after approval.

## Source
- Repo: https://github.com/Xquik-dev/tweetclaw
- Skill: https://skills.sh/xquik-dev/tweetclaw
- npm: https://www.npmjs.com/package/@xquik/tweetclaw (`@xquik/tweetclaw@1.6.31`)
- ClawHub plugin: https://clawhub.ai/plugins/@xquik/tweetclaw

## Targets
- [x] OpenClaw agents
- [x] OpenClaw plugin runtime
- [x] Xquik API workflows

## Install Steps

### Skill
1. `npx skills add xquik-dev/tweetclaw`
2. Restart the OpenClaw session so the skill instructions load.

### Plugin
1. `openclaw plugins install @xquik/tweetclaw`
2. Set the Xquik API key in local OpenClaw configuration or environment.
3. Keep credentials out of git history and shared logs.

The OpenClaw install command uses the official npm package. ClawHub is the
discovery page while npm is the canonical install source.

## Verify
- `openclaw plugins list` includes `@xquik/tweetclaw`
- OpenClaw can call TweetClaw tools for tweet search or user lookup.
- Posting tools require explicit approval before creating tweets or replies.

## Notes
- Covers read workflows such as tweet search, reply search, follower export, user lookup, media download, monitors, and webhooks.
- Covers write workflows such as posting tweets, posting replies, media upload, direct messages, likes, follows, and retweets.
- Uses structured Xquik endpoints and local API-key configuration.
