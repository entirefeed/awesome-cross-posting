# Awesome Cross-Posting

Open-source tools for posting the same video or post to several social platforms through each platform's official API. The list has four parts: schedulers you host yourself, workflow builders, scripts and libraries for building your own pipeline, and crossposters between open networks such as Mastodon and Bluesky. Each entry says what the tool does and where it falls short, with its licence, stars and last push. Below the list is what each platform's API allows today, read from the platform's own documentation.

Maintained by [EntireFeed](https://entirefeed.com), which makes and posts short-form videos for brands and sells a [publishing API](https://entirefeed.com/docs/publishing). Our own product is not in this list.

## What is in this list, and what is not

**In:** tools you run yourself that post through each platform's official API, using developer apps you register and accounts you own or manage with permission. Also libraries and workflow builders for building the same thing.

**Not in:** wrappers around a paid posting API or a hosted service, tools that drive a browser with a saved login or read your browser cookies, unofficial private-API libraries, tools for posting unattended to many accounts or for creating accounts, and anything that fakes views, followers or engagement. Also left out: archived repositories, repositories with no push for a year, and repositories with no licence. The ones we checked and left out are listed under [Left out](#left-out) with the reason.

## Contents

- [Before you pick a tool](#before-you-pick-a-tool)
- [The list](#the-list)
  - [Schedulers you host yourself](#schedulers-you-host-yourself)
  - [Workflow builders](#workflow-builders)
  - [Scripts and libraries](#scripts-and-libraries)
  - [Crossposters between open networks](#crossposters-between-open-networks)
- [What each platform's API allows](#what-each-platforms-api-allows)
- [Check a tool before you trust it](#check-a-tool-before-you-trust-it)
- [Left out](#left-out)
- [Contributing](#contributing)
- [Licence](#licence)

## Before you pick a tool

A self-hosted scheduler is free to run, but it only posts once you have your own developer app on every platform you want to reach. You create the app, add the products and permissions it needs, and for some platforms wait for a review. The Postiz README says that on the self-hosted version you create your own developer app on each platform and go through its approval, which for Meta, YouTube and TikTok can take weeks.

Three rules decide most short-form video setups:

1. **TikTok posts stay private until TikTok audits your app.** Its Content Posting API documentation says that until your app passes TikTok's audit, every direct post is set to private viewing.
2. **Instagram and Facebook do not post to personal accounts.** Instagram's publishing API works on professional accounts, and Facebook Reels can be published only to Pages.
3. **YouTube no longer forces uploads from unverified projects to private.** Google's [revision history](https://developers.google.com/youtube/v3/revision_history) for 2 November 2026 says videos uploaded through `videos.insert` "from unverified API projects are no longer restricted to private viewing mode". Many guides written before that date still say the opposite.

The numbers and sources are in [What each platform's API allows](#what-each-platforms-api-allows) and in [docs/platform-apis.md](docs/platform-apis.md).

## The list

Stars and last push were read from the GitHub API on **25 December 2026**. "Last push" is the date of the newest push to any branch. A licence marked with * is read from the repository's licence file, because GitHub does not report it as a standard licence.

We did not run these tools for this list. The entries are described from each project's README, setup files and repository data. If a description is wrong, please open an issue.

### Schedulers you host yourself

An app with a calendar: you connect accounts, write a post once, pick the platforms and a time, and it publishes.

| Tool | What it does | Licence | Stars | Last push |
|---|---|---|---|---|
| [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) | Scheduler with a calendar, team members, an API and an MCP server for AI agents; its README shows Instagram, YouTube, TikTok, Facebook, LinkedIn, Pinterest, Threads, X, Reddit, Bluesky, Mastodon, Discord and Slack among its channels. Self-hosted, you register every platform app yourself, and you run Postgres, Redis and storage for it. | AGPL-3.0 | 44.5k | 2026-12-23 |
| [inovector/mixpost](https://github.com/inovector/mixpost) | Mixpost Lite, the open-source edition, schedules and publishes to Facebook, X, Mastodon, Bluesky and Pixelfed from your own server. Instagram, TikTok, YouTube, LinkedIn, Pinterest, Threads and Google Business are only in Mixpost Pro, a separate edition that comes with a one-time licence. | AGPL-3.0 | 4.1k | 2026-12-18 |
| [brightbeanxyz/brightbean-studio](https://github.com/brightbeanxyz/brightbean-studio) | Scheduler with approvals, comment and DM inboxes and insights; its README table lists publishing to Facebook, Instagram, LinkedIn, TikTok, YouTube, Pinterest, Threads, Bluesky, Google Business Profile, Mastodon and DEV.to, with setup steps for each platform app. First published in March 2026 and has no tagged releases yet. | AGPL-3.0 | 2.8k | 2026-12-17 |
| [trypostit/trypost](https://github.com/trypostit/trypost) | Scheduler with a composer, calendar, REST API and MCP server; its README lists Instagram, TikTok, LinkedIn, X, YouTube, Facebook, Threads, Bluesky, Pinterest, Mastodon, Google Business, Telegram and Discord. Its setup file asks for your own TikTok and Meta app keys and notes that some Meta permissions need Meta's approval first. | AGPL-3.0 | 1.7k | 2026-12-23 |
| [getopenpost/openpost](https://github.com/getopenpost/openpost) | Creates, adapts and schedules posts, hosted or self-hosted; its README links setup guides for Instagram, Facebook Pages, LinkedIn, X, TikTok, YouTube, Threads, Pinterest, Bluesky, Mastodon, Pixelfed, PeerTube, Lemmy and more. It also offers a third-party connector that links many networks with one key instead of your own apps, so choose the native setup if you want no one else in the path. | AGPL-3.0 | 1.3k | 2026-12-24 |
| [cogsend/cogsend](https://github.com/cogsend/cogsend) | Scheduler that runs on your own Cloudflare account; its README lists Mastodon, Bluesky, Telegram, LinkedIn, Threads, Instagram, Facebook, YouTube and X. No TikTok, Cloudflare's R2 storage needs a payment method on file even on the free plan, and the project was first published in September 2026. | MIT | 320 | 2026-12-24 |

### Workflow builders

Pick these when posting is one step in a longer job, for example "when a clip is approved in a folder, upload it to YouTube and post it to Facebook".

| Tool | What it does | Licence | Stars | Last push |
|---|---|---|---|---|
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | Self-hostable workflow builder whose built-in nodes include YouTube video upload, the Facebook Graph API, LinkedIn, X, Reddit, Telegram and Discord; other platform APIs can be called with its HTTP Request node. Its Sustainable Use License is not an open-source licence: it lets you use and change n8n only for your own internal business purposes or for non-commercial and personal use. | Sustainable Use* | 215.5k | 2026-12-25 |
| [activepieces/activepieces](https://github.com/activepieces/activepieces) | Self-hostable workflow builder with pieces for Instagram Business publishing, Facebook Pages video posts, LinkedIn, Pinterest, X, Bluesky and Mastodon. Its YouTube piece has no upload action today, and code in its enterprise folders is under a separate commercial licence. | MIT* | 26.3k | 2026-12-24 |

### Scripts and libraries

For a pipeline of your own: a cron job, a CI step or a small service.

| Tool | What it does | Licence | Stars | Last push |
|---|---|---|---|---|
| [porjo/youtubeuploader](https://github.com/porjo/youtubeuploader) | Command-line YouTube uploader written in Go; one command sets the file, title, description, tags, thumbnail and privacy through the YouTube Data API. YouTube only, and you create the Google Cloud OAuth credentials yourself. | Apache-2.0 | 904 | 2026-12-15 |
| [humanwhocodes/crosspost](https://github.com/humanwhocodes/crosspost) | JavaScript library that posts the same message to Bluesky, Mastodon, X, LinkedIn, Discord, Telegram, Slack, dev.to and Nostr, each through that service's API with your own tokens. Text and up to four images per post; its README describes no video support. | Apache-2.0 | 583 | 2026-12-21 |
| [MarshalX/atproto](https://github.com/MarshalX/atproto) | Python SDK for the AT Protocol, the API behind Bluesky; its client has `send_post`, `send_images` and `send_video`. Bluesky only. | MIT | 664 | 2026-12-25 |
| [bluesky-social/atproto](https://github.com/bluesky-social/atproto) | Bluesky's own TypeScript packages for the AT Protocol. Its README points new code to the `@atproto/lex` SDK and says the older `@atproto/api` client still exists. A large monorepo, of which a poster needs only one SDK package. | MIT OR Apache-2.0* | 9.8k | 2026-12-24 |
| [halcy/Mastodon.py](https://github.com/halcy/Mastodon.py) | Python wrapper for the Mastodon API that posts statuses and uploads media to any Mastodon server. Mastodon only. | MIT | 958 | 2026-11-23 |

### Crossposters between open networks

These copy what you post on one network to another. They suit text and image posts more than video campaigns.

| Tool | What it does | Licence | Stars | Last push |
|---|---|---|---|---|
| [snarfed/bridgy](https://github.com/snarfed/bridgy) | Connects your own website to social media: it cross-posts from your site and brings likes, reposts and replies back to it. Built for people who publish on their own site first, not a video scheduler. | CC0-1.0 | 852 | 2026-12-24 |
| [thilobillerbeck/skymoth](https://github.com/thilobillerbeck/skymoth) | Service that reposts your Mastodon posts to Bluesky at a regular interval, with text, threads and images with alt text. One direction only, Mastodon to Bluesky. | AGPL-3.0 | 72 | 2026-06-02 |
| [aitorres/barkr](https://github.com/aitorres/barkr) | Python tool that keeps posts in sync between Mastodon, Bluesky, Telegram, Discord, RSS, webhooks and X, where X is write-only through the X API v2. A small project with one main author. | AGPL-3.0 | 15 | 2026-12-07 |

## What each platform's API allows

Read from each platform's developer documentation on 25 December 2026. Platforms change these, so follow the link before you plan around a number.

| Platform | What you need | Limit stated in the docs | Source |
|---|---|---|---|
| TikTok | An app with the Content Posting API; query creator info and get the user's consent before each post. | Posts are private until your app passes TikTok's audit. 6 Direct Post requests per minute per user access token, and a daily cap on API posts per creator whose number the docs do not give. | [Get started](https://developers.tiktok.com/doc/content-posting-api-get-started), [Direct Post reference](https://developers.tiktok.com/doc/content-posting-api-reference-direct-post) |
| Instagram | A professional account and the content publishing permission. Media must be on a public URL when you publish. | 100 API-published posts in a 24-hour moving period; the carousel section of the same page says 50. | [Content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing) |
| Facebook Reels | A Facebook Page and the Page posting permissions. | 30 API-published Reels in a 24-hour moving period; 3 to 90 seconds; 9:16, 1080 x 1920 recommended. | [Reels publishing](https://developers.facebook.com/docs/video-api/guides/reels-publishing) |
| Threads | A Threads profile and the Threads API. | 250 published posts per profile in a rolling 24 hours; video up to 300 seconds and 1 GB. | [Posts](https://developers.facebook.com/docs/threads/posts) |
| YouTube | A Google Cloud project with the YouTube Data API and OAuth consent. | `videos.insert` uses its own Video Uploads quota: 100 uploads per day and 100 per minute per project by default. Uploads from unverified projects are no longer forced private, since 2 November 2026. | [videos.insert](https://developers.google.com/youtube/v3/docs/videos/insert), [revision history](https://developers.google.com/youtube/v3/revision_history) |

The details and the endpoints that report how much of a limit you have used are in [docs/platform-apis.md](docs/platform-apis.md).

## Check a tool before you trust it

Stars can be bought, and a renamed repository keeps the stars of whatever it used to be. Before you give a tool your platform tokens, read its repository data. This uses GitHub's public API and needs no account:

```bash
curl -s https://api.github.com/repos/gitroomhq/postiz-app \
  | jq '{stars: .stargazers_count, forks: .forks_count, open_issues: .open_issues_count, created: .created_at, pushed: .pushed_at, archived: .archived, licence: .license.spdx_id}'
```

Be careful with a repository that has many stars but few forks and issues, many stars within weeks of being created, or a creation date years older than its oldest commit. Then read where the tool sends your tokens and media. A self-hosted tool should send them only to the platforms and to storage you control.

## Left out

We read these repositories through the GitHub API on 25 December 2026 and did not list them:

- `Katzca/AutoSocial`: uploads to TikTok, Instagram and YouTube through Playwright browser sessions, not the platform APIs. It also has 1.5k stars against 7 commits.
- `SamurAIGPT/postiz-cheap`: the repository was created in May 2023, but all 31 of its commits today are from October 2026 or later, so we cannot tell whether its 1.5k stars were given to the current code.
- `ndesv21/socialclaw`: a client for its maker's hosted service and API keys, not a tool you run on your own.
- `Horhik/Instagram2Fedi`: reads Instagram with your browser's login cookies.
- `Linus2punkt0/bluesky-crossposter`: no licence file, so it grants no right to copy or change the code.
- `tokland/youtube-upload`: no push since April 2024.
- `postmill-ai/postmill-app`, `socialreins/socialreins`, `lumizone/postsider`, `postfalcon/postfalcon` and `postbasehq/postbase`: schedulers from 2026 with under 100 stars, or with thousands of commits but only a handful of issues, which is too little to judge yet. `postory-io/postory` was created on 19 December 2026 and already shows 101 stars. We will read them again.
- Tools that log in with saved browser sessions, private-API libraries, multi-account bulk uploaders and wrappers around paid posting APIs. Those are out of scope for this list.

## Contributing

Additions and corrections are welcome. The rules are in [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md): the tool must be open source, it must post through official APIs, and the description must say what the tool does and where it falls short. That file also has the command that refreshes the stars and dates.

## Licence

The list and the notes are released under [CC0 1.0](LICENSE). Use them however you like.

The quotes from Google's YouTube Data API documentation are used under the [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/) and link to the page they come from; CC0 does not cover them. Project names, platform names and trademarks belong to their owners.
