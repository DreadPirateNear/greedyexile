<p align="center">
  <a href="https://greedyexile.com">
    <img src="assets/banner.png" alt="GreedyExile — PoE 2 Stash & Liquid Wealth Tracker" width="840" />
  </a>
</p>

<h1 align="center">GreedyExile</h1>

<p align="center">
  A free, ad-free <strong>Path of Exile 2</strong> stash &amp; liquid wealth ledger — built around <strong>Mirror-adjusted net worth</strong>, live <code>poe.ninja</code> exchange rates, and local-first Trade2 sync.
</p>

<p align="center">
  <a href="https://greedyexile.com"><strong>Live App</strong></a> ·
  <a href="https://greedyexile.com/poe2-inflation">PoE 2 Inflation</a> ·
  <a href="https://greedyexile.com/poe2-trends">Economy Trends</a> ·
  <a href="https://greedyexile.com/poe2-stash-tracker">PoE 2 Stash Tracker</a> ·
  <a href="https://chromewebstore.google.com/detail/greedyexile/khnehpdbddoklcggbpegpknjnplkedhn">Chrome Web Store</a> ·
  <a href="https://x.com/greedyexilecom">X</a> ·
  <a href="https://greedyexile.com/tutorial">Tutorial</a> ·
  <a href="https://greedyexile.com/about">About</a> ·
  <a href="https://greedyexile.com/privacy">Privacy</a> ·
  <a href="https://discord.gg/TAuctpPgjT">Discord</a> ·
  <a href="https://ko-fi.com/dreadpiratenear">Ko-fi</a> ·
  <a href="mailto:contact@greedyexile.com">contact@greedyexile.com</a>
</p>

---

## What is GreedyExile?

**GreedyExile** started as a lightweight side project for tracking Path of Exile 2’s **liquid economy** without crafting suites, rare-gear valuation clutter, ads, or tracking cookies.

Every value, chart, and table focuses on the items you can actually liquidate quickly: Currency, Boss Keys, Fragments, Breachstones, Logbooks, Omens, Runes, Soul Cores, Idols, and Gems.

---

## Key Features

- **Mirror-Adjusted Real Wealth** — Switch your dashboard, charts, and stash tables between `Divine`, `Chaos`, and `Mirror` views, with a live **Mirror Index** progress bar so Divine inflation doesn't distort your real progress.
- **Live `poe.ninja` Exchange Rates** — Pulls 13 Path of Exile 2 exchange feeds every 5 minutes with unit prices and total stack valuations.
- **Same-Day Previous-Season Comparison** — Hover any item's 7-day trend sparkline to compare its current league curve day-by-day against the previous league (+14 day forward preview).
- **Net Worth History & Time Windows** — Slice wealth snapshots by `2h / 6h / 24h / 7d / All` with signed deltas, **Wealth Goal** ETA estimates, and farming sessions *(beta)*.
- **`Ctrl+F` Quick Find** — Jump instantly to pages, stash tabs, grouped items across tabs, or live `poe.ninja` prices.
- **Customizable Glass UI** — Choose between `Liquid`, `Subtle`, and `Solid` dark surfaces matching Path of Exile 2's obsidian & antique sand aesthetic.

---

## Screenshots

| Landing & Sample Portfolio | Feature Overview |
| :---: | :---: |
| ![GreedyExile Hero](assets/01-hero.png) | ![GreedyExile Features](assets/02-features.png) |

| Getting Started Tutorial | About & Privacy |
| :---: | :---: |
| ![GreedyExile Tutorial](assets/03-tutorial.png) | ![GreedyExile About](assets/04-about.png) |

---

## How Sync & Privacy Work

Because Path of Exile 2 does not expose a direct stash API yet, GreedyExile uses a lightweight companion browser extension (**[Chrome Web Store](https://chromewebstore.google.com/detail/greedyexile/khnehpdbddoklcggbpegpknjnplkedhn)** for Chrome/Edge/Brave, and **Mozilla-signed Firefox `.xpi`** with automatic updates):

1. Mark the stash tabs you want to track **Public** in-game.
2. Keep a logged-in `pathofexile.com/trade2` tab open and click **Sync Stash**.
3. The extension reads **only your own public Trade2 listings locally inside your browser tab** and sends the resulting item list to your workspace.

- **Zero `POESESSID` or passwords uploaded** — your Path of Exile session never leaves your browser.
- **Read-only** — no whispering, no trade actions, no automation.
- **Rate-limit friendly** — fetches Currency first and respects Trade2 cooldowns (`429`).
- **No ads & no tracking cookies** — free to use, with optional community tips on [Ko-fi](https://ko-fi.com/dreadpiratenear).

Full 2-minute walkthrough: **[greedyexile.com/tutorial](https://greedyexile.com/tutorial)**

---

## Technical Overview

- **Frontend:** React, TypeScript, Vite, Tailwind CSS with real canonical routes (`/`, `/poe2-inflation`, `/poe2-trends`, `/poe2-stash-tracker`, `/tutorial`, `/about`, `/privacy`), per-route SEO metadata, and `SoftwareApplication` / `FAQPage` structured data.
- **Backend:** Node.js, TypeScript, Express, and embedded SQLite (`node:sqlite`) for fast, isolated multi-user workspaces.
- **Extension:** Manifest V3 WebExtension (`v1.7.6` live on the [Chrome Web Store](https://chromewebstore.google.com/detail/greedyexile/khnehpdbddoklcggbpegpknjnplkedhn); `v1.7.7` listed submission pending review on Mozilla Add-ons), strict origin validation on the message bridge, and zero external trackers.
- **Security & Delivery:** Passwords hashed with `scrypt`, `HttpOnly; SameSite=Strict; Secure` sessions, rate-limiting, containerized runtime behind dedicated TLS termination, Cloudflare `Full (Strict)` + HTTP/3 + HSTS + edge caching, and RFC 6238 TOTP 2FA-protected operator controls.
- **Pricing Data:** Powered by [poe.ninja](https://poe.ninja/poe2/economy) PoE 2 exchange feeds.

---

## Existing Tools & Scope

GreedyExile sits alongside great community projects rather than trying to replace all of them:

- **Wealthy Exile** (PoE 1) — main inspiration for a clean, immediate liquid-economy tracker.
- **PoeStash** — broader PoE 2 suite with crafting tools and wider coverage; GreedyExile intentionally stays strictly focused on liquid economy tracking.
- **Exilence / PoeStack** (PoE 1) — classic session and wealth trackers that shaped this space.
- **poe.ninja** — provides the underlying exchange rates and historical price curves GreedyExile relies on.

---

## Feedback & Bug Reports

Found a bug, missing item category, or rate-limit edge case?

- Open an issue in this repository ([Bug report](.github/ISSUE_TEMPLATE/bug_report.md) · [Feature request](.github/ISSUE_TEMPLATE/feature_request.md))
- Join Discord (`#sync-help`): **[discord.gg/TAuctpPgjT](https://discord.gg/TAuctpPgjT)**
- Follow updates on X: **[@greedyexilecom](https://x.com/greedyexilecom)**
- Email: **[contact@greedyexile.com](mailto:contact@greedyexile.com)**

---

## About This Repository

This repository is the **public showcase, documentation, and issue tracker** for [GreedyExile](https://greedyexile.com). The application source code is kept private for now; the browser extension can be downloaded and inspected directly as a Mozilla-signed Firefox `.xpi` or unpacked Chrome/Edge `.zip` from the web app.

Built by **[DreadPirateNear](https://github.com/DreadPirateNear)** — just a SysAdmin making PoE 2 life a little easier for me and my friends.

*GreedyExile is a community project and is not affiliated with or endorsed by Grinding Gear Games.*
