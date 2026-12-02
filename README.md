# Social Desk

One place to turn a block of notes into ready-to-post social media posts.

You paste your notes once. Claude writes separate tweets and a LinkedIn post using your own rules. You review each one, post it, and the desk keeps a log.

## What is in this repo

| Folder | What it holds |
| --- | --- |
| `desk/` | Social Desk, a single web page (`index.html`). |
| `skills/split-and-tweet/` | The Claude skill that does the same job in a chat and queues the posts. |
| `docs/` | The X rules this project follows, and the roadmap. |

## Social Desk (`desk/index.html`)

### What it does

- **A page for each platform.** Pick X, Instagram, or LinkedIn from the side rail.
- **Paste and it is done.** Notes that fit the platform's limit become one post. Longer notes are split for you, with no button to press.
- **Split by topic or rewrite.** Two optional buttons ask Claude to split short notes by topic, or to rewrite the notes as one post in that platform's style.
- **Post all with one click.** Queues every waiting post through the Typefully connector, spaced by your gap. Works for X and LinkedIn. The button is always shown and tells you what is missing if it cannot post.
- **Threads.** One long piece becomes a numbered series (1/N), queued together.
- **Rule sets.** Separate rules for Market news, Tech news, and Personal posts, plus one style line per platform.
- **Footer line.** Posts that give price levels get a line such as "Views are personal, not investment advice."
- **Card images.** Make a clean text picture for a post in one click (square for Instagram).
- **Pacing for X.** Each waiting post shows a suggested time, based on your gap (5 minutes to start) and your daily cap (40 to start).
- **Repeat check.** A post that is nearly the same as one you already sent is flagged.
- **Log.** Every post you open or queue is recorded. Copy the log as CSV.

### How to post

- **One click:** press **Post all with one click**. The desk schedules the posts in Typefully, which posts them through each platform's official API. Your account for that platform must be connected in Typefully.
- **By hand:** press a post's **Open** button. The site opens with the text filled in and you press Post there.

The desk never clicks through a social site for you, which keeps it inside X's automation rules.

### How to run it

The page is built to run as a **Claude artifact**. It uses three things Claude provides to artifact pages:

- `sample` asks Claude to split and rewrite the notes.
- `db` and `user` save your rules, settings, posts, and log to your Claude account.
- `mcp` calls the Typefully connector for one-click posting.

Outside Claude (for example on GitHub Pages) the page still works: long notes are split by paragraph instead of by topic, your data is kept in the browser, and you post by hand.

### Known limits

- **One-click posting sends text only.** Pictures cannot be attached from the page yet.
- **Instagram is by hand.** It has no link that fills in a post, and Typefully does not post to it.
- **No pictures through links.** Use **Copy image** and paste the picture into the post box.
- **No live price charts.** Artifact pages cannot fetch data from the internet.
- **No fresh news and no link reading in the page.** Claude inside the page cannot search the web. The skill can.
- **The log records opens and queued posts.** It cannot see whether you pressed Post on the other site.
- **Best hours are yours to enter.** The page has no access to your follower data.

## The skill (`skills/split-and-tweet/SKILL.md`)

This is the hands-off route. In a Claude chat with a posting connector such as Typefully connected to your X account, paste your content or a link and say "tweet this". Claude:

- reads a link and writes a tweet about it,
- splits a mixed block into separate tweets, or turns one long piece into a numbered thread (1/N),
- adds one line of sourced, recent context where a tweet is thin,
- uses 1 or 2 relevant hashtags,
- adds the footer line to tweets with price levels,
- skips tweets that repeat something already posted,
- makes a simple card image for very short tweets, and posts without one if that fails,
- queues the posts at least 5 minutes apart and stays under 40 a day,
- writes a LinkedIn version when asked.

It posts through X's API route only. See [`docs/x-rules.md`](docs/x-rules.md) for the X rules behind these choices.

## Roadmap

See [`docs/roadmap.md`](docs/roadmap.md).

## Contributing

Ideas, bug reports, and pull requests are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[MIT](LICENSE)
