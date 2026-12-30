---
title: "Shelf"
summary: "A self-hosted tracker for books, shows, manga and more, with a browser extension."
weight: 3
---

**October 2026** · Python, FastAPI, SQLite, JavaScript, Docker

What I read and watch was spread across Goodreads, Letterboxd and MyAnimeList. Shelf keeps it in one place that I run myself.

![Shelf's main page, listing books, shows, movies and manga with their status, progress and rating](shelf.png)

## What I built

- **A small web app** using FastAPI and a single SQLite file. It installs on a phone like a native app.
- **Importers** for Goodreads, Letterboxd and MyAnimeList, so I didn't start from an empty list.
- **A browser extension** for Chrome and Firefox, from one codebase, that saves the page I'm on.
- **Packaging** with Docker and as a NixOS module, which is how it runs in my [homelab](/projects/homelab/). It has 23 automated tests.
