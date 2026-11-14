# Updates

BIMCraft tells you when a **newer release** is out, and can install it for you.

**On this page:** [How it works](#how-it-works) · [Updating](#updating) · [Turning it off](#turning-it-off) · [For agents](#for-agents)

---

## How it works

When the desktop app starts, it makes **one HTTPS request** to GitHub for this project's latest release, on a thread of its own with a
15-second timeout, so the window never waits. Being offline, rate-limited, or getting something that isn't a release is ignored
without a word. It sends nothing of yours beyond what any HTTPS request carries (your address) and a `User-Agent` naming BIMCraft's
version. It follows `HTTPS_PROXY` and `ALL_PROXY`. A release counts when it's **published** (not a draft or pre-release) and its tag
(`vMAJOR.MINOR.PATCH`) is a later version than yours.

## Updating

A **banner** under the Options Bar offers it: **Update now**, **Later** (asks again next time) or **Skip this version**.
**File > Check for Updates Now** checks by hand.

| Your copy | What Update now does |
|---|---|
| **Windows installer** (in Program Files) | Downloads the `.msi`, checks its **SHA-256** against GitHub's digest, then **Restart and install** asks to save, closes, runs the installer and starts again with the same project. |
| **AppImage** | Replaces the file itself. |
| **macOS app** | Replaces the app in place. |
| Any other (deb, rpm, Arch, tarball, a build from source, portable zip) | A **Download** button opens the release page. |
| **Flatpak** | Has no network, so it never checks; install the newer `.flatpak` the same way. |

## Turning it off

**File > Check for updates at startup** (saved in `update.json` in your settings folder). Setting the environment variable
`BIMCRAFT_NO_UPDATE_CHECK` (to anything but empty) stops BIMCraft making **any** request and hides the menu items.

---

## For agents

`bimcraft-cli` and the MCP server **never** check for updates or use the network. Only the desktop app, in `crates/update`, does;
what comes from the network is treated as hostile. Details: `docs/areas/updates.md` in the repository. Related: [[Installing]].
