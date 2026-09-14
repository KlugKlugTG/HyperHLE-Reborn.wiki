# AppDB

`appdb/` is the compatibility-report web app (Python/FastAPI + SQLite), deployed at https://appdb.touchhle.org. It lives in this repo alongside the emulator.

## Running locally

```sh
cd appdb
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

The SQLite database is created and seeded with demo data on first start.

## Authentication & API

* Submitting reports needs GitHub OAuth: set `GITHUB_OAUTH_CLIENT_ID` / `GITHUB_OAUTH_CLIENT_SECRET`. Without them the app runs read-only.
* The triage JSON API requires `APPDB_TRIAGE_TOKEN`.

## Relationship to the emulator

Compatibility reports mirror the app-testing loop: run an app under HyperHLE (locally or via the **run_ipa.yml** CI workflow), then file a report on AppDB with the working/broken status and logs.
