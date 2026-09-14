# Roadmap

This reflects the fork's current focus; for landed work see the repo's `CHANGELOG.md` and commit history.

## Current focus

* **Broader app compatibility** — implementing more iPhone OS framework APIs, driven by AppDB reports and `--dump=linking-info` dumps.
* **GPU/GLES correctness** — shader translation fixes, texture format handling, EAGL/Core Animation composition (removing black screens).
* **Android experience** — always-installable signed builds (auto-incrementing `versionCode`), in-app web views (`android_web_view.rs`), mobile-friendly input.
* **Faster iteration** — AI-assisted development, CI builds on every push to `trunk`, IPA smoke-test workflow ([[Debugging]]).

## Ideas / candidates

* Expanding GameKit / StoreKit stubs into functional implementations where feasible.
* Performance work in the ARM interpreter (`cpu/`) and memory layer (`mem/`).
* More automation around the run_ipa workflow for regression testing across app collections.

## Ground rules

* Clean-room policy: no code copied from upstream touchHLE's GerritHub; MPL 2.0 respected.
* Fork discussion stays out of the official touchHLE Discord (see the repo README statement).
