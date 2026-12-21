# eDrama assets

Images from the eDrama presentation (Figma), ready to link from a presentation or a page.

- `slides/`: every slide of the deck, in order, as PNG (1848 px wide).
- `screens/`: the product screenshots placed on those slides (app, Admin Panel, Creator Portal, website, AI Studio, laptops).
- `main-image/`: the CodeCanyon main product image: 590x300 (JPG to upload, PNG copy) and a 1770x900 PNG.
- `overview/`: the same slides as web-optimised JPG (1848 px wide, 15 MB in all, against 76 MB of PNG), for the product
  overview page on CodeCanyon and the WRTeam marketplace. Slides 68 (feedback, with a 5-star score) and 69 (licence
  comparison) are left out of it: a marketplace page can't show a score the item hasn't earned, and each marketplace
  states its own licence terms. CodeCanyon shows each slide 616 px wide, a third of its size, so the deck's text is
  sized for that: a slide with twelve features in one picture became two (04 and 04b, 63 and 63b), so each card's
  words stay readable. Link them by their raw link, for example
  `https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/overview/01-hero.jpg`. Not through jsDelivr:
  it refuses repositories over 50 MB, and this one is larger, so its links fail with 403.
- `header/`: the top of that overview page, as PNG strips: `links-1` to `links-4` (Get Support, Documentation,
  Pre-Sales Questions, Hire Us) and the demo QR codes, each with its address printed under it: `qr-android`, `qr-ios`,
  `qr-website`, `qr-admin` and `qr-creator`, five in one line. Each row was drawn as one banner the width of a slide and
  cut into equal strips, so set them side by side at `width="25%"` (links) and `width="20%"` (QR codes), one link per
  strip, with nothing between the tags. `demos-1` to `demos-5` are the earlier QR strips, without the address, kept for
  pages that already use them. All of them are rendered by `marketplace-release/src/overview-header.mjs`; a QR code
  changes only through `src/demo-links.json`.

Use an image by its raw link, for example:

```
https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/01-hero.png
```

## Slides

| # | Slide | Link |
|---|---|---|
| 01 | Hero | [01-hero.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/01-hero.png) |
| 02 | By the numbers | [02-by-the-numbers.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/02-by-the-numbers.png) |
| 03 | Product ecosystem | [03-product-ecosystem.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/03-product-ecosystem.png) |
| 04 | Everything in one platform | [04-everything-in-one-platform.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/04-everything-in-one-platform.png) |
| 04b | Built to run your business | [04b-built-to-run-your-business.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/04b-built-to-run-your-business.png) |
| 05 | Why choose | [05-why-choose.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/05-why-choose.png) |
| 06 | Intro website | [06-intro-website.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/06-intro-website.png) |
| 07 | Website | [07-website.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/07-website.png) |
| 08 | Website pages | [08-website-pages.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/08-website-pages.png) |
| 09 | Intro mobile app | [09-intro-mobile-app.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/09-intro-mobile-app.png) |
| 10 | Viewer journey | [10-viewer-journey.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/10-viewer-journey.png) |
| 11 | App home | [11-app-home.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/11-app-home.png) |
| 12 | App series page | [12-app-series-page.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/12-app-series-page.png) |
| 13 | Four ways to unlock | [13-four-ways-to-unlock.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/13-four-ways-to-unlock.png) |
| 14 | App player | [14-app-player.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/14-app-player.png) |
| 15 | App coin packs | [15-app-coin-packs.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/15-app-coin-packs.png) |
| 16 | App vip | [16-app-vip.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/16-app-vip.png) |
| 17 | App rewards | [17-app-rewards.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/17-app-rewards.png) |
| 18 | App search | [18-app-search.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/18-app-search.png) |
| 19 | App browse by mood | [19-app-browse-by-mood.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/19-app-browse-by-mood.png) |
| 20 | App episodes | [20-app-episodes.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/20-app-episodes.png) |
| 21 | App light theme | [21-app-light-theme.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/21-app-light-theme.png) |
| 22 | App languages | [22-app-languages.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/22-app-languages.png) |
| 23 | App sign in | [23-app-sign-in.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/23-app-sign-in.png) |
| 24 | App payments | [24-app-payments.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/24-app-payments.png) |
| 25 | App rewarded ads | [25-app-rewarded-ads.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/25-app-rewarded-ads.png) |
| 26 | Intro admin panel | [26-intro-admin-panel.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/26-intro-admin-panel.png) |
| 27 | Admin panel | [27-admin-panel.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/27-admin-panel.png) |
| 28 | Admin dashboard | [28-admin-dashboard.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/28-admin-dashboard.png) |
| 29 | Admin titles | [29-admin-titles.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/29-admin-titles.png) |
| 30 | Admin home builder | [30-admin-home-builder.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/30-admin-home-builder.png) |
| 31 | Admin upload | [31-admin-upload.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/31-admin-upload.png) |
| 32 | Admin categories | [32-admin-categories.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/32-admin-categories.png) |
| 33 | Admin monetization | [33-admin-monetization.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/33-admin-monetization.png) |
| 34 | Admin review queue | [34-admin-review-queue.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/34-admin-review-queue.png) |
| 35 | Admin transactions | [35-admin-transactions.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/35-admin-transactions.png) |
| 36 | Admin balance adjustments | [36-admin-balance-adjustments.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/36-admin-balance-adjustments.png) |
| 37 | Admin push | [37-admin-push.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/37-admin-push.png) |
| 38 | Admin team | [38-admin-team.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/38-admin-team.png) |
| 39 | Admin website | [39-admin-website.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/39-admin-website.png) |
| 40 | Admin settings | [40-admin-settings.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/40-admin-settings.png) |
| 41 | Admin release schedule | [41-admin-release-schedule.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/41-admin-release-schedule.png) |
| 42 | Admin comments | [42-admin-comments.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/42-admin-comments.png) |
| 43 | Admin support | [43-admin-support.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/43-admin-support.png) |
| 44 | Admin audit log | [44-admin-audit-log.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/44-admin-audit-log.png) |
| 45 | Admin system | [45-admin-system.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/45-admin-system.png) |
| 46 | Intro creator portal | [46-intro-creator-portal.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/46-intro-creator-portal.png) |
| 47 | Creator journey | [47-creator-journey.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/47-creator-journey.png) |
| 48 | Creator sign in | [48-creator-sign-in.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/48-creator-sign-in.png) |
| 49 | Creator home | [49-creator-home.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/49-creator-home.png) |
| 50 | Creator my series | [50-creator-my-series.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/50-creator-my-series.png) |
| 51 | Creator series detail | [51-creator-series-detail.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/51-creator-series-detail.png) |
| 52 | Creator upload | [52-creator-upload.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/52-creator-upload.png) |
| 53 | Creator schedule | [53-creator-schedule.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/53-creator-schedule.png) |
| 54 | Creator comments | [54-creator-comments.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/54-creator-comments.png) |
| 55 | Creator earnings | [55-creator-earnings.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/55-creator-earnings.png) |
| 56 | Creator account | [56-creator-account.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/56-creator-account.png) |
| 57 | Intro ai studio | [57-intro-ai-studio.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/57-intro-ai-studio.png) |
| 58 | Ai characters | [58-ai-characters.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/58-ai-characters.png) |
| 59 | Ai storyboards | [59-ai-storyboards.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/59-ai-storyboards.png) |
| 60 | Ai video takes | [60-ai-video-takes.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/60-ai-video-takes.png) |
| 61 | Ai episode editor | [61-ai-episode-editor.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/61-ai-episode-editor.png) |
| 62 | Ai costs | [62-ai-costs.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/62-ai-costs.png) |
| 63 | Integrations | [63-integrations.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/63-integrations.png) |
| 63b | More integrations | [63b-more-integrations.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/63b-more-integrations.png) |
| 64 | Tech stack | [64-tech-stack.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/64-tech-stack.png) |
| 65 | Light and dark | [65-light-and-dark.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/65-light-and-dark.png) |
| 66 | We provide all this | [66-we-provide-all-this.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/66-we-provide-all-this.png) |
| 67 | Installation help | [67-installation-help.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/67-installation-help.png) |
| 68 | Feedback | [68-feedback.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/68-feedback.png) |
| 69 | License | [69-license.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/69-license.png) |
| 70 | Important requirements | [70-important-requirements.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/70-important-requirements.png) |
| 71 | What you get | [71-what-you-get.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/slides/71-what-you-get.png) |

## Screens: Mobile app

| Image | Link |
|---|---|
| App home ar | [app-home-ar.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-home-ar.jpg) |
| App home light | [app-home-light.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-home-light.jpg) |
| App home rails | [app-home-rails.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-home-rails.jpg) |
| App home | [app-home.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-home.jpg) |
| App player | [app-player.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-player.jpg) |
| App rewards | [app-rewards.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-rewards.jpg) |
| App search | [app-search.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-search.jpg) |
| App series episodes | [app-series-episodes.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-series-episodes.jpg) |
| App series | [app-series.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-series.jpg) |
| App topup | [app-topup.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-topup.jpg) |
| App unlock | [app-unlock.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-unlock.jpg) |
| App vip | [app-vip.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/app/app-vip.jpg) |

## Screens: Admin Panel

| Image | Link |
|---|---|
| Admin dashboard dark | [admin-dashboard-dark.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/admin-dashboard-dark.jpg) |
| Admin dashboard light | [admin-dashboard-light.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/admin-dashboard-light.jpg) |
| Admin fair dark | [admin-fair-dark.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/admin-fair-dark.jpg) |
| Admin home builder dark | [admin-home-builder-dark.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/admin-home-builder-dark.jpg) |
| Admin push dark | [admin-push-dark.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/admin-push-dark.jpg) |
| Admin review queue dark | [admin-review-queue-dark.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/admin-review-queue-dark.jpg) |
| Admin titles dark | [admin-titles-dark.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/admin-titles-dark.jpg) |
| Admin transactions dark | [admin-transactions-dark.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/admin-transactions-dark.jpg) |
| N admin audit log | [n-admin-audit-log.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-audit-log.jpg) |
| N admin balance adjustments | [n-admin-balance-adjustments.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-balance-adjustments.jpg) |
| N admin categories | [n-admin-categories.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-categories.jpg) |
| N admin comments and reviews | [n-admin-comments-and-reviews.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-comments-and-reviews.jpg) |
| N admin schedule | [n-admin-schedule.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-schedule.jpg) |
| N admin settings | [n-admin-settings.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-settings.jpg) |
| N admin support tickets | [n-admin-support-tickets.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-support-tickets.jpg) |
| N admin system | [n-admin-system.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-system.jpg) |
| N admin team | [n-admin-team.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-team.jpg) |
| N admin upload | [n-admin-upload.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-upload.jpg) |
| N admin website | [n-admin-website.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/admin/n-admin-website.jpg) |

## Screens: Creator Portal

| Image | Link |
|---|---|
| Cp login | [cp-login.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/cp-login.jpg) |
| Cp series dark | [cp-series-dark.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/cp-series-dark.jpg) |
| N creator account | [n-creator-account.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/n-creator-account.jpg) |
| N creator comments and reviews | [n-creator-comments-and-reviews.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/n-creator-comments-and-reviews.jpg) |
| N creator earnings | [n-creator-earnings.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/n-creator-earnings.jpg) |
| N creator home | [n-creator-home.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/n-creator-home.jpg) |
| N creator schedule | [n-creator-schedule.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/n-creator-schedule.jpg) |
| N creator titles | [n-creator-titles.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/n-creator-titles.jpg) |
| N creator upload | [n-creator-upload.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/n-creator-upload.jpg) |
| Pop creator upload | [pop-creator-upload.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/creator/pop-creator-upload.jpg) |

## Screens: Website

| Image | Link |
|---|---|
| Web categories | [web-categories.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/website/web-categories.jpg) |
| Web category detail | [web-category-detail.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/website/web-category-detail.jpg) |
| Web creator | [web-creator.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/website/web-creator.jpg) |
| Web hero | [web-hero.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/website/web-hero.jpg) |
| Web series detail | [web-series-detail.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/website/web-series-detail.jpg) |
| Web series | [web-series.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/website/web-series.jpg) |

## Screens: AI Studio

| Image | Link |
|---|---|
| Ai boards | [ai-boards.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/ai-studio/ai-boards.jpg) |
| Ai cast | [ai-cast.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/ai-studio/ai-cast.jpg) |
| Ai editor | [ai-editor.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/ai-studio/ai-editor.jpg) |
| Ai takes | [ai-takes.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/ai-studio/ai-takes.jpg) |
| Ai usage | [ai-usage.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/ai-studio/ai-usage.jpg) |
| Pop ai keys | [pop-ai-keys.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/ai-studio/pop-ai-keys.jpg) |

## Screens: Laptop mockups

| Image | Link |
|---|---|
| Laptop 06 | [laptop-06.jpg](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/laptops/laptop-06.jpg) |
| Laptop 26 | [laptop-26.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/laptops/laptop-26.png) |
| Laptop 46 | [laptop-46.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/laptops/laptop-46.png) |
| Laptop 57 | [laptop-57.png](https://raw.githubusercontent.com/Bhavik-Wrteam-hub/eDrama-assets-/main/screens/laptops/laptop-57.png) |

`screens/slots.json` maps each screen image to the Figma layers it fills.
