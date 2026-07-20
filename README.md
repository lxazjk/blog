# blog

Personal blog built with [MkDocs](https://www.mkdocs.org/) + [Material](https://squidfunk.github.io/mkdocs-material/), deployed to GitHub Pages (`blog.lxazjk.me`).

Posts are synced from Feishu by [**feishu-syncer**](https://github.com/lxazjk/feishu-syncer).

## Local preview

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve      # open http://127.0.0.1:8000
```

## Layout

```
docs/
  index.md              # home
  blog/
    index.md            # blog index (post list is auto-generated)
    .authors.yml        # authors
    posts/              # posts (one .md each, with date/categories front matter)
  stylesheets/extra.css # custom styles
mkdocs.yml              # site config
.github/workflows/      # push to main -> build & deploy
```

## Deploy

Push to `main` → GitHub Actions runs `mkdocs build` and publishes to GitHub Pages.
The custom domain `blog.lxazjk.me` is kept by `docs/CNAME` + the repo's Pages setting.
