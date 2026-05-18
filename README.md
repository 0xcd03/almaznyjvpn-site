# almaznyjvpn-site

Static site for [almaznyjvpn.click](https://almaznyjvpn.click).
Hosted on GitHub Pages, theme: `jekyll-theme-minimal`.

## Pages

- `/` — landing
- `/privacy` — Privacy Policy

## Local preview

```bash
bundle init
bundle add jekyll
bundle exec jekyll serve --livereload
```

## Deploy

Auto-deploys from `main` via GitHub Pages. Custom domain via `CNAME`
file at repo root (`almaznyjvpn.click`).
