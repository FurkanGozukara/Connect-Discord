<!-- SECOURSES:START -->
<div align="center">

# Connect Discord: Windows Launcher With a Local Proxy for the Discord App

**A Python launcher that starts the official Discord desktop app on Windows through a local proxy on your own PC, without a VPN, a driver or administrator rights.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Made for SECourses Patreon members.** Our own 1-click installers, apps and updates are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use it in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

Connect Discord starts the installed Discord app with a proxy that listens only on `127.0.0.1`. The proxy looks up the Discord hosts with DNS over HTTPS and splits the first TLS message of a connection into smaller parts. Some networks filter connections by reading that message, and the split version passes.

It touches only the host names in `domains.txt`. The traffic stays encrypted between Discord and its servers, and the Windows proxy, DNS and firewall settings stay as they are. The full source code is in this repository.

## What you get

- Start it with `start_discord.bat` on Windows 10 or 11
- Tests several split modes on a real Discord connection and picks one that works
- `diagnose.cmd` checks DNS, proxy, TLS and the certificate
- Uses only the Python standard library and downloads a verified Python runtime when none is installed
- It does not hide your IP address, and voice and video normally use direct UDP outside the proxy

## 📖 Guides on furkangozukara.com

- [PC Setup, CUDA and Troubleshooting](https://furkangozukara.com/topics/pc-setup/): Make your PC AI-ready: the Windows and Ubuntu requirements installers, fixes for CUDA and C++ build errors, pre-compiled libraries, Hugging Face errors and installation tips.
- [Computer Tips & Tutorials: Windows, Python, SSDs and AI App Install Errors](https://furkangozukara.com/playlists/computer-related-informative-videos/): Practical computer tutorials: set up Python correctly before installing AI apps, fix common Windows install errors such as Microsoft Visual C++ 14.0.

## ❓ Questions and answers

**Does Connect Discord work like a VPN?**

No. There is no remote server. Your provider and Discord still see your normal IP address and connection data.

**Does it change the Discord installation?**

No. It makes a private copy of the start files in your user folder and leaves the official installation and your profile settings unchanged.

**What should I do when Discord still does not connect?**

Run `diagnose.cmd` first. If it reports `Diagnostic PASSED` and the app still fails, start it with `--verbose` and check whether a host name is missing from `domains.txt`.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

<!-- SECOURSES:END -->

# Connect Discord

[![Tests](https://github.com/FurkanGozukara/Connect-Discord/actions/workflows/tests.yml/badge.svg)](https://github.com/FurkanGozukara/Connect-Discord/actions/workflows/tests.yml)

Connect Discord (`DiscordBypass`) is a source-distributed, zero-package-
dependency launcher for the official Discord desktop app on Windows. It runs a
loopback-only HTTP CONNECT proxy, securely resolves an allowlist of Discord
hosts, automatically selects a working ClientHello fragmentation strategy, and
starts Discord with a local proxy auto-configuration (PAC) URL.

It applies the useful TLS-splitting idea behind GoodbyeDPI without installing
WinDivert or any other kernel driver. Nothing is decrypted, and no remote proxy
or VPN is used.

## Clone and run

Requirements:

- Windows 10 or 11
- The official Discord desktop application already installed
- Internet access on the first run

```powershell
git clone https://github.com/FurkanGozukara/Connect-Discord.git
cd Connect-Discord
.\start_discord.bat
```

You can also download GitHub's source ZIP, extract it, and double-click
`start_discord.bat`. Keep its console window open while using Discord.

There is no manual dependency setup. The launcher uses an existing Python 3.10+
installation when available. Otherwise, it downloads the official CPython
3.14.7 embeddable runtime from `python.org`, verifies its pinned SHA-256 hash,
and keeps it privately in `.runtime\python`. It does not install Python
system-wide or use a package manager. The download is about 12 MB and happens
only once.

For a live DNS, proxy, TLS, and certificate check, double-click `diagnose.cmd`.
It must report `Diagnostic PASSED`.

At startup, the launcher tries TCP urgent-byte, ordinary TCP, and TLS-record
fragmentation modes against a real certificate-validated Discord connection.
It launches Discord only after choosing a mode that works on the current
network. Use `--split-mode` to force a mode when troubleshooting.

The `tcp-oob` mode handles networks that reassemble the ordinary splits. It
adds one TCP urgent byte that the peer excludes from its normal TLS stream;
Discord's original handshake bytes and certificate validation stay intact.

`start_discord.bat` intentionally restarts an already-running Discord process
so its per-process PAC flag takes effect. It does not modify Discord's installed
files. The first Discord launch creates a private module cache and can take a
few seconds; later launches reuse it.

## Optional shortcut installation

Run this from the cloned or extracted directory:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

The installer copies the readable source to
`%LOCALAPPDATA%\Programs\DiscordBypass` and creates Start Menu and desktop
shortcuts. It needs no administrator permission. If Python is absent, the first
shortcut launch prepares the same verified private runtime inside that install
directory.

## What it changes

Nothing system-wide. The program:

- listens only on a random `127.0.0.1` port;
- serves a local PAC file;
- proxies only allowlisted HTTPS and secure WebSocket (`wss://`) destinations;
- accepts only `CONNECT` to allowlisted hostnames on TCP port 443;
- obtains public IPv4 answers over certificate-validated DNS-over-HTTPS;
- launches the installed official Discord executable with `--proxy-pac-url`
  and `--disable-quic`;
- creates a private per-user view of the installed official Discord host files;
- selects active installed modules from Discord's read-only `installer.db` and
  copies them into Discord's supported standalone-module layout;
- disables host and module update checks only in that private view, so neither
  updater can bypass the PAC during startup; and
- keeps Discord's TLS encryption end to end.

It does **not** install a service, driver, certificate, firewall rule, DNS
setting, registry entry, browser extension, or system proxy. It does not ask
for administrator rights, inspect message contents, save tokens, or write
connection logs to disk.

The private Discord view is stored below
`%LOCALAPPDATA%\DiscordBypass\shadow`. Hard links keep the official signed host
EXE/DLL bytes unchanged and consume no second copy of their file data. Active
modules are copied (about 150 MB for a typical installation) because Discord
may write module data in standalone mode; this prevents writes from reaching
the official installation. The official Discord installation and profile
settings are never edited.

This Git repository and its generated source ZIP contain no third-party EXE,
DLL, driver, or other binary. Runtime module copies come only from the user's
official Discord installation. The optional private Python runtime is fetched
directly from the Python Software Foundation and verified before execution.

## Expand the domain list

Edit [`domains.txt`](domains.txt). One suffix is accepted per line:

```text
discord.app
.discord.app
*.discord.app
```

All three forms allow the bare name and its subdomains. Blank lines, inline
comments, and full-line `#` comments are supported. Entries are normalized and
validated at startup; invalid lines stop startup with a precise filename and
line number.

Keep the list narrow. Every added suffix becomes eligible for the local proxy,
although the proxy still permits HTTPS port 443 only and rejects IP literals,
private resolver answers, and SNI names outside the same list.

## Useful commands

`run_python.cmd` uses the same existing-or-private Python selection as the main
launcher:

```powershell
# Run the live check without launching Discord
.\run_python.cmd -m discord_bypass --diagnose --no-launch --verbose

# Run the proxy without launching Discord
.\run_python.cmd -m discord_bypass --no-launch

# Use Discord PTB
.\start_discord.bat --channel ptb

# Use a fixed local port or a custom allowlist
.\start_discord.bat --port 8877 --domains-file .\my-domains.txt

# Run all offline tests
.\run_python.cmd -m unittest discover -s tests -v
```

The default 12 ms split delay can be tuned with `--split-delay-ms`. Larger
values may help unusually aggressive DPI but add connection setup latency.

## Build and verify the source package

Source-package builds require Python 3.10+ already available and use only
Windows PowerShell plus Python's standard library:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build_package.ps1
```

The script runs the complete offline test suite, builds
`dist\DiscordBypass-source.zip`, creates an internal `MANIFEST.sha256`, and
writes the archive hash beside the ZIP. The build itself never downloads code
or invokes a package manager.

## Uninstall

For a shortcut installation, use its Start Menu uninstall shortcut or run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File `
  "$env:LOCALAPPDATA\Programs\DiscordBypass\uninstall.ps1"
```

For a clone or extracted ZIP, stop the launcher and delete the directory. This
also removes its optional `.runtime` folder. There are no system settings to
restore.

## Limits

- This is DPI evasion, not anonymity. Discord and your ISP still see normal
  connection metadata and your public IP address.
- The PAC covers Discord HTTPS hostnames. Voice/video normally uses direct UDP;
  if an ISP blocks Discord IP ranges or UDP itself, a local TCP splitter cannot
  repair that path.
- Discord must be launched through this tool. An instance started normally does
  not inherit the PAC setting.
- Cloudflare DNS-over-HTTPS is tried first and Quad9 is the fallback. These
  providers can observe the allowlisted DNS queries sent to them.
- ISP behavior changes. If the diagnostic succeeds but the desktop client does
  not, run with `--verbose` and check whether a required hostname is absent from
  `domains.txt`.

The design findings are in [`UPSTREAM_AUDIT.md`](UPSTREAM_AUDIT.md), exact
reference revisions are in [`UPSTREAMS.lock`](UPSTREAMS.lock), and runtime trust
details are in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
