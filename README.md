# Bhakti Sagar

A bilingual devotional video browser for exploring stories, folk tales, bhajans, aartis, and mantras by deity. The app embeds YouTube videos and provides category browsing and search; no account is required.

## Architecture

```mermaid
flowchart TD
  Browser[Browser] --> Hono[Hono app on Cloudflare Pages]
  Hono --> UI[Home and deity pages]
  UI --> API[JSON API routes]
  API --> Data[Curated in-app deity and video data]
  UI --> YouTube[YouTube embeds]
```

The Hono application in `src/index.tsx` serves the pages and JSON endpoints. The current content is bundled with the app rather than stored in a database.

## Run locally

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Create and verify a production build with:

```bash
npm run build
npm run preview
```

To deploy to Cloudflare Pages after configuring Wrangler credentials and the Pages project:

```bash
npm run deploy
```

## Browse the app

1. Choose a deity from the home page.
2. Browse the Lok-Katha, Kahaniya, and Bhajans categories.
3. Search for a title or topic, then open a video in the player.

## API

| Route | Method | Purpose |
| --- | --- | --- |
| `/api/gods` | GET | List deity summaries |
| `/api/gods/:id` | GET | Get one deity and its content |
| `/api/gods/:id/:category` | GET | Filter a deity's content by category |
| `/api/search?q=...` | GET | Search the bundled content |

## Limitations

- Video playback and availability depend on YouTube and the referenced videos.
- Content is static in the source; updating it requires a code change and deployment.
- This project does not provide user accounts, content uploads, or a backend database.