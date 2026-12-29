# Cinema & Music Library

A personal site for the films, series and anime I watch and the music I listen to. Friends can leave suggestions too.

**[Open the site](https://minato890.github.io/movie-list/)**

![The Cinema home page, with a marquee title and a ranked list of films](docs/screenshot.jpg)

## What's on it

- **Library:** my top twelve, themed collections, and every title I've logged. Search it, or filter by watch status and type.
- **Suggestions:** friends can recommend a movie, series, anime, book or music.
- **My Anime List:** my MyAnimeList entries, with scores and episode progress.
- **Music:** top artists and tracks from Spotify, plus embedded playlists.

## How it works

The site is static. Scripts save the data as JSON files in `data/`, and the pages are built from those files.

| Part | Source | Updated |
|---|---|---|
| Films and series | A Notion database | Scheduled every 6 hours |
| Anime | MyAnimeList API | Scheduled every 6 hours |
| Posters | TMDB API | Scheduled every 6 hours, for titles without one |
| Top artists and tracks | Spotify API | Scheduled every 6 hours |
| Suggestions | A Notion database, through a Cloudflare Worker | Live |

GitHub Actions runs the scheduled sync, commits any changes, and deploys the site to GitHub Pages.

The Worker keeps the Notion token out of the browser. It also checks and cleans each suggestion, blocks links, and limits how many one visitor can send.

## Built with

React, TypeScript, Vite, Cloudflare Workers and GitHub Actions.

## Run it locally

You need Node.js 22 or later.

```bash
git clone https://github.com/Minato890/movie-list.git
cd movie-list
npm ci
npm run dev
```

The saved data is in the repo, so you don't need any API keys to view the site.

To refresh the data, set the variables for the script you want and run it from the project folder:

| Script | Environment variables |
|---|---|
| `node scripts/sync-notion.mjs` | `NOTION_TOKEN`, and `TMDB_TOKEN` for posters (optional) |
| `node scripts/sync-mal.mjs` | `MAL_CLIENT_ID` |
| `node scripts/sync-spotify.mjs` | `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `SPOTIFY_REFRESH_TOKEN` |

To use your own accounts, also set `NOTION_DATA_SOURCE_ID` and `MAL_USERNAME`. The Notion database needs the same property names that `scripts/sync-notion.mjs` reads.

## Project layout

```text
data/       Saved JSON the site is built from
scripts/    Notion, MyAnimeList and Spotify syncs
src/        React app
worker/     Cloudflare Worker for suggestions
```

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB. Anime data comes from MyAnimeList, and music data from Spotify.
