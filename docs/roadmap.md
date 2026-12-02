# Roadmap

## Done

- Tweet Desk page: paste notes, split by rules, edit cards, open each tweet in X.
- Editable rules saved to the Claude account.
- `split-and-tweet` skill for use in a Claude chat: handles links, big blocks, and threads, adds sourced context, and queues posts with safe gaps.
- Card image maker on each tweet card.
- Starter rules for hashtags (1 or 2) and numbered threads.
- X rules written down in [`x-rules.md`](x-rules.md).

## Next

- **Auto-posting from the page.** Queue tweets through an API-based posting connector (for example Typefully), with a 5 minute gap and a 40 a day cap.
- **Link mode in the page.** Paste a link and get a tweet about it. Needs a way for the page to read web pages.
- **LinkedIn.** A second output per split: one longer post made from the same notes.
- **Charts for technical tweets.** Pull price data through a market data connector and draw the chart on the card.
- **Fresh news in the page.** The skill can already add a sourced line. The page cannot search the web yet.
- **Best time to post.** Queue posts for the hours when followers are most active.
- **Duplicate check.** Warn when a tweet is nearly the same as one already posted.

## Later

- **Instagram.** Turn a tweet into an image card with a caption.
- **Scheduled morning run.** Pick up the day's notes from one fixed place and prepare the posts with no manual paste.
- **History.** Keep a log of what was posted and when.
- **Rule sets.** Save different sets of rules for different kinds of content (market news, tech news, personal posts).

## Open questions

- Where do the daily notes come from? That decides whether a scheduled run is possible.
- Does the market data connector cover Indian stocks?
