# Contributing

Thank you for helping. Open a pull request or an issue.

## What gets added

1. **Open source.** Link the repository. It needs a licence file. If part of the tool is closed or needs a paid service, say so in the description.
2. **Official APIs.** It posts through each platform's official API with a developer app or access token the user controls.
3. **In scope.** It schedules or publishes the same post to more than one platform, is a workflow builder or library used for that, or copies posts between open networks.
4. **Alive.** Not archived, and pushed to in the last year.
5. **Described plainly.** Say in the pull request whether you have run the tool and on which platforms. An entry from someone who has run it is worth more than one copied from a README.

## What does not get added

- Tools that drive a browser with a saved login, read browser cookies or use unofficial private APIs.
- Tools for posting unattended to many accounts, for creating accounts, or for faking views, followers or engagement.
- Wrappers around a paid posting API or a hosted service.
- Paid products with no open-source part.

## How to write an entry

One table row:

```text
| [owner/name](https://github.com/owner/name) | What it does, in one or two plain sentences. Where it falls short. | Licence | Stars | Last push |
```

- Say what the tool does and which platforms its README lists, then what it does not do well. "No TikTok" or "Needs a payment method on file" helps a reader more than praise.
- Name the paid services or keys the tool needs, and what it sends to them.
- No adjectives such as "powerful" or "best".
- No pipe character inside a cell.

## Getting the numbers

Read them from the GitHub API on the day you open the pull request. Do not type them from memory.

```bash
gh api repos/OWNER/NAME --jq '[.full_name, .stargazers_count, .forks_count, (.license.spdx_id // "none"), .created_at[:10], .pushed_at[:10], .archived] | @tsv'
```

Round stars above 1,000 to one decimal (8,499 becomes 8.5k). If the API reports the licence as `NOASSERTION`, open the licence file, write what it says and mark it with `*`.

## Platform rules

If a platform changes a limit in [platform-apis.md](platform-apis.md), describe the new rule in your own words, link the page and give the date you read it.

## Refreshing the list

Stars and dates go stale. Anyone may open a pull request that refreshes every row with the command above and changes the date above the list. A tool that is archived or has had no push for a year moves to the "Left out" section with the reason.
