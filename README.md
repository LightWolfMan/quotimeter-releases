<div align="center">

# Quotimeter

**See how much of your AI quota is gone, and whether it will last until the reset.**<br>
Claude, Codex, Grok Bot and Muse in a single tray panel.

**English** · [Português (Brasil)](README.pt-BR.md)

[![Latest release](https://img.shields.io/github/v/release/LightWolfMan/quotimeter-releases?style=flat-square&label=release&color=0078d4)](https://github.com/LightWolfMan/quotimeter-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/LightWolfMan/quotimeter-releases/total?style=flat-square&color=2f9e6a)](https://github.com/LightWolfMan/quotimeter-releases/releases)
![Windows 10 1809+ and 11](https://img.shields.io/badge/Windows-10%201809%2B%20%7C%2011-0078d4?style=flat-square)
![Arch Linux with XFCE on X11](https://img.shields.io/badge/Arch%20Linux-XFCE%20%2B%20X11-1793d1?style=flat-square)

<img src="imagens/painel-escuro.png" width="320" alt="Quotimeter panel in the dark theme"> &nbsp; <img src="imagens/grafico.png" width="320" alt="Usage history chart with a dashed forecast">

<sub>Screenshots use sample data. The interface is mostly in Brazilian Portuguese for now.</sub>

</div>

## Contents

- [Features](#features)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Icon colors](#icon-colors)
- [Privacy](#privacy)
- [Support](#support)
- [Credits and licenses](#credits-and-licenses)

## Features

- **Quotas and forecast:** shows usage for each service, a forecast based on your recent pace once 10% is used, and a suggested pause when the quota may run out early.
- **History chart:** 5-hour (on plans that have that limit) and 7-day views aligned with your quota session. Turn on the 24-hour and 30-day views in the settings; the 24-hour view scrolls through the whole week.
- **Codex resets:** shows saved resets, when they expire and the best time to use them. You can use one from the panel, always after your own click.
- **Promotions:** lets you know when a double-usage promotion is on.
- **Built-in updates:** when a new version is out, the panel footer offers it. It shows what changes first; then one click downloads it, checks its signature and installs it. The history of every version is in the panel too.
- **Themes:** light, dark or following the system.
- **Muse:** weekly quota for Meta's assistant. Extra tokens you buy get their own bar. It stays off until you sign in. Meta offers no official way to read it, so it may stop working if the site changes.

## Installation

### Windows

1. Download **[Quotimeter-Setup.exe](https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Setup.exe)**. This link always points to the latest version.
2. Run it. Administrator rights are not required.
3. Click the icon next to the clock to open the panel.

From 2.3.0 on, update from the panel: click **Atualizar para…** (Update to…) in the footer. On older versions, run the new installer over the current one. Your settings are kept either way.

> [!NOTE]
> Windows may show a blue "Windows protected your PC" screen because the installer is not digitally signed. Choose **More info → Run anyway**. Each [release page](https://github.com/LightWolfMan/quotimeter-releases/releases/latest) lists the SHA256 so you can check the file.

### Arch Linux

With `paru`:

```sh
curl -L https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Arch.tar.gz | tar xz && paru -Bi quotimeter
```

Or with the assistant, which installs, updates, repairs and uninstalls. It falls back to `makepkg` when `paru` and `yay` are missing:

```sh
curl -L https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Arch.tar.gz | tar xz && ./quotimeter/instalar.sh
```

Then open **Quotimeter** from the applications menu. From 2.3.0 on, update from the panel footer: it opens the assistant in a terminal, where `pacman` asks for your password. On older versions, run the same command again.

> [!IMPORTANT]
> Linux support is new. It was tested on XFCE with X11 in a virtual display, not yet with real Claude, Codex and Grok Bot accounts. Other desktops with a system tray may work but are untested.

## Getting started

Quotimeter uses the sign-in that Claude Code, Codex or Grok Bot already keeps on your computer, so sign in to those apps first. It never asks for a password. When a sign-in expires, the card shows an **Entrar** (Sign in) button that opens the official sign-in.

Muse is the exception: open the gear, choose **Muse → Entrar** (Sign in) and sign in through a muse.ai window. On Linux this needs `chromium` and `gnome-keyring`.

## Icon colors

| Color | Meaning |
|---|---|
| 🟢 Green | On pace, or will last until the reset |
| 🟡 Gold to 🟠 orange | May run out early; the more orange, the closer to red |
| 🔴 Red | At this pace, it runs out before the reset |

## Privacy

Quotimeter has no server of its own and collects no data. It talks directly to each service, using the sign-in stored on your computer. Services you turn off are not queried. See [PRIVACY.en.md](PRIVACY.en.md) for the details.

> [!WARNING]
> Quotas are read from **unofficial** endpoints, which may change or stop working without notice.

## Support

Found a problem or have a suggestion? [Open an issue](https://github.com/LightWolfMan/quotimeter-releases/issues). Never paste tokens or sign-in files.

This repository hosts the installers only; Quotimeter's source code is private.

## Credits and licenses

- Based on [Usage Monitor for Claude](https://github.com/jens-duttke/usage-monitor-for-claude) by Jens Duttke (MIT).
- Grok Bot reading from [AI Status](https://github.com/gelzinn/ai-status) (MIT).
- Muse reading based on [CodexBar](https://github.com/steipete/CodexBar) (MIT) and [BrimDeck](https://github.com/MoFeng2223/BrimDeck) (Apache-2.0).

Licenses for everything shipped in the installers are in [licencas](licencas).

This is an independent project, **not affiliated with Anthropic, OpenAI, xAI or Meta**. All names belong to their owners.
