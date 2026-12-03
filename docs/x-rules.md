# X rules this project follows

Checked on 2 December 2026 against X's own help pages. Rules change, so re-check before relying on them.

## Automation

Source: [X automation rules](https://help.x.com/en/rules-and-policies/x-automation) (updated April 2026)

- Automated posting must go through the X API.
- Automation that does not use the API, such as scripting the X website in a browser, can lead to permanent suspension.
- The account owner is responsible for everything an app does with the account.

What this means here:

- **Tweet Desk** is fine. It only fills in the text. A person presses Post.
- **Auto-posting** must use an API-based tool (for example Typefully or X's own API). It must not click through x.com.

## Post limits

Source: [About X limits](https://help.x.com/en/rules-and-policies/x-limits)

- Unverified accounts: 50 original posts and 200 replies a day.
- The daily limit is split into half-hour windows. X does not publish the size of those windows.
- The same page also mentions 2,400 updates a day without saying which accounts that applies to.
- When a limit is hit, X shows an error and you wait for the window to pass.

X publishes no per-minute number, so this project uses its own safe settings:

| Setting | Value | Why |
| --- | --- | --- |
| Gap between separate posts | 5 minutes or more | Keeps well inside any half-hour window |
| Original posts per day | 40 or fewer | Leaves room under the 50 limit for posts made by hand |
| Thread size | 10 posts or fewer | Threads go out together as one unit |

## Hashtags

X sets no hard limit. Most 2026 guides agree that 1 or 2 relevant hashtags work best and that more than two tends to cut reach. This project uses 1 or 2 per tweet.

For Indian stock market tweets the rule is exactly two, one broad and one specific:

| Tweet is about | Broad tag | Specific tag |
| --- | --- | --- |
| A Nifty 50 company | #Nifty50 | company name |
| A bank or the RBI | #BankNifty | bank name or #RBI |
| An exchange or regulator story | #NSE or #BSE | #SEBI |
| Anything else | #StockMarketIndia | company or topic name |

A fixed block of the same tags on every tweet is avoided on purpose: it pushes each tweet past two hashtags, and repeated identical tags can look like spam.

## Content

- No duplicate or near-duplicate posts.
- No unrelated trending hashtags.
- Added context must be a sourced fact. No made-up numbers.
