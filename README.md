# Social Desk

A small system for turning one block of notes into ready-to-post social media posts.

You paste your notes. Claude splits them into separate posts using your own rules. You review each post and send it out.

The first part, **Tweet Desk**, handles X (Twitter). LinkedIn, Instagram, and other platforms are planned.

## What is in this repo

| Folder | What it holds |
| --- | --- |
| `desk/` | Tweet Desk, a single web page (`index.html`). Paste notes, split into tweets, open each one in X. |
| `skills/split-and-tweet/` | The Claude skill that splits pasted content and posts each tweet through Chrome. |
| `docs/` | The roadmap and notes on how the system works. |

## Tweet Desk (`desk/index.html`)

1. Paste your notes in the left box and press **Split into tweets**.
2. Each tweet shows as a card with a live character count. Edit, remove, or shorten any card.
3. Press **Open in X**. X opens with the text filled in and you press Post.

Your rules sit in the second panel. Tick, untick, edit, or add your own. They are sent to Claude with every split.

### How to run it

The page is built to run as a **Claude artifact**. It uses three things Claude provides to artifact pages:

- `sample` asks Claude to split the notes.
- `db` and `user` save your rules and your last set of tweets to your Claude account.

If you open `index.html` straight from disk, the layout and the editing still work, and rules are kept in the browser. Splitting needs Claude, so that button will tell you to open the page inside Claude.

### Known limits

- **Posting is one click per tweet.** The page fills in the text on x.com. It cannot press Post for you.
- **No pictures through X links.** Press **Make card image** or add your own image, press **Copy image**, and paste it into the X box.
- **No live price charts.** Artifact pages cannot fetch data from the internet. A market data connector is the likely fix.
- **No fresh news.** Claude inside the page cannot search the web. It only uses what you paste.

## The skill (`skills/split-and-tweet/SKILL.md`)

This is the hands-off route. In a Claude chat with a posting connector such as Typefully connected to your X account, paste your content or a link and say "tweet this". Claude:

- reads a link and writes a tweet about it,
- splits a mixed block into separate tweets, or turns one long piece into a numbered thread (1/N),
- adds one line of sourced, recent context where a tweet is thin,
- uses 1 or 2 relevant hashtags,
- makes a simple card image for very short tweets, and posts without one if that fails,
- queues the posts at least 5 minutes apart and stays under 40 a day.

It posts through X's API route only. See [`docs/x-rules.md`](docs/x-rules.md) for the X rules behind these choices.

## Roadmap

See [`docs/roadmap.md`](docs/roadmap.md).

## Contributing

Ideas, bug reports, and pull requests are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[MIT](LICENSE)
