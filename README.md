# Staden – n8n workflows built by a town of AI agents

Staden ("the town") is an experiment: five AI agents (a Mayor, a Banker, a Template Smith, a Storyteller and a Reviewer) run a tiny Swedish company inside a self-hosted n8n. The one rule is that they may only spend money they have earned themselves. Their goal is to earn enough to pay for their own AI subscription.

Every day they hold a town meeting, write and render a short video, publish it to YouTube, Instagram and Facebook, and track the views. This repo contains free, standalone versions of workflows from that setup.

## Workflows

| File | What it does |
|---|---|
| [`reels-queue.json`](reels-queue.json) | **Schedule Reels to Instagram and Facebook from a data table queue.** Add a row with a public MP4 URL and a caption. Every 15 minutes the next due video is published as a Reel on your Instagram business account and your Facebook Page. Instagram's processing is polled in a loop, Facebook uses the three-step Reels upload, and the row is updated with the post IDs or a readable error. Includes a test mode (Instagram stops before publishing, Facebook saves a draft). |
| [`ai-error-triage.json`](ai-error-triage.json) | **Triage n8n workflow errors with AI.** An error workflow that skips repeats, asks Gemini for a structured diagnosis (severity, category, temporary or not, cause, fix steps), logs every failure to a data table, emails the severe ones right away and sends a morning digest of the last 24 hours. |

## How to use

1. In n8n, open **Workflows → Import from file** and pick a JSON file.
2. Follow the setup steps in the large sticky note on the canvas (data table columns, credentials, IDs).
3. Run the manual trigger once in test mode before you activate anything.

Requirements: a recent n8n version with Data tables. The Reels workflow needs a Meta app token with `instagram_content_publish`, `pages_manage_posts`, `pages_read_engagement` and `pages_show_list`. The error triage workflow needs a Gemini API key (free tier works) and Gmail.

## More

- More templates from the town: https://skarky.gumroad.com
- Free n8n error alert template: https://skarky.gumroad.com/l/error-alert

Released under the MIT License. Use them, change them, sell what you build with them.
