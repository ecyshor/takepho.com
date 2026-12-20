# Install Takeout Photo — instructions for an AI agent

This page is written so you can hand it to any AI coding agent (Claude Code,
Codex, Cursor, Gemini CLI, …) or follow it yourself. Give the agent this prompt:

> Install Takeout Photo by following https://takepho.com/install.md

It covers the desktop app on **macOS** and **Windows**, and the **Docker** install
for a NAS, a home server or a Linux machine. Everything needed is linked from this
page; no source code or account is needed to install.

Takeout Photo turns a Google Photos Takeout export into a holiday timeline: trips,
places, the best photos per trip, routes on a map. It runs locally; photos are never
uploaded to our servers. Website: https://takepho.com

---

## Rules for the agent

Follow these while installing:

1. **Ask the user before you act** when:
   - the target is not obvious: this computer, or a NAS / server reached over SSH?
   - you would install Docker, change system settings or need admin / `sudo`;
   - you need a path you can't find yourself (where the Google Takeout archives
     are, which NAS share should hold the app data);
   - you need the user's Google account email (Docker installs, step D4). Never
     guess it or make one up.
2. **Download only from the URLs on this page**: the GitHub releases of
   `ecyshor/takepho.com` and the GHCR images `ghcr.io/ecyshor/takepho` /
   `ghcr.io/ecyshor/takepho-cuda`. Don't use mirrors, other package sources or
   build from source.
3. **Never expose the app to the internet**: no router port forwarding, no public
   tunnels, no `0.0.0.0` firewall openings to the WAN. LAN, VPN (Tailscale,
   WireGuard) or an HTTPS reverse proxy the user already runs are fine.
4. **Don't turn off OS security features** (Gatekeeper, SmartScreen, Windows
   Defender, the firewall) to get the app running. If the OS asks for a
   confirmation, tell the user what to click.
5. **Leave the human steps to the human**: signing in, buying a plan, choosing
   which Takeout to import. Point them at the screens (see "After installing").
6. **Verify before you report success** with the check listed for each install,
   and report the URL / app location, the version and anything you skipped.

## Step 0 — find out where it goes

Collect these facts (run the commands; ask only for what you can't detect):

| Fact | How to find it |
|---|---|
| Target machine | Ask if unclear: this computer, or a NAS / home server (and how you reach it, e.g. `ssh user@nas.local`) |
| OS and CPU | macOS: `sw_vers -productVersion` and `uname -m`. Linux: `uname -sm` and `cat /etc/os-release`. Windows (PowerShell): `[Environment]::OSVersion.Version` and `$env:PROCESSOR_ARCHITECTURE` |
| Takeout location | Ask, or look for folders with `takeout-*.zip` / `takeout-*.tgz` files (e.g. `~/Downloads`, `~/Documents/takeout`, a NAS share). Optional: the app also imports from Google Drive or a Google account later |

Then pick the install:

| Target | Install |
|---|---|
| Mac with Apple silicon (`uname -m` = `arm64`), macOS 12 or later | **A — macOS app** |
| Windows 10 / 11, 64-bit x64 (`AMD64`) | **B — Windows app** |
| NAS, home server, Linux PC, Raspberry Pi 4/5 (64-bit OS), Intel Mac, or anything else with Docker | **D — Docker** |

A Mac or Windows PC can also run the Docker install if the user prefers a browser
UI shared on the home network; the desktop app is the simpler default there.

---

## A — macOS app

Apple silicon only, macOS 12 (Monterey) or later. The app is signed with an Apple
Developer ID and notarized, and updates itself.

```bash
# A1. check the machine
uname -m              # must print arm64
sw_vers -productVersion   # must be 12 or higher

# A2. download the latest release
DMG="$HOME/Downloads/TakeoutPhoto-macos-arm64.dmg"
curl -fL --retry 3 -o "$DMG" \
  https://github.com/ecyshor/takepho.com/releases/latest/download/TakeoutPhoto-macos-arm64.dmg

# A3. install into /Applications (replaces an older copy; quit the app first if it runs)
MNT="$(mktemp -d)"
hdiutil attach "$DMG" -nobrowse -readonly -mountpoint "$MNT"
rm -rf "/Applications/Takeout Photo.app"
ditto "$MNT/Takeout Photo.app" "/Applications/Takeout Photo.app"
hdiutil detach "$MNT"
rm "$DMG"

# A4. verify the signature and notarization, then start it
codesign --verify --deep --strict "/Applications/Takeout Photo.app" && echo signature-ok
spctl --assess --type execute -vv "/Applications/Takeout Photo.app"   # expect: accepted, source=Notarized Developer ID
defaults read "/Applications/Takeout Photo.app/Contents/Info.plist" CFBundleShortVersionString
open "/Applications/Takeout Photo.app"
```

If `/Applications` isn't writable without admin rights, ask the user, or install
into `~/Applications` instead (same commands with that path).

**Done when** the app window opens. On first start it downloads its AI model
(about 580 MB) in the background; a banner shows the progress and the rest of the
app is usable meanwhile.

Where things live: data in `~/Library/Application Support/TakeoutPhoto/`, log in
`~/Library/Logs/TakeoutPhoto/desktop.log`. Updates: automatic (Sparkle); the app
menu has "Check for Updates…".

Uninstall: quit the app, delete `/Applications/Takeout Photo.app`; delete the data
folder above only if the user wants their library gone too (ask first).

---

## B — Windows app

Windows 10 or 11, 64-bit (x64). Installs per user, no admin rights needed.

**The Windows app is not code-signed yet.** When it is started from a browser
download, Windows SmartScreen shows "Windows protected your PC"; the user clicks
**More info → Run anyway**. Tell the user this up front. Do not disable
SmartScreen.

Run in PowerShell:

```powershell
# B1. check the machine
[Environment]::Is64BitOperatingSystem   # must be True
$env:PROCESSOR_ARCHITECTURE              # AMD64 (x64)

# B2. download the latest installer
$setup = Join-Path $env:TEMP 'TakeoutPhoto-windows-x64-setup.exe'
Invoke-WebRequest -UseBasicParsing -OutFile $setup `
  -Uri 'https://github.com/ecyshor/takepho.com/releases/latest/download/TakeoutPhoto-windows-x64-setup.exe'

# B3. install silently for the current user (Inno Setup installer).
# It closes a running copy, installs into %LOCALAPPDATA%\Programs\Takeout Photo,
# adds a Start menu shortcut and starts the app when it finishes.
Start-Process -FilePath $setup -Wait -ArgumentList '/VERYSILENT','/SUPPRESSMSGBOXES','/NORESTART','/CURRENTUSER'
Remove-Item $setup

# B4. verify
$exe = Join-Path $env:LOCALAPPDATA 'Programs\Takeout Photo\TakeoutPhoto.exe'
Test-Path $exe                          # must be True
(Get-Item $exe).VersionInfo.ProductVersion
```

Add `/TASKS="desktopicon"` to the arguments if the user wants a desktop shortcut.
To start it later: Start menu → **Takeout Photo**, or run `$exe`.

No installer wanted? The portable zip works too: download
https://github.com/ecyshor/takepho.com/releases/latest/download/TakeoutPhoto-windows-x64.zip,
extract it to a folder the user picks and run `TakeoutPhoto\TakeoutPhoto.exe`
(the portable copy doesn't update itself).

**Done when** the app window opens. First start downloads the AI model (about
580 MB) in the background, as on macOS.

Where things live: data in `%LOCALAPPDATA%\TakeoutPhoto\`, log in
`%LOCALAPPDATA%\TakeoutPhoto\Logs\desktop.log`. Updates: automatic (WinSparkle),
or Settings → Updates.

Uninstall: Settings → Apps → Takeout Photo → Uninstall. Delete the data folder only
if the user wants the library gone too (ask first).

---

## D — Docker (NAS, home server, Linux)

One container serves the web UI and the API. The Takeout folder is mounted
read-only; the app never changes or copies the originals.

### D1. Check the host

Run on the target machine (over SSH for a NAS):

```bash
uname -m                 # x86_64 or aarch64 (arm64). 32-bit ARM is not supported
docker version --format '{{.Server.Version}}'
docker compose version   # needs Compose v2.24 or later
free -g 2>/dev/null || true   # at least 4 GB free for the container, 8 GB for big libraries
```

- No Docker? Ask the user before installing it. On a NAS use its own package:
  Synology **Container Manager** (DSM 7.2+), Unraid (built in, plus the **Compose
  Manager** plugin), TrueNAS SCALE **Apps**, or Portainer if they use it. On a Linux
  PC use the distribution's Docker Engine + Compose plugin packages, or Docker's
  official instructions (https://docs.docker.com/engine/install/).
- `docker` needs `sudo`? Use `sudo docker …` (ask first), or a user in the
  `docker` group.
- Disk: the app data grows to about 400 KB per photo that belongs to a trip and
  35 KB per other photo, plus room for Google Drive downloads while they import.
  Put it on a volume with space (on a NAS: a share, not the system partition).

### D2. Create the install folder and download the files

```bash
mkdir -p ~/takepho && cd ~/takepho      # on a NAS e.g. /volume1/apps/takepho
curl -fsSLO https://takepho.com/self-host/compose.yaml
curl -fsSLO https://takepho.com/self-host/backend.env.example
cp backend.env.example backend.env
```

`compose.yaml` runs the image `ghcr.io/ecyshor/takepho` (public, multi-arch:
amd64 + arm64). Read it once; it is short and commented.

### D3. Write `.env` (compose settings)

Pin the newest release, so the install only changes when the user updates it:

```bash
VERSION="$(curl -fsSL https://api.github.com/repos/ecyshor/takepho.com/releases/latest \
  | sed -n 's/.*"tag_name": *"v\{0,1\}\([^"]*\)".*/\1/p')"
echo "$VERSION"    # e.g. 1.4.0 — the image tag ghcr.io/ecyshor/takepho:$VERSION
```

Then create `.env` next to `compose.yaml`:

```dotenv
# image tag: a release version (from the command above), or latest
TAKEPHO_VERSION=1.4.0
# host folder with the Google Takeout archives (.zip / .tgz); mounted read-only at /takeout
TAKEOUT_DIR=/volume1/takeout
# host port of the web UI
TIMELINE_PORT=8080
# optional: app data on a host path instead of the Docker volume "timeline-data"
# TIMELINE_DATA=/volume1/apps/takepho/data
```

- `TAKEOUT_DIR` must exist (create an empty folder if the user will import from
  Google Drive or a Google account instead). Default: `~/Documents/takeout`.
- Check `TIMELINE_PORT` is free: `ss -ltn | grep -w 8080` should print nothing;
  pick another port (8081, …) otherwise.
- Leave `TIMELINE_DATA` unset unless the user wants the data in a specific
  folder; the named Docker volume is the safest default.

### D4. Lock it to the user's Google account

`compose.yaml` turns on Google sign-in (`AUTH_ENABLED=true`). **Always** set who
may sign in; otherwise the first person who opens the page and signs in owns the
install. Ask the user for their Google account email(s), then add to
`backend.env`:

```dotenv
AUTH_ALLOWED_EMAILS=user@gmail.com
```

Comma-separate several accounts (`a@gmail.com,b@gmail.com`) or allow a whole
domain (`@example.com`). Only if the user explicitly asks for no login on a
trusted network, set `AUTH_ENABLED=false` in `.env` instead.

### D5. Optional: NVIDIA GPU

Only on `x86_64` hosts with an NVIDIA GPU, the NVIDIA driver 580 or later and the
NVIDIA Container Toolkit (`docker run --rm --gpus all ubuntu nvidia-smi` must
work). The GPU speeds up the AI photo analysis; without one it runs on the CPU.
In `compose.yaml`, change the image line to

```yaml
    image: ghcr.io/ecyshor/takepho-cuda:${TAKEPHO_VERSION:-latest}
```

and add under the `app:` service:

```yaml
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

The CUDA image is a 3 GB download (about 8 GB on disk).

### D6. Start and verify

```bash
docker compose pull
docker compose up -d
docker compose ps                         # app: running, (healthy) after ~30 s
curl -fsS http://localhost:8080/health    # {"status":"healthy"} (use your TIMELINE_PORT)
docker compose exec app ls /takeout       # lists the Takeout archives
docker compose logs --tail 50 app         # no tracebacks
```

**Done when** `/health` answers `healthy`. Find the address the user opens in
their browser: `http://<host-name-or-LAN-IP>:8080` (`hostname -I` or the NAS's
name, e.g. `http://nas.local:8080`).

**NAS web UIs instead of SSH**: in Synology Container Manager → Project → Create,
in Unraid's Compose Manager → Add New Stack, in TrueNAS SCALE Apps → Custom App →
Install via YAML, or in a Portainer stack: paste the contents of `compose.yaml`
and put the `.env` values from D3 into the project's `.env` / environment
variables. These UIs don't always load a `backend.env` file, so add the D4
setting straight into the pasted YAML, under `environment:` of the `app` service:

```yaml
      AUTH_ALLOWED_EMAILS: user@gmail.com
```

Then deploy and check `/health` as above.

### Updating, backup, uninstall

- **Update**: set `TAKEPHO_VERSION` in `.env` to the new release (D3), then
  `docker compose pull && docker compose up -d`. Running imports pause and resume
  on their own after the restart; data is kept.
- **Backup**: the app data (`timeline-data` volume or `TIMELINE_DATA` folder) plus
  the Takeout folder.
- **Uninstall**: `docker compose down` keeps the data. `docker compose down -v`
  deletes the app data volumes — run it only if the user explicitly asks.

More detail (reverse proxies, Strava callback setup, troubleshooting):
https://takepho.com/self-host/

---

## After installing — what the user does

Tell the user these steps; they need a human:

1. **Open the app** (desktop window, or the Docker URL in a browser; on Docker,
   sign in with the allowed Google account).
2. **Try it**: "Try with sample data" shows the app with a sample library, free.
3. **Import their photos**: on the **Takeout** page, pick the source in the
   "Takeout source" card — a local folder (on Docker: `/takeout`), a Google Drive
   link or their Google account — then "Import now". The "How to get your Takeout"
   guide on that page explains how to request the export from Google.
4. **Plan**: without one the app runs as **Lite** (free, limited). The full
   library and automatic imports need a plan: **Settings → Account**, sign in with
   Google or Apple and buy it there. A NAS install counts as one of the account's
   2 devices and needs internet at least once a month to refresh the licence.
   Pricing: https://takepho.com/#pricing
5. **Connect an AI assistant (optional)**: **Settings → Agent access (MCP)** — turn
   it on, generate a token, copy the Claude Code command shown there (or the JSON
   config for other MCP clients). It lets the assistant search the library, show
   photos, open them in Google Photos / Apple Photos / Proton Photos and check
   imports and sync; it is off by default and token-protected (desktop:
   `http://127.0.0.1:47823/api/mcp`, Docker: `http://<host>:<port>/api/mcp`, see
   https://takepho.com/self-host/). Available from the release after 1.5.0 — if
   the card isn't there, update the app.

## Report back

Finish with a short report for the user:

- which install (macOS app / Windows app / Docker) and the version;
- where it is: the app location, or the URL and the install folder with
  `compose.yaml`, `.env` and `backend.env`;
- the verification result (signature check / version / `/health`);
- what is left for them: SmartScreen click (Windows), sign-in, import, plan;
- AI-assistant access (MCP) only if the user asked for it — otherwise don't
  mention it.
