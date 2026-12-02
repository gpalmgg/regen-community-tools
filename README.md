# Regen Community Tools

The home page of [regencommunity.tools](https://regencommunity.tools): one page that links the suite of free tools for forming community (Compass, the Living Atlas, Land Selection, Who Holds This?, Community Commons).

It is a static site. No build step, no dependencies.

## Run it

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The home page, with all its CSS inline |
| `ledger/` | The Resourcing Ledger |
| `changes/` | What changed in the data |
| `work/` | Commissioned research and builds |
| `assets/` | Images and self-hosted fonts (Archivo, Archivo Narrow, IBM Plex Mono, Literata) |
| `llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml`, `og.jpg` | Search, crawler and link-preview files |
| `atlas.pdf` | The Living Atlas as a two-page PDF |
| `vercel.json`, `.vercelignore` | Hosting headers and the deploy ignore list |

## Contributing

Open a pull request against `main`. Small, focused PRs are easiest to review. Screenshots of before and after help for anything visual.
