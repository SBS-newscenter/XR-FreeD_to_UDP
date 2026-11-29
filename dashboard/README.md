# XRFD Dashboard (Rust + Svelte)

Central web dashboard for the XR-FreeD device. A Rust binary, `xrfd-dashboard`
(`dashboard/server/`), runs a UDP bridge thread that receives the device's diag
broadcast (UDP 50999) and relays control commands (UDP 50998); it serves a
Svelte/Vite frontend with live updates over SSE.

Runs as one always-on service on a PC that is **on the device's LAN segment**
(broadcasts do not cross routers/subnets). Other PCs/tablets browse to it over the LAN.

The target is **Linux** (`server-manager` supervises it via `server.toml`). A Windows
PC that has to host it runs these scripts under WSL2, in its mirrored networking mode so
the broadcast reaches the guest; that route is not tried.

## Install (once)

```
cd dashboard
bash setup/install.sh
```
Builds the binary (`cargo build --release --locked`) and the frontend, and — only if
`ufw` is active — adds inbound rules for UDP 50999 / TCP 10000. A default server has no
firewall, and `firewall.sh` is a no-op then.

Prerequisites, all **build time only**; the running service is the one binary and the built page:
- Rust — `rustup` (https://rustup.rs); the floor is `rust-version` in `dashboard/server/Cargo.toml`
- Node.js — e.g. via fnm/nvm

## Run

```
bash dashboard/setup/run.sh
```
Or as a managed service (autostart + restart-on-failure):
```
# edit WorkingDirectory in setup/xr-freed-to-udp.service to the deploy path, then:
sudo cp setup/xr-freed-to-udp.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now xr-freed-to-udp
```

Then open `http://localhost:10000` (this PC) or `http://<this-pc-ip>:10000` (other PCs).
The service conforms to the workspace `server.toml` contract, so `server-manager` can
supervise start/stop/restart and boot autostart.

## Develop

```
# the binary's tests, lint and format
cd dashboard/server && cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --check
# frontend dev server (proxies /api and /events to the running backend on :10000)
cd dashboard/frontend && npm run dev
```

## Endpoints

- `GET /` — Svelte dashboard
- `GET /api/status` — current state snapshot (JSON)
- `GET /events` — SSE stream of state snapshots
- `POST /api/cmd` `{ "cmd": "target 1 on" }` — relay a control command, returns the reply
- `GET /health` — `{status, pid, uptime_seconds, device}` (server.toml contract)

## No-signal alarm

The page shows a red band when the selected device's status lines stop for more than
`DEVICE_LIVE_S` (12 s), with the time of the last line and how long ago it was, and dims
the panels below it: they hold the last values received, not the present. A second band
appears when the page loses its own stream from this server.
`dashboard/server/src/bridge.rs::Bridge::watch_silence` logs the silence once and
republishes every `SILENT_REPUBLISH_S` while it lasts, so a page that was already open
learns of it.

## History on disk

`dashboard/server/src/history.rs::History` appends to two text files per local day under
`data/history/`, one record per line, fields joined by ` | `:

- `events-YYYY-MM-DD.txt` — time, kind, message: the page's event log. Kept, and the
  newest `LOG_MAXLEN` are loaded back into the page when the service starts.
- `status-YYYY-MM-DD.txt` — time, device address, the status line as received, for
  every device heard (about 3 MB a day per device). Files older than `STATUS_KEEP_DAYS`
  (30) are deleted on the first line of each day.

A write the disk refuses is reported once on stderr and dropped; the bridge keeps running.

## Device control (CLI)

From any PC on the device LAN:
```
tools/xrfd_ctl.sh "target 1 on"      # Linux/macOS — auto-discovers the device via diag broadcast
tools/xrfd_ctl.sh "status"
```
The Windows `target1_on.bat` / `status.bat` / `send.bat` are thin double-click wrappers
over the same UDP control; `xrfd_ctl.sh` covers them all.

## Legacy

`tools/xrfd_dashboard.ps1` (single-file PowerShell dashboard) remains as a lightweight
per-PC fallback. This service is the primary dashboard.
