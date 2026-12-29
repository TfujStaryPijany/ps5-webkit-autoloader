<p align="center">
 <img src="./assets/icon.svg" width="128" />
</p>
<h1 align="center">PS5 WebKit Autoloader</h1>
&nbsp;
<p align="center">Automatically loads the WebKit exploit and your elf payloads.<br>Supports firmwares <b>3.00&ndash;13.60</b>.</p>

<p align="center">
    <b>Other Autoloaders:</b><br>
    <a href="https://github.com/itsPLK/ps5-y2jb-autoloader">Y2JB</a> |
    <a href="https://github.com/itsPLK/ps5-bdjb-autoloader">BD-JB</a> |
    <a href="https://github.com/itsPLK/ps5-lua-autoloader">Lua</a>
</p>

## About this fork: separate Poops and Relapse shortcuts

This is a fork of [itsPLK/ps5-webkit-autoloader](https://github.com/itsPLK/ps5-webkit-autoloader)
(based on v0.9.1). **All credits go to [itsPLK/ps5-webkit-autoloader](https://github.com/itsPLK/ps5-webkit-autoloader)**
and the authors listed in [Credits](#credits). The fork only changes **how the exploit is chosen**.

**Why:** up to v0.8.x upstream picked the exploit automatically: Relapse
whenever a network connection is active, Poops only when offline. On my PS5
(FW 11.40) Relapse did not work, while Poops does. But I want to stay connected
to the network (FTP and other payloads that need it), so with the automatic
choice I could never get Poops without pulling the network first.

Since upstream v0.9.0 Relapse is ufm42's Wobkot implementation with its own
FW 11.40 offsets, works offline, and Poops was dropped. This fork keeps Poops
as a backward-compatible fallback: the Relapse shortcut runs the new upstream
Relapse, the Poops shortcut still runs Poops, so nothing has to be reinstalled
if one of them does not work on a given console.

**What changed:** one installer (`VARIANT=dual`) now adds **two homescreen
shortcuts**, each forcing its exploit regardless of the network state:

| Shortcut | Exploit |
|---|---|
| **WebKit Autoloader Poops** | always Poops, also with the network connected |
| **WebKit Autoloader Relapse** | always Relapse |

Icons carry a POOPS / RELAPSE label. The original "WebKit Autoloader" shortcut,
if installed, is not touched. Build and technical details are in
[Dual build](#dual-build-one-installer-two-homescreen-shortcuts) below.

Summary of code changes:

- `payloads/autoloader.js`: the exploit can be forced through the second
  payload argument of the entry page; the automatic rules only apply when the
  firmware cannot run the forced exploit (Poops outside 7.00-12.00).
- `src/app_installer.c`: installs several homescreen apps from one installer
  (replaces the shared single-app installer from remote-loader for this build).
- `tools/gen_version.py`: variant table (`auto` = upstream, `dual`) with title
  IDs, port, names and per-app `param.json`; `tools/gen_icons.py`: labelled icons.
- `tools/build_modular_page.py`, `tools/gen_file_registry.py`, `Makefile`:
  `poops.html` / `relapse.html` entry pages and their `/app/` pointers cached
  in the same AppCache.
- `build_dual.sh` (installer ELF + PC host via Docker), `build_exe_wine.sh`
  (Windows `.exe` via PyInstaller under Wine).
- Tests: forced-exploit selection and the multi-app installer
  (`tools/test_app_installer_native.py`).

## Why WebKit Autoloader?

WebKit exploits are usually loaded by pointing your PS5's DNS at some server hosted by someone on the internet. That means you're putting your trust in whoever runs that server — and if it goes down, changes, or disappears, your setup breaks.

This autoloader does it differently:

- **Fully offline, no third-party DNS.** After a one-time install from your PC, everything is served straight from your PS5. There's nothing external to go down or change behind your back.
- **One-time setup, then a homescreen shortcut.** Once it's installed, you don't need a PC or the internet — just launch "WebKit Autoloader" from the homescreen and you're done.
- **Payloads loaded the way you already know.** After the exploit chain runs, your payloads are sent just like in [Y2JB](https://github.com/itsPLK/ps5-y2jb-autoloader) / [BD-JB](https://github.com/itsPLK/ps5-bdjb-autoloader) / [Lua](https://github.com/itsPLK/ps5-lua-autoloader) autoloaders — via **Payload Manager**, or a custom `autoload.txt`.


## Setup Instructions

There are two ways to set up the autoloader, depending on whether you're already jailbroken.

### Already jailbroken? Just load the installer ELF

1. Download `webkit-autoloader-installer_vX.Y.Z.elf` from the [Releases](https://github.com/itsPLK/ps5-webkit-autoloader/releases) page.
2. Send it to your PS5 with `elfldr`, or launch it from Payload Manager.
3. The installer opens the browser to cache the autoloader page, creates the **WebKit Autoloader** app on the homescreen, and exits.
4. **Reboot once**, then launch **WebKit Autoloader** from the homescreen.

### Not jailbroken yet

If you aren't jailbroken yet, you'll need to host the exploit locally on your PC for the initial setup:

1. Download `webkit-autoloader-host.py` (or the `.exe`) from the [Releases](https://github.com/itsPLK/ps5-webkit-autoloader/releases) and run it on a PC on your network.
2. On your PS5, set your network's DNS server to your PC's IP address.
3. Open the **User's Guide** from Settings to run the installer, which adds the **WebKit Autoloader** app to your homescreen.
4. **Reboot once**, then launch **WebKit Autoloader** from the homescreen.

## How to Use

There are two ways to configure payloads:

### 🟢 Option 1: Payload Manager

If no `autoload.txt` config is found, the autoloader will automatically launch **[Payload Manager](https://github.com/itsPLK/ps5-payload-manager)** — a fully-featured PS5 payload manager with a web UI. This lets you configure and send payloads directly from your browser, without needing to manually set up config files or transfer ELF files ahead of time.

Just run the autoloader — if there's nothing configured, Payload Manager starts automatically.

> **Note:** Payload Manager also has its own built-in autoload feature, which lets you configure payloads to load automatically on startup — all managed through its web UI. This is separate from the `autoload.txt` mechanism described below.

---

### ⚙️ Option 2: Manual Config (`autoload.txt`)

For a fixed, automated payload chain, you can configure payloads manually:

- Create a directory named `ps5_autoloader`.
- Inside this directory, place your `.elf` / `.bin` files, and an `autoload.txt` file.
  - In `autoload.txt`, list the files you want to load, one filename per line.
  - Filenames are case-sensitive — ensure each name exactly matches the file.
  - You can add lines like `!1000` to make the loader wait 1000 ms before sending the next payload.
- Put the `ps5_autoloader` directory in one of these locations (priority order - highest first):
  - Root of a USB drive
  - Internal drive: `/data/ps5_autoloader`

> **Note:** When an `autoload.txt` config is found, Payload Manager is **not** launched automatically. If you also want Payload Manager available, place `pldmgr.elf` in your `ps5_autoloader` directory and add it to `autoload.txt`.

## Additional Info

<Details>
<Summary><i>How to update the autoloader?</i></Summary>

The autoloader content is cached on the console, so updating is exactly the same as the initial install. Simply follow the **[Setup Instructions](#setup-instructions)** using the new release files. 

The latest installer payload will re-create the homescreen app and refresh the cached page for you. Your payloads and `autoload.txt` on USB / internal storage are never touched.
</Details>

<Details>
<Summary><i>How to use a custom ELF Loader?</i></Summary>

The autoloader uses a custom version of **elfldr** that only accepts connections from the PS5 itself (localhost). This improves security by preventing unauthorized devices on your network from sending payloads to your console.

If you want to use a "normal" ELF Loader that allows sending payloads from any device, you can simply load it through **Payload Manager**.

Alternatively, if you are using a manual config file (`autoload.txt`):
1. Place your custom ELF Loader (e.g. `elfldr.elf`) in the `ps5_autoloader` directory.
2. Add `elfldr.elf` to your `autoload.txt`.
3. **Note**: If you are loading other payloads right after `elfldr.elf` in your `autoload.txt`, add a sleep command immediately after it (like `!4000` to sleep for 4 seconds) to give the new ELF Loader time to start up and listen before subsequent payloads are sent.

Example `autoload.txt`:
```text
# Load custom ELF Loader
elfldr.elf
# Give it 4 seconds to start up (only needed if sending more payloads)
!4000
# Send other payloads
etaHEN.elf
```
</Details>

---

## For developers

If you want to create or test your own WebKit payloads, check out [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader), which this project is based on. It lets you send and run JavaScript payloads directly over the network on port 9027.

Build both release artifacts with `./build_release.sh` (Docker required). The modular
page uses remote-loader's vendored Wobkot userland and Relapse on all supported
firmwares. `autoloader.js` remains the first payload and owns
exploit dispatch; `autoload.js` is executed last, after Relapse has started elfldr.
Run `make test` for the local checks and `make dev` for a local preview.
See [ARCHITECTURE.md](ARCHITECTURE.md).

## Credits

* **All credits go to [itsPLK](https://github.com/itsPLK) and the original [ps5-webkit-autoloader](https://github.com/itsPLK/ps5-webkit-autoloader)**. This fork only adds the separate Poops / Relapse shortcuts.
* **[ufm42](https://github.com/ufm42)** — [Wobkot](https://github.com/ufm42/wobkot), the active userland, ROP, and Relapse base
* **[jordyidk](https://github.com/jordyidk)** & contributors - [slopkit (Poops)](https://github.com/jordyidk/slopkit), kept in this fork for the Poops shortcut
* **[soniciso1](https://github.com/soniciso1)**, **[ntfargo](https://github.com/ntfargo)** & contributors — [Relapse](https://github.com/soniciso1/relapse)
* **[john-tornblom](https://github.com/john-tornblom)** — [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk/) and [elfldr](https://github.com/ps5-payload-dev/elfldr)
* See [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) for runtime and toolchain credits.
* Everyone else contributing to the PS5 homebrew scene.


## Disclaimer

This tool is provided as-is for research and development purposes only. Use at your own risk. The developers are not responsible for any damage, data loss, or consequences resulting from the use of this software.

## License

This project is licensed under the GPL-3.0 License.

## Donate
- [donate to PLK](DONATE.md)

## Dual build: one installer, two homescreen shortcuts

`make VARIANT=dual` (or `./build_dual.sh` with Docker) builds one installer that
caches the autoloader once and installs two homescreen apps, each forcing its
exploit instead of the automatic choice:

| Shortcut                  | Title ID  | Opens                                   | Exploit |
|---------------------------|-----------|-----------------------------------------|---------|
| WebKit Autoloader Poops   | WKAL00002 | `http://127.0.0.1:18182/app/poops.html`   | Poops   |
| WebKit Autoloader Relapse | WKAL00003 | `http://127.0.0.1:18182/app/relapse.html` | Relapse |

Port 18182 is its own WebKit origin, so the original WebKit Autoloader
(WKAL00001, port 18181) is left untouched. Icons get a labelled colour band.
The forced exploit is passed as the orchestrator's second payload argument
and only falls back to Relapse where Poops has no profiles (outside FW
7.00-12.00). Without a forced exploit (index.html) the choice is upstream's:
always Wobkot Relapse.

```sh
./build_dual.sh        # webkit-autoloader-dual-installer_v*.elf + -host_v*.py
HOST_ONLY=1 ./build_dual.sh
```

Send the ELF to the ELF loader once, or run the PC setup host
`webkit-autoloader-dual-host_v*.py`. `./build_exe_wine.sh` packs it into a
Windows `.exe` with PyInstaller under Wine (own Wine prefix, first run downloads
Python 3.11.9 for Windows and PyInstaller). Or on Windows itself:

```bat
pip install pyinstaller
pyinstaller --onefile --python-option "X utf8" --icon assets\icon.ico webkit-autoloader-dual-host_v<version>.py
```

Note: the installer's "clear WebKit data" repair wipes the whole per-user
`webkit/shell` directory, i.e. the caches of all WebKit Autoloader installs.
