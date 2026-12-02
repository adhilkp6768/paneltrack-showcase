# PanelTrack

**One shelf for every manga, manhwa and manhua you read, whichever site you read it on.**

PanelTrack remembers the exact chapter you stopped at, merges the same comic across different reading sites, and tells you when new chapters are out. It runs on Android phones and tablets, in the browser on a Mac, and as a Chrome/Brave extension, all kept in sync.

> The source code is private. This page describes the project and what I built.

## Features

- **Built-in reader with automatic tracking.** Read supported sites inside the app. Stay on a chapter for four seconds and it's saved, with no typing. Ad pop-ups and redirects are blocked.
- **One progress per comic, across sites.** Read chapter 100 on one site and 101 on another, and it's one comic at chapter 101. Opening an older chapter never moves progress backwards.
- **New chapter alerts.** Checks the series pages of comics you're reading (gently, at most every 3 hours) and shows a **+3** badge and a *New chapters* row.
- **Forgotten shelf.** Comics you haven't opened in 30, 60 or 90 days, with "Stopped at chapter 87 · 4 months ago" and a Resume button.
- **Automatic genres and covers.** New comics are looked up on AniList for genres (Murim, Regression, Romcom…), cover art, description and alternative titles.
- **Import a list.** Paste lines like `Solo Leveling - 179` or chapter links, preview them, and add everything at once.
- **Reading stats.** Chapters this week, day streak, a 12-week chart, top genres and sites.
- **Offline first.** Everything works without a connection and syncs when one is available. Backup and restore to a file.
- **Social.** Add friends and see what they're reading.

## How it's built

| Part | Technology |
| --- | --- |
| Android app | React Native, Expo, TypeScript, in-app WebView reader with injected page scripts |
| Mac library | Web build of the same app |
| Browser extension | TypeScript Chrome/Brave extension (Manifest V3) |
| Shared logic | TypeScript packages for chapter-URL parsing, title matching and sync, shared by app and extension |
| Backend | Supabase (PostgreSQL, Auth, row-level security) |
| Metadata | AniList GraphQL API |

Interesting problems I solved:

- **Same comic, different sites.** Each site uses its own titles and URL formats. PanelTrack normalises titles, uses AniList alternative names, and asks the user once when it can't be sure two entries are the same series.
- **Offline-first sync.** Every device keeps a local copy and merges changes with the cloud so progress only ever moves forward, even when devices were offline at the same time.
- **Polite background checks.** New-chapter checks are rate-limited and run one request at a time so the reading sites aren't overloaded.

## Author

**Adhil KP** · [GitHub](https://github.com/adhilkp6768) · [LinkedIn](https://www.linkedin.com/in/adhil-kp)

Interested in the code? Message me and I'm happy to walk through it.
