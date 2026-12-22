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
| Page sections and copy       | `layouts/home.html`                     |
| Photos                       | `assets/images/`                        |
| Tagline, SEO                 | `hugo.toml` → `[params]`                |
| Styles / colors              | `assets/css/main.css` (`:root` tokens)  |
| Logo / favicon               | `static/images/`                        |

Photos are resized and converted to WebP at build time by `layouts/_partials/photo.html`.

### Photo sources

Unless noted below, stock photos are from [Burst](https://www.shopify.com/stock-photos), under the [Burst license](https://www.shopify.com/stock-photos/licenses/shopify-some-rights-reserved) (free commercial use, attribution not required). The people shown are not Agentix staff.

| File                   | Source                                                                     |
| ---------------------- | -------------------------------------------------------------------------- |
| `whiteboard.jpg`       | Supplied by the site owner (500px wide). Not from Burst; record its source and license here. |
| `planning-meeting.jpg` | https://www.shopify.com/stock-photos/photos/women-go-over-reports          |
| `client-meeting.jpg`   | Supplied by the site owner. Not from Burst; record its source and license here. |

## Deployment

Every push to `main` builds and deploys via `.github/workflows/hugo.yml`.
One-time setup: in the GitHub repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.

The site is published at the custom domain in `hugo.toml` (`baseURL`) and `static/CNAME` (`agentixai.dev`).
Configure the same domain under **Settings → Pages** (DNS + HTTPS are already in place).
