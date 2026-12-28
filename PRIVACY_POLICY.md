# maimas Privacy Policy

**Effective date:** December 28, 2026
**Application:** maimas ("maimas" — Mobile AI Media & Art Studio), Windows desktop application
**Publisher:** dpow-art

## The short version

maimas is a **local-first** application. It has **no servers of its own, no user accounts, no telemetry, no analytics, and no advertising.** Your media, your library, and everything you create stay on your machine. When maimas talks to the internet, it is because *you* asked it to, and that conversation happens directly between your machine and the provider you chose.

## What Maimas stores, and where

All application data is stored locally on your computer, under your user profile (by default: `%APPDATA%\com.example\studioai\`). This includes:

- your library index (database of imported media references, folders, albums, tags, ratings, trash state)
- Collections, Boards, and their layout/annotation state
- Canvas documents (`.cav` files) and exported images
- provider sync records (metadata about items you browsed or downloaded, cached preview images)
- your Vault (protected media and its state)

Maimas **references your media in place** — importing does not copy or move your files unless you explicitly choose a managed copy or move.

## Credentials and sign-in

- **Pinterest:** when you sign in, Maimas uses Pinterest's official OAuth authorization flow. Your Pinterest password is entered only on Pinterest's own pages, never by Maimas. The resulting access/refresh tokens are stored **locally on your machine** in the app's protected local secret storage.
- **CivitAI and ArtStation:** no account or sign-in is required for browsing. No credentials are collected.

## Network connections (all user-initiated)

maimas makes outbound network requests **only** when you actively use one of these features:

| Feature | What connects | Data sent |
|---|---|---|
| CivitAI browse/sync | Your machine → `civitai.com` public API | Search queries and pagination requests you trigger |
| Pinterest boards | Your machine → `api.pinterest.com` | Your OAuth token (local), board/pin read requests |
| ArtStation browse/search | Your machine → `artstation.com` public data | Search queries you trigger |

maimas sends **no** usage statistics, device identifiers, crash reports, or behavioral data — to us or to anyone else. We operate no backend services.

## What we never do

- We never collect, transmit, or sell your personal data.
- We never see your media, your file names, your library contents, or your Vault.
- We never include analytics, tracking pixels, or third-party trackers in the application.
- We never require an account, email address, or registration.

## Your controls

- You can disconnect or sign out of any provider at any time in **Settings → Media Providers**, which clears the locally stored token.
- You can delete any downloaded media, collection, or Canvas document inside the app.
- Uninstalling Maimas and deleting its local data folder removes all remaining application data from your machine.

## Children's privacy

maimas is a general-purpose creative tool and is not directed at children under 13. It collects no personal data regardless of the user's age.

## Changes to this policy

If this policy changes, the updated version will be included with future releases of the application and posted in this repository, with a revised effective date.

## Contact

Questions or concerns: open an issue at [https://github.com/dpow-art/maimas](https://github.com/dpow-art/maimas).
