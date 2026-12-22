# Agentix LLC website

Landing site for Agentix LLC, built with [Hugo](https://gohugo.io) and deployed to GitHub Pages.

**Live site:** https://agentixai.dev/

## Local development

```sh
brew install hugo
hugo server        # http://localhost:1313/
```

## Editing content

| What                         | Where                                   |
| ---------------------------- | --------------------------------------- |
| Services by practice area    | `data/services.yaml`                    |
| Hero, stack diagram, approach, why, contact | `layouts/home.html`                     |
| Tagline, SEO                 | `hugo.toml` → `[params]`                |
| Styles / colors              | `assets/css/main.css` (`:root` tokens)  |
| Logo / favicon               | `static/images/`                        |

Each practice area in `data/services.yaml` has an `id` that the stack diagram in `layouts/home.html` links to.

## Deployment

Every push to `main` builds and deploys via `.github/workflows/hugo.yml`.
One-time setup: in the GitHub repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.

The site is published at the custom domain in `hugo.toml` (`baseURL`) and `static/CNAME` (`agentixai.dev`).
Configure the same domain under **Settings → Pages** (DNS + HTTPS are already in place).
