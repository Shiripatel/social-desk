# Roadmap

## Done

- Social Desk page with a page for each platform: X, LinkedIn, Instagram, Threads, Facebook, Bluesky.
- Automatic split on paste: one post when the notes fit, a split when they do not.
- One-click posting through the Typefully connector for X, LinkedIn, Threads, and Bluesky.
- Rule sets for Market news, Tech news, and Personal posts, saved to the Claude account.
- Numbered threads, 1 or 2 hashtags, and a footer line on price-level tweets.
- LinkedIn post from the same notes.
- Card image maker on each tweet card.
- Pacing: gap between tweets, daily cap, best-hours check.
- Repeat check against the log and the current list.
- Posting log with CSV copy.
- `split-and-tweet` skill for use in a Claude chat: handles links, big blocks, and threads, adds sourced context, and queues posts with safe gaps.
- X rules written down in [`x-rules.md`](x-rules.md).

## Next

- **Pictures in one-click posts.** Attach the card image when queuing through the connector.
- **Short reel videos.** Turn a news item into a 15 to 30 second vertical video (text slides, simple motion, captions) for X and Instagram.
- **Instagram.** Post the card image or the reel with a caption. Instagram needs a business or creator account and its own API route.
- **Charts for technical tweets.** Pull price data through a market data connector and draw the chart on the card.
- **Link mode in the page.** Paste a link and get a tweet about it. Needs a way for the page to read web pages.
- **Fresh news in the page.** The skill can already add a sourced line. The page cannot search the web yet.

## Later

- **Scheduled morning run.** Pick up the day's notes from one fixed place and prepare the posts with no manual paste.
- **Best hours from real data.** Read follower activity from analytics instead of typing the hours in.
- **Voice-over for reels.** Add a spoken track to the short videos.
- **More platforms.** Threads, Bluesky, YouTube Shorts.

## Open questions

- Where do the daily notes come from? That decides whether a scheduled run is possible.
- Does the market data connector cover Indian stocks?
- Which tool should render the reels: code-drawn slides, or a video service?
