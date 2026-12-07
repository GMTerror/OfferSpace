# OfferSpace

OfferSpace is a Flask website for browsing current and expired store offers. It uses SQLAlchemy to read offer records from a PostgreSQL-compatible database and renders pages with Jinja templates.

## Features

- Browse featured offers and stores on the home page.
- View current and expired offers by store.
- View offer details, including an embedded PDF flyer.
- Show static About, Contact, and `ads.txt` pages.
- Automatically update offer validity and featured status from their dates. Offers more than 30 days past their end date are removed.

## Requirements

- Python 3.12
- A PostgreSQL database

## Run locally

1. Create and activate a virtual environment:

   ```powershell
   py -3.12 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Set the required environment variables in PowerShell:

   ```powershell
   $env:SECRET_KEY = "replace-with-a-random-secret"
   $env:DB_URI = "postgresql+psycopg2://username:password@host:5432/database"
   ```

4. Start the development server:

   ```powershell
   python OfferWeb.py
   ```

   Open [http://localhost:5000](http://localhost:5000).

The application creates the `offer_list` table on startup, but does not insert offer records. Populate that table in the configured database for offers to appear.

## Configuration

| Variable | Purpose |
| --- | --- |
| `SECRET_KEY` | Flask secret key. Set a unique secret in deployment. |
| `DB_URI` | SQLAlchemy database connection URI. PostgreSQL is supported by the included `psycopg2-binary` driver. |

Offer dates (`s_date`, `e_date`, and `fe_date`) are expected in `DD-MM-YYYY` format. `file_src` identifies the offer flyer used by the offer page.

## Pages

| Path | Description |
| --- | --- |
| `/` | Featured offers and stores |
| `/about` | About page |
| `/contact` | Contact page |
| `/store/<name>` | Current and expired offers for a store |
| `/offer/<id>` | Offer details and flyer |
| `/ads.txt` | Serves the repository's `ads.txt` |

## Deployment

The included `Procfile` starts the app with Gunicorn. The included `vercel.json` configures deployment with Vercel's Python runtime. Configure `SECRET_KEY` and `DB_URI` in your deployment environment before starting the application.

## Project layout

```text
OfferWeb.py       Flask application and SQLAlchemy model
requirements.txt  Python dependencies
templates/        Jinja HTML templates
static/           CSS, JavaScript, and favicon
Procfile          Gunicorn start command
vercel.json       Vercel Python runtime configuration
```
