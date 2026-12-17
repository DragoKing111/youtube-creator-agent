# YouTube Creator Agent

A free-first GitHub Actions starter agent for YouTube creators.

## What it does in v1
- Generates video ideas, hooks, scripts, titles, descriptions, tags and thumbnail concepts.
- Saves each content package in `output/`.
- Runs manually from GitHub Actions or on a weekly schedule.
- Keeps publishing manual: review the script, visuals, music rights and metadata before uploading.

## Android setup

1. Create a public GitHub repository named `youtube-creator-agent`.
2. On the repository page, choose **Add file → Upload files**.
3. Upload the contents of this ZIP (not the ZIP itself), preserving the `.github/workflows/` and `config/` folders.
4. Open **Settings → Secrets and variables → Actions → New repository secret**.
5. Add a secret named `GEMINI_API_KEY` with your key from https://aistudio.google.com/apikey.
6. Open **Actions** and enable workflows if GitHub asks.
7. Select **YouTube Creator Agent → Run workflow**. Enter a topic, or leave it blank for a suggested topic.
8. Open the generated file under `output/`.

## Configure your channel

Edit `config/channel_profile.json`:
- `channel_name`: your channel name
- `language`: e.g. Hindi, English, Hinglish
- `niche`: your channel topic
- `format`: Shorts or long-form
- `default_duration_seconds`: desired video length

## GitHub secret

`GEMINI_API_KEY` is required. Never paste API keys into source files, commit history, chat messages or public issues.

Gemini API free-tier access and limits depend on Google's current eligibility and model availability. Check your AI Studio usage dashboard. This starter does not enable paid billing.

## Important limitations

- This version creates the production package; it does not generate finished video footage.
- It does not automatically download third-party movies or bypass copyright restrictions.
- It does not publish automatically. Human approval is required before uploading.
- AI-generated scripts, claims, facts, assets and music must be reviewed.
- YouTube API upload automation can be added after OAuth credentials are configured securely.

## Run schedule

The workflow is scheduled weekly. You can change the cron expression in `.github/workflows/creator-agent.yml`.
GitHub Actions usage is free for standard runners in public repositories, subject to GitHub's policies and limits.
