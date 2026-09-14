# AppDB

`appdb/` in the repository is a second product bundled with HyperHLE: a **FastAPI + SQLite** web app for collecting and browsing app-compatibility reports. Public instance: **https://appdb.touchhle.org**

## What it does

* Per-app compatibility entries: works / partial / broken, with notes, devices and build versions.
* GitHub OAuth sign-in for submitting reports (read-only browsing works without login).
* A triage JSON API protected by a token (`APPDB_TRIAGE_TOKEN`) used to prioritise emulator work.

## Running locally

```sh
cd appdb
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

* The SQLite database is created and seeded with demo data on first start.
* Set `GITHUB_OAUTH_CLIENT_ID` / `GITHUB_OAUTH_CLIENT_SECRET` to enable report submission; without them the app runs read-only.
* Set `APPDB_TRIAGE_TOKEN` to protect the triage API.

## How it fits the emulator

AppDB reports are the main input for deciding what to implement next in the frameworks layer — frequently-reported missing APIs in the `--dump=linking-info` output of popular apps become the compatibility backlog (see [[Debugging]] and [[Roadmap]]).
