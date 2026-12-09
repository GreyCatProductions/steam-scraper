# steam-scraper

A distributed scraper that collects data on every app on the Steam store into SQLite:

- **Store pages**: title, descriptions, release dates, developers/publishers, genres, tags, prices and discounts, review summaries, Metacritic score, DLC, system requirements and more.
- **User reviews**: fetched incrementally, so each run only pulls reviews newer than the ones already stored.
- **Historical player counts** from steamcharts.com (a separate, standalone tool).

The store scrape runs as a weekly cycle: the full app list is loaded, clients scrape it, the results are backed up, and the next cycle starts on Monday.

## Components

| Directory | Role | Default port |
|---|---|---|
| `db_server/` | FastAPI server that owns the SQLite database (apps and reviews tables). | 8001 |
| `processing_server/` | Loads the Steam app list into the DB, hands out batches to clients, validates their results and runs the weekly reset/backup cycle. | 8000 |
| `client/` | Worker: claims a batch of apps, scrapes their store pages and reviews, uploads the results. Run as many as you like, on any machine. | none |
| `playercount_fetching/` | Standalone fetcher for historical player counts, with proxy rotation and a small control API for backups. | 8002 |
| `shared/` | Data schemas and helpers shared by all of the above. | none |

```
client(s) ──► processing_server ──► db_server ──► steam.db
```

## Setup

Requires Python 3.10+.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add your Steam Web API key (https://steamcommunity.com/dev/apikey)
```

Run every command from the repository root, since the modules import each other as packages.

## Usage

### 1. Start the DB server

```bash
python -m db_server.src.main --output steam.db --port 8001
```

### 2. Start the processing server

```bash
python -m processing_server.src.main --key YOUR_STEAM_API_KEY --db-server http://localhost:8001
```

Useful options:

- `--app-list apps.json` scrapes only the apps in a JSON file instead of fetching the list from the Steam API (use instead of `--key`).
- `--skip-app-list-fetch` (`-sapf`) skips loading the app list on startup, for example after a restart mid-cycle.
- `--reset` backs up and wipes the apps table before starting.

Check progress with `GET http://localhost:8000/apps/stats`.

### 3. Run one or more clients

```bash
python -m client.src.main --server http://SERVER_IP:8000
```

Options: `--batch N` sets how many apps to claim at a time (default 50), and `--proxy USER:PASSWORD@IP:PORT` routes the traffic through a proxy.

An app that fails 10 times is dropped from the pool for that cycle.

### Player counts (standalone)

```bash
# Read appids from an existing scraper database and write player counts into it
python -m playercount_fetching.src.main steam.db

# Or fetch appids from the Steam API (uses API_KEY from .env) and write to a separate file
python -m playercount_fetching.src.main --output playercounts.sqlite --loop --proxies proxies.txt
```

Progress is saved every `--batch-size` apps (default 100), and rerunning the same command resumes where it stopped. See `proxies.example.txt` for the proxy file format and `--help` for all options.

## Backups

- DB server: `POST /admin/backup` copies the apps table, and `POST /admin/export-reviews` copies the reviews table, each into a new file in `backups/`. The processing server takes a backup automatically when a cycle finishes.
- Player count fetcher: `POST http://localhost:8002/backup` pauses fetching, saves pending results, writes a copy to `backups/` and continues.

All services write rotating logs to `logs/`. Each FastAPI server serves interactive API docs at `/docs`.

## License

MIT, see [LICENSE](LICENSE).
