# Roadmap

Current focus areas, in rough priority order. This page is a living summary — the authoritative items live in the repo's issue tracker.

## Now

* **Broader app compatibility** — implement frequently-requested framework APIs (found via AppDB reports and `--dump=linking-info`).
* **GLES/Core Animation rendering** — shader-translation and composition fixes (black screens, wrong blending).
* **Android experience** — signed always-installable builds, in-app WebView polish.

## Later / ideas

* Performance: interpreter speedups, caching of guest→host bindings.
* Better tooling around AppDB triage.
* CI: keep artifact caching fast (Boost/Rust), expand `run_ipa.yml` smoke tests.

## Non-goals

* Emulating a full iOS kernel or firmware — HyperHLE is an HLE emulator by design.
* Anything conflicting with the clean-room / MPL 2.0 policy in the README.
