# What each platform's API allows

Every self-hosted scheduler and script in this list is bound by the same platform rules, because they all post through the official APIs. This page collects those rules for short-form video, taken from each platform's developer documentation as read on **25 December 2026**. The TikTok and Meta rules are given in our own words; the YouTube rules are quoted from Google's documentation, which Google publishes under the [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/). Platforms change them without notice, so follow the link before you plan around a number. Where a page does not state a number, this page says so instead of guessing.

## TikTok: Content Posting API

Source: [Get started](https://developers.tiktok.com/doc/content-posting-api-get-started), [Direct Post reference](https://developers.tiktok.com/doc/content-posting-api-reference-direct-post) and [Upload reference](https://developers.tiktok.com/doc/content-posting-api-reference-upload-video).

- **Private until audited.** Until your app passes TikTok's Content Posting API audit, every direct post can be viewed only privately. After the audit, each post uses the privacy level the user picked.
- **Two ways to post.** Direct Post publishes to the profile. With an upload, TikTok sends the user an inbox notification and the user finishes and posts the video in TikTok's own editor. A user can have at most 5 such uploads waiting to be posted in any 24 hours.
- **Consent first.** Before each Direct Post call, query the creator info endpoint and get the user's explicit consent to post.
- **Rate limit.** Each user access token can make 6 Direct Post requests per minute. A request over the limit returns HTTP 429.
- **Daily cap.** The reference lists the error `spam_risk_too_many_posts`, returned when the user has reached the daily cap on posts made through the API. It does not give the number.

What this means for a self-hosted tool: test with your own account, expect every post to be private, and request the audit before you rely on TikTok posting.

## Instagram: content publishing

Source: [Content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing).

- **Account type.** The API publishes to Instagram professional accounts. An account connected to a Page that requires Page Publishing Authorization cannot be published to until that is completed.
- **Media.** Single images, videos, Reels, Stories and carousels. Instagram fetches the media from a public server when you publish, so a tool needs public storage for your files.
- **Limit.** The Rate Limit section gives 100 API-published posts per account in a 24-hour moving period. The carousel section of the same page gives 50 published posts in a 24-hour period. The page does not reconcile the two, so plan for the lower one.
- **Check your usage.** `GET /<IG_ID>/content_publishing_limit` returns how much of the limit the account has used.
- **Permissions.** With Instagram Login, `instagram_business_basic` and `instagram_business_content_publish`.

## Facebook: Reels on Pages

Source: [Reels publishing](https://developers.facebook.com/docs/video-api/guides/reels-publishing).

- **Pages only.** Reels can be published only to Facebook Pages, not to personal profiles.
- **Limit.** 30 Reels published through the API in a 24-hour moving period.
- **Video.** MP4 recommended, 9:16, 1080 x 1920 recommended with 540 x 960 as the minimum, 24 to 60 frames per second, 3 to 90 seconds.
- **Permissions.** `pages_show_list`, `pages_read_engagement` and `pages_manage_posts`, with a Page access token from someone who can create content on the Page.

## Threads

Source: [Posts](https://developers.facebook.com/docs/threads/posts).

- **Limit.** 250 published posts per profile in a rolling 24 hours. A carousel counts as one post.
- **Video.** Up to 300 seconds and 1 GB.

## YouTube: Data API `videos.insert`

Source: [videos.insert](https://developers.google.com/youtube/v3/docs/videos/insert) and the [revision history](https://developers.google.com/youtube/v3/revision_history).

- **Quota.** "A call to this method uses the dedicated Video Uploads quota bucket (1 unit per call, with default limits of 100 uploads per day and 100 per minute per project)." The revision history entry for 1 June 2026 explains that `videos.insert` and `search.list` moved to their own quota buckets.
- **Unverified projects.** The entry for 2 November 2026 says: "Videos uploaded through the videos.insert method from unverified API projects are no longer restricted to private viewing mode." It reverses the rule announced on 28 July 2020. Guides written before November 2026 still describe the old rule.
- **Default privacy.** If a request sets no `status.privacyStatus`, the video is public, though some uploads may default to private because of the creator's account settings.
- **File.** Up to 256 GiB, types `video/*` and `application/octet-stream`.

## Mastodon and Bluesky

Both are open networks. You post with an access token for your own account, and no platform review stands between you and a public post. Limits on media size and posting rate are set by each Mastodon server and by the Bluesky service, so read them from the server you post to. The libraries in the list ([Mastodon.py](https://github.com/halcy/Mastodon.py), [MarshalX/atproto](https://github.com/MarshalX/atproto) and [bluesky-social/atproto](https://github.com/bluesky-social/atproto)) wrap those APIs.

## One video, several platforms: a checklist

1. Export one vertical master file at 1080 x 1920 (9:16), the size the Facebook Reels page recommends, and check each other platform's media requirements page before you post.
2. Keep it between 3 and 90 seconds if it must also go to Facebook Reels.
3. Put the file on storage with a public HTTPS URL for the length of the publish, because Instagram fetches media from a URL.
4. Write a caption per platform. Hashtags, mentions and link handling differ, and a scheduler that sends one caption everywhere sends the same mistakes everywhere.
5. Count your limits per day: TikTok's unstated daily cap, Instagram's 50 or 100, Facebook's 30, Threads' 250 and YouTube's 100 uploads per project.
6. After publishing, open each post on the platform and check it is public. On TikTok it will not be until your app is audited.
