# Pubs

**An open directory of active Medium publications.**
Find publications to read or write for. Search by name, filter by topic.

🔗 **[pubs.directory](https://pubs.directory)**

![Pubs — Directory of Medium Publications](og.png)

> Unofficial community project. Not affiliated with or endorsed by Medium.

## Why

Medium has thousands of publications, but no good way to browse them. Pubs lists 4,000+ publications that were active in the last month, with topic tags, so you can:

- **Readers:** discover publications on topics you care about.
- **Writers:** find publications that fit your story before you submit.

## Features

- Search by name with instant results
- Filter by one or more topics (match all / match any)
- Sort by relevance, name or last update
- Shareable URLs: `?q=data&tags=ai,opensource`
- No framework, no build step: one HTML file and one JSON file

## How the data is collected

1. Publication URLs are taken from Medium's public sitemap.
2. Only publications updated in the last 30 days are kept.
3. Names are derived from the URL slug.
4. Topic tags are suggested by an LLM based on the name only, so **some tags are wrong**. Fixes are very welcome.

## Data format

All data lives in [`publications-tagged.json`](publications-tagged.json), an array of objects sorted by `url`:

```json
{
  "url": "https://medium.com/towards-artificial-intelligence",
  "slug": "towards-artificial-intelligence",
  "name": "Towards Artificial Intelligence",
  "lastmod": "2026-12-10",
  "priority": 1,
  "tags": ["ai", "machine-learning", "technology"]
}
```

| Field | Description |
|---|---|
| `url` | Publication URL on Medium (or its custom domain) |
| `slug` | Last part of the URL |
| `name` | Display name |
| `lastmod` | Last update date from Medium's sitemap (`YYYY-MM-DD`) |
| `priority` | Priority from Medium's sitemap, `0`–`1` |
| `tags` | 1–5 topic tags, from specific to broad |

## Adding a publication

Pull requests are welcome, both for new publications and for fixing names or tags.

1. Fork the repo and edit `publications-tagged.json`.
2. Add or edit an entry. Keep the file **sorted by `url`** and keep the 2-space indentation, so the diff stays small.
3. Use **existing tags** whenever possible. You can see all of them in the topic dropdown on the site. Tags are lowercase and kebab-case (`email-marketing`, not `Email Marketing`).
4. Fix the `name` if the auto-generated one is off (e.g. `Datadriveninvestor` → `DataDrivenInvestor`).
5. Open a pull request with a short description.

Don't have time for a PR? [Open an issue](../../issues/new) with the publication URL.

## Running locally

The page loads the JSON with `fetch`, so it needs a local server (opening the file directly won't work):

```bash
npx serve
# or
python3 -m http.server
```

Then open http://localhost:3000 (or :8000 for Python).

## Project structure

```
index.html                 # the whole site: markup, styles, script
publications-tagged.json   # the data
og.png                     # social preview image
robots.txt, sitemap.xml    # SEO
```

## Support

If Pubs helped you find a publication, ⭐ **star the repo**. It helps other people find it too.

## License

[MIT](LICENSE). Medium is a trademark of A Medium Corporation. Publication names and URLs belong to their owners.
