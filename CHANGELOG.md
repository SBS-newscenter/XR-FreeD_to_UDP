# Changelog

One section per release, written from the merges into `main` since the tag
before it.

## v0.2.1 — 2026-11-29

The dashboard's backend is the Rust binary `xrfd-dashboard`; the Python
backend and the dashboard's Windows setup scripts are removed.

- Issue #3 (2/6): The Rust crate's foundation: the device's messages and the disk history (PR #5)
- Issue #3 (3/6): What the dashboard knows and the snapshot it sends the page, in Rust (PR #6)
- Issue #3 (4/6): The UDP bridge in Rust (PR #7)
- Issue #3 (5/6): The page's server and the service's entry point in Rust (PR #8)
- Issue #3 (6/7): run.sh starts the Rust binary and install.sh builds it (PR #9)
- Issue #3 (7/7): remove the Python backend and the Windows setup scripts (PR #10)

## v0.2.0 — 2026-11-28

The first tagged release.

- Issue #1: Report a silent device on the page and record what the dashboard hears (PR #2)
- Issue #3 (1/2): The design of the dashboard's backend as a Rust binary (PR #4)
