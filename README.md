# Instagram Comments Scraper - All Comments of Reels & Posts

Get the comments of public Instagram Reels and posts: text, author, verified badge, likes, reply count and date, one row per comment. Up to 1,000 comments per post. Paste the post or Reel URL. $0.001 per comment.

**[Run it on Apify](https://apify.com/pomlabs/instagram-comments-scraper?utm_source=github&utm_medium=readme&utm_campaign=instagram-comments-scraper)**: no install, free credit on a new Apify account.

Export the **comments of public Instagram Reels and posts**, one row per comment: text, author (username, full name, picture, verified, private), likes, **the replies themselves**, date and a direct link to each comment. Up to **1,000 comments per post**, sorted **most liked** or **newest first** if you want, from post links, post ids or **a profile's latest posts**.

Paste the post or Reel links, or a profile. No login on your side, no cookies, no Instagram account needed.

You pay only for comments delivered. Private, deleted or comment-less posts are listed with the reason and never charged.

## What you get

For each comment:
- Comment ID, full text (with emojis) and a direct link to the comment (`commentUrl`)
- Author: username, full name, user id, profile picture, verified badge, private account
- Like count, reply count, and the **replies** (with `includeReplies`), each with its own link and the parent comment's
- Date (UTC), pinned and Instagram's "ranked" flag
- The post URL and shortcode it belongs to
- Optional: the raw comment as Instagram sends it (`rawData`)
- Optional: send the results to Notion, Todoist, Slack and other apps through an MCP connector

## Use cases

- **Giveaways:** collect every comment of a contest post to pick winners.
- **Audience research:** read what people say under your Reels or a competitor's, and find the most liked comments.
- **Influencer vetting:** check if the comments on a creator's posts come from real people.
- **Sentiment analysis:** export comment text for AI models and dashboards.

## Input

| Field | Type | Description |
|---|---|---|
| `urls` | array of strings | Public post or Reel links (`https://www.instagram.com/reel/...` or `/p/...`), post ids, or profile links / @usernames |
| `maxComments` | integer | Comments per post, 1 to 1,000. Default `100` |
| `includeReplies` | boolean | Also list the replies inside each comment |
| `maxRepliesPerComment` | integer | Replies per comment, 1 to 200. Default `20` |
| `sortOrder` | string | `popular` (most liked first) or `recent` (newest first); empty keeps Instagram's order |
| `maxPostsPerProfile` | integer | For profile links: latest posts to read, 1 to 12. Default `3` |
| `rawData` | boolean | Add the raw comment from Instagram's API |
| `continueOnDuplicates` | boolean | Read a post again if it appears twice (by default it is read once) |
| `outputConnector`, `deliverTarget`, `deliverMode`, `deliverMaxItems` | | Optional delivery to another app (MCP connector) |

The input names of other Instagram comment actors work too: `directUrls`, `postUrls`, `postIds`, `resultsLimit`, `limitPerSource`, `includeNestedComments`, `fetchReplies`, `scrapeReplies`.

```json
{ "urls": ["https://www.instagram.com/reel/DFFyRp-pINJ/"], "maxComments": 500 }
```

## Output

```json
{
  "url": "https://www.instagram.com/reel/DFFyRp-pINJ/",
  "shortcode": "DFFyRp-pINJ",
  "id": "18059564159669948",
  "text": "❤️",
  "author": "aarti_tya_gi",
  "authorVerified": true,
  "likeCount": 0,
  "replyCount": 0,
  "createdAt": "2026-09-10T15:56:05Z",
  "type": "comment",
  "postUrl": "https://www.instagram.com/p/DFFyRp-pINJ/",
  "commentUrl": "https://www.instagram.com/p/DFFyRp-pINJ/c/18059564159669948/",
  "authorFullName": "Aarti Tyagi",
  "isRanked": false
}
```

With `includeReplies`, each comment with replies carries `replies`: a list of rows with the same fields, `type: "reply"` and `parentCommentUrl`. Replies are included at no extra charge.

## Pricing

**$0.001 per comment** on the free plan ($1 per 1,000), less on paid Apify plans (Bronze $0.0009, Silver $0.0008, Gold and up $0.0007). Errors and posts without comments are free. No start fee. Set a maximum cost per run in the Apify console and the Actor stops cleanly at it.

## FAQ

**Do I need to log in?** No. You only paste public links.

**Can I get comments of a private account?** No, only public posts and Reels.

**Why fewer comments than the counter shows?** The counter includes replies and comments Instagram hides (spam filter, restricted accounts). This Actor lists the top-level comments Instagram shows to viewers.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~instagram-comments-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://www.instagram.com/reel/DFFyRp-pINJ/"], "maxComments": 100}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/instagram-comments-scraper").call(run_input={"urls": ["https://www.instagram.com/reel/DFFyRp-pINJ/"], "maxComments": 100})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add instagram-comments-scraper "https://mcp.apify.com?tools=pomlabs/instagram-comments-scraper" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=instagram-comments-scraper)
