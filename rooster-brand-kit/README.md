# Rooster brand kit

The Rooster logo is the **comb**: three rounded lobes of a rooster's comb on a base, white on an ocean-blue tile.

## Colours

| Name | Light | Dark theme | Use |
| --- | --- | --- | --- |
| Primary (tile) | `#0A6A9A` | `#5EBBEB` | the mark's tile, accents |
| On primary (comb) | `#FFFFFF` | `#04202E` | the comb on the tile |
| Text (wordmark) | `#16212A` | `#E5EBEE` | "Rooster" |
| Background | `#F6F8F9` | `#0D1215` | pages, banners |

Fonts: **Inter** (600 for headings and the wordmark) and **JetBrains Mono** for code. Both are free on Google Fonts.

## What's inside

```
logo/
  svg/   rooster-logo*.svg            mark + "Rooster" side by side     (colour, -dark, -black, -white)
         rooster-logo-stacked*.svg    mark above "Rooster"
         rooster-mark*.svg            the mark alone, on its rounded tile
         rooster-wordmark*.svg        "Rooster" alone, no mark
         rooster-glyph-*.svg          the comb alone, no tile          (blue, light-blue, black, white, currentcolor)
  png/   lockup/  stacked/  mark/  glyph/   — PNG versions in several sizes, transparent background
app-icons/
  ios/AppIcon.appiconset/   Xcode-ready: 1024 icon + iOS 18 dark and tinted variants, with Contents.json
  ios/legacy-sizes/         every older iOS size (40–180 px)
  android/adaptive/         adaptive-icon foreground + monochrome (background #0A6A9A)
  android/legacy/           mipmap-mdpi … xxxhdpi ic_launcher.png
  android/play-store-512.png
  macos/                    macOS-style rounded icon, 16–1024 px + SVG
web/
  favicon.svg (follows light/dark), favicon.ico, apple-touch-icon.png, icon-192/512, icon-maskable-512,
  site.webmanifest, og-image-1200x630.png (link preview)
social/
  avatar/                   square profile picture (blue and dark), 256–1024 px + SVG — GitHub, X, LinkedIn, YouTube, Bluesky, Mastodon, Discord, Slack
  github/                   repo social preview 1280×640 (dark, blue, light)
  x-bluesky-mastodon/       header 1500×500 (dark, blue)
  linkedin/                 banner 1584×396 and company-page cover 1128×191
  youtube/                  channel banner 2560×1440, watermark 150×150, thumbnail template 1280×720 (PNG + editable SVG)
```

## Which file where

| Place | File |
| --- | --- |
| GitHub org / user picture | `social/avatar/rooster-avatar-1024.png` (or `-500`) |
| GitHub repo › Settings › Social preview | `social/github/repo-social-preview-1280x640-dark.png` |
| GitHub README header | `logo/svg/rooster-logo.svg`, or `-dark` for dark backgrounds |
| X / Bluesky / Mastodon | avatar `social/avatar/rooster-avatar-400.png`, header `social/x-bluesky-mastodon/header-1500x500-dark.png` |
| LinkedIn page | logo `social/avatar/rooster-avatar-400.png`, cover `social/linkedin/company-cover-1128x191-dark.png` |
| YouTube | picture `rooster-avatar-800.png`, banner `channel-banner-2560x1440-dark.png`, watermark `watermark-150.png` |
| Website `<head>` | everything in `web/` (see below) |
| iOS app | drag `app-icons/ios/AppIcon.appiconset` into the Xcode asset catalog |

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#0A6A9A">
<meta property="og:image" content="https://YOUR-DOMAIN/og-image-1200x630.png">
```

## Rules

- **Square vs rounded.** Rounded-tile marks are for places that show the image as-is (websites, docs, the app). Profile pictures and app icons use the full-bleed square, because the platform crops it to a circle or rounds the corners itself.
- **Clear space:** a quarter of the mark's height on every side.
- **Minimum size:** mark 16 px; lockup 20 px tall. Below 24 px use the mark alone.
- **Colour:** blue tile and white comb. Black or white versions only where colour isn't possible.
- **Don't:** recolour the comb, use red/green/amber, stretch, rotate, outline, add shadows or gradients, or put the logo on busy photos.
- **The wordmark** is "Rooster" in Inter 600 with −1 % tracking. It's converted to outlines in every file, so it needs no font. Don't retype it.
