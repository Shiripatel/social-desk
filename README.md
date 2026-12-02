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

- **Split into tweets.** Each tweet is a card with a live character count. Edit, shorten, or remove any card.
- **Threads.** One long piece becomes a numbered thread (1/N).
- **Write a LinkedIn post.** One longer post from the same notes, with its own rules.
- **Rule sets.** Separate rules for Market news, Tech news, and Personal posts. Add your own sets.
- **Footer line.** Tweets that give price levels get a line such as "Views are personal, not investment advice."
- **Card images.** Make a clean text picture for a tweet in one click.
- **Pacing.** Each waiting tweet shows a suggested time, based on your gap (5 minutes to start) and your daily cap (40 to start).
- **Best hours.** Enter your best posting hours and the desk shows whether now is inside them.
- **Repeat check.** A tweet that is nearly the same as one you already opened, or as another tweet in the list, is flagged.
- **Log.** Every post you open in X or LinkedIn is recorded. Copy the log as CSV.

### How to post

Press **Open in X** or **Open in LinkedIn**. The site opens with the text filled in and you press Post there. The desk never posts for you, which keeps it inside X's automation rules.

### How to run it

The page is built to run as a **Claude artifact**. It uses three things Claude provides to artifact pages:

- `sample` asks Claude to write the posts.
- `db` and `user` save your rules, settings, posts, and log to your Claude account.

If you open `index.html` straight from disk, everything except the writing still works, and your data is kept in the browser. The writing buttons need Claude.

### Known limits

- **You press Post yourself.** One click per post.
- **No pictures through links.** Use **Copy image** and paste the picture into the post box.
- **No live price charts.** Artifact pages cannot fetch data from the internet.
- **No fresh news and no link reading in the page.** Claude inside the page cannot search the web. The skill can.
- **The log records opens, not posts.** It cannot see whether you pressed Post on the other site.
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
