# Agentix LLC website

Landing site for Agentix LLC, built with [Hugo](https://gohugo.io) and deployed to GitHub Pages.

**Live site:** https://spuder.github.io/agentix

## Local development

```sh
brew install hugo
hugo server        # http://localhost:1313/agentix/
```

## Editing content

| What                         | Where                                   |
| ---------------------------- | --------------------------------------- |
| Services (cards)             | `data/services.yaml`                    |
| Hero, approach, why, CTA     | `layouts/home.html`                     |
| Tagline, SEO                 | `hugo.toml` → `[params]`                |
| Styles / colors              | `assets/css/main.css` (`:root` tokens)  |
| Logo / favicon               | `static/images/`                        |

Service icons are defined in `layouts/_partials/icon.html`.

## Deployment

Every push to `main` builds and deploys via `.github/workflows/hugo.yml`.
One-time setup: in the GitHub repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.

The base URL is set automatically by the workflow, so a custom domain also works: add it under Settings → Pages
(and optionally a `static/CNAME` file containing the domain).
