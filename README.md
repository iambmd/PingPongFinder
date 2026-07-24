# PingSense

Website to search for equipment and tutorials, from beginner to professional table tennis.

PingSense is a data-driven hub for table tennis players: a Flask-powered site with user accounts, a rubber equipment database, and curated YouTube learning resources.

## Contents

- [`app.py`](app.py) - the Flask application: routes for the landing page, the Learn page, the Rubbers database page, the `/learn/recommendation` and `/rubbers/data` APIs, and user registration/login/logout.
- [`templates/`](templates/) - Jinja templates for each page:
  - `index.html` - the landing page, with a hero section and equipment/database highlights.
  - `learn.html` - "Learn From the Best", fetches its channel cards client-side from `/learn/recommendation`.
  - `rubbers.html` - "Find Your Rubber", a searchable, paginated card grid of the rubber database. Each page of results and each search query is its own request to `/rubbers/data?page=N&q=term` — the server does the filtering and slicing, the page just renders whatever it gets back. Each card shows Price, Overall score, and every rated attribute (Speed, Spin, Control, Tackiness, Weight, Sponge Hardness, Gears, Throw Angle, Consistency, Durability); the search box is debounced (250ms) so it doesn't fire a request per keystroke. Attributes not published for a given rubber show as `TBD`.
  - `login.html` / `register.html` - the auth forms.
- [`data/table_tennis_rubbers.csv`](data/table_tennis_rubbers.csv) - dataset of 984 table tennis rubbers across 52 brands, sourced from real user reviews on [revspin.net](https://revspin.net/rubber/). Each rubber lists Price and 0-10 scale ratings for Speed, Spin, Control, Tackiness, Weight, Sponge Hardness, Gears, Throw Angle, Consistency, Durability, and Overall. Rubbers with 3 or fewer user ratings were excluded to keep the data statistically meaningful; the attribute breakdown beyond Speed/Spin/Tackiness/Overall is only published by revspin.net for rubbers with 10+ ratings, so some cells are `TBD`.

## Running the site

Requires Python 3.9+.

```bash
python -m venv .venv
.venv/Scripts/activate      # Windows (PowerShell: .venv\Scripts\Activate.ps1)
# source .venv/bin/activate  # macOS/Linux

pip install -r requirements.txt
python app.py
```

The site is served at `http://127.0.0.1:5000`. A SQLite database (`instance/pingsense.db`) is created automatically on first run to store user accounts.

Set a real `SECRET_KEY` environment variable before deploying anywhere beyond local dev — the app falls back to an insecure default key otherwise:

```bash
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
```

## Accounts

Users can sign up with a username, email, and password (`/register`), then log in/out (`/login`, `/logout`). Passwords are hashed with Werkzeug's `generate_password_hash`; sessions are managed by Flask-Login; forms are CSRF-protected via Flask-WTF.

## Rubber database

`data/table_tennis_rubbers.csv` is read into memory once at app startup. The `/rubbers/data` endpoint serves it page by page:

```
GET /rubbers/data?page=<n>&q=<search term>
```

- `page` (default `1`) - which 20-row page to return; out-of-range values clamp to the last page.
- `q` (optional) - a case-insensitive substring match against rubber names; applied before pagination, so `total`/`total_pages` reflect the filtered count, not the full 984.

Response shape:

```json
{
  "rubbers": [ { "Name": "...", "Brand": "...", "Speed": "9.1", ... }, ... ],
  "page": 1,
  "page_size": 20,
  "total": 984,
  "total_pages": 50
}
```

The `/rubbers` page's Prev/Next/page-number controls and search box just change these two query params and re-fetch — no client-side slicing or filtering.

## Data source

Data was compiled from [revspin.net/rubber](https://revspin.net/rubber/), a community-driven table tennis equipment review site, filtered to rubbers with more than 3 user ratings.
