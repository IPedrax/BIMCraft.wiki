# Installing

BIMCraft runs on **Windows**, **Linux** and **macOS**. It's free: download it, install it, start it. No account is needed.

**On this page:** [Windows](#windows) · [Linux](#linux) · [macOS](#macos) · [Build it yourself](#build-it-yourself) ·
[If it won't start](#if-it-wont-start) · [Staying up to date](#staying-up-to-date) · [For agents](#for-agents)

All downloads are on the [Releases page](https://github.com/IPedrax/BIMCraft/releases). In the file names below, `<ver>`
is the version number (for example `0.12.0`). Each release has a `SHA256SUMS` file, so you can check a download wasn't
damaged.

Each download holds two programs: **BIMCraft**, the desktop app, and **bimcraft-cli**, the command line for scripts and AI
agents (see [[Working with Agents]]).

---

## Windows

| You want | Download |
|---|---|
| A normal install (recommended) | `bimcraft-<ver>-windows-x64.msi` |
| No install: unzip and run (for example from a USB stick, or on a PC where you can't install software) | `bimcraft-<ver>-windows-x64-portable.zip` |

### With the installer

1. Download the `.msi` file and double-click it.
2. **Windows SmartScreen may warn you**, because BIMCraft isn't code-signed yet. Click **More info**, then **Run anyway**.
3. Follow the short wizard. It installs into `Program Files\BIMCraft` unless you pick another folder, and asks whether you
   want a desktop shortcut.
4. Start BIMCraft from the Start menu.

The installer also makes `.bimc` projects (and `.bimf` families) open in BIMCraft when you double-click them, and adds
BIMCraft to **Open with** for `.ifc` files. A newer installer upgrades an older one in place. No Visual C++ runtime is
needed.

**Silent install** (for IT departments), with a desktop shortcut, into a folder of your choice:

```bat
msiexec /i bimcraft-<ver>-windows-x64.msi /qn DESKTOPSHORTCUT=1 INSTALLFOLDER="D:\Apps\BIMCraft"
```

### Portable

1. Download the `.zip` and unzip it anywhere.
2. Double-click `bimcraft.exe`.

It needs no rights. It only leaves its settings behind, in `%APPDATA%\BIMCraft`. To update it, unzip the new version over
the old one.

## Linux

Pick the format that suits your system. All of them work on any distribution with glibc 2.35 or later (Ubuntu 22.04,
Debian 12, Fedora 36 and newer). Builds exist for **x86_64** and **aarch64** (64-bit Arm), and some for **riscv64**.

| Your system | Download | Install with |
|---|---|---|
| Any (simplest) | `bimcraft-<ver>-linux-x86_64.AppImage` | `chmod +x` the file, then run it. Nothing to install. |
| Any, sandboxed | `bimcraft-<ver>-linux-x86_64.flatpak` | `flatpak install --user <file>` |
| Debian, Ubuntu | `bimcraft-<ver>-linux-x86_64.deb` | `sudo apt install ./<file>` |
| Fedora, RHEL, openSUSE | `bimcraft-<ver>-linux-x86_64.rpm` | `sudo dnf install ./<file>` |
| Arch | `bimcraft-<ver>-linux-x86_64.pkg.tar.zst` | `sudo pacman -U <file>` |
| Any, by hand | `bimcraft-<ver>-linux-x86_64.tar.gz` | Unpack anywhere and run `bin/bimcraft` |

For Arm, replace `x86_64` with `aarch64`. RISC-V (`riscv64`) has `.deb`, `.rpm` and `.tar.gz`, and needs glibc 2.39 or
later (Ubuntu 24.04, Debian 13).

Good to know:

- The **AppImage** updates itself when a new version is out (see [[Updates]]).
- The **Flatpak** is sandboxed: it can see your Documents folder and open other files through the file chooser. It has no
  network, so it never checks for updates; install the newer `.flatpak` the same way.
- The `.deb`, `.rpm` and Arch packages add BIMCraft to your applications menu, put `bimcraft` and `bimcraft-cli` on your
  path, and open `.bimc` projects, `.bimf` families and `.ifc` files in BIMCraft.

## macOS

| You want | Download |
|---|---|
| The app (Apple silicon and Intel, macOS 11 or later) | `bimcraft-<ver>-macos-universal.dmg` |
| Only the command line | `bimcraft-cli-<ver>-macos-universal.zip` |

1. Open the `.dmg` and drag **BIMCraft** to **Applications**.
2. The first time you open it, **macOS refuses**: it says Apple could not verify the app. This is because releases are not
   notarized by Apple yet. The download is not damaged.
   - **macOS 15 and later:** open **System Settings > Privacy & Security**, scroll to **Security**, and click **Open
     Anyway** next to the message about BIMCraft.
   - **macOS 14 and earlier:** Control-click the app, then choose **Open**.
3. After that it opens normally. It opens `.bimc` projects from Finder and offers itself under **Open With** for `.ifc` files.

The macOS app hasn't been tried by hand by the developers yet. If something doesn't work, please
[open an issue](https://github.com/IPedrax/BIMCraft/issues/new/choose).

## Build it yourself

You need [Rust](https://rustup.rs) 1.95 or later, and Git.

```sh
git clone https://github.com/IPedrax/BIMCraft
cd BIMCraft
cargo run --release -p bimcraft -- --sample      # builds and opens the desktop app on the sample house
cargo build --release                             # builds both programs into target/release/
```

The first build takes a while. On Linux you also need the X11, Wayland and OpenGL development headers; on Debian or Ubuntu:

```sh
sudo apt install libxkbcommon-dev libwayland-dev libx11-dev libxrandr-dev libxi-dev libgl1-mesa-dev
```

## If it won't start

- BIMCraft writes a log, `bimcraft.log`, in your settings folder (`%APPDATA%\BIMCraft` on Windows,
  `~/Library/Application Support/BIMCraft` on macOS, `~/.config/bimcraft` on Linux). It says the version, which graphics
  it started on, and what stopped it. On Windows a message box says so too.
- If the window never shows (often a graphics driver problem), just start BIMCraft again. On the next start it tries
  another way of drawing (DirectX 12, then Vulkan, then OpenGL on Windows) and keeps the first one that works.
- To choose the graphics yourself, set the environment variable `WGPU_BACKEND` to `vulkan`, `dx12` or `opengl`.
- Still stuck? See [[Troubleshooting]] or [open an issue](https://github.com/IPedrax/BIMCraft/issues/new/choose) with the log attached.

## Staying up to date

When BIMCraft starts, it checks GitHub for a newer version and shows a banner if there is one. See [[Updates]].

---

## For agents

- **The command-line binary** is `bimcraft-cli` (`bimcraft-cli.exe` on Windows). It's in every package beside the desktop app:
  `Program Files\BIMCraft\` (Windows installer), on the path (deb, rpm, Arch), `bin/` (tarball), and a separate zip on
  macOS. `bimcraft-cli --version` prints the release.
- **Headless use needs no display or GPU.** `bimcraft-cli run`, `convert`, `info`, `commands` and `mcp` work on a server or in CI.
- **Building from source** for an agent workspace: `cargo build --release -p bimcraft-cli` builds only the CLI, which is
  faster than the whole workspace.
- **Verifying a download:** `sha256sum -c SHA256SUMS --ignore-missing` in the folder holding the files.
- **Environment variables:** `WGPU_BACKEND` (`vulkan`, `dx12`, `opengl`) picks the desktop's graphics;
  `BIMCRAFT_NO_UPDATE_CHECK` (any non-empty value) stops the desktop from contacting GitHub; `BIMCRAFT_FAVORITES` moves the
  settings folder. The CLI and the MCP server never check for updates.
