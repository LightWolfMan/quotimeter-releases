# Privacy

**English** · [Português (Brasil)](PRIVACY.md)

Quotimeter runs only on your computer. It has no server of its own, ads, telemetry or data collection.

## What it reads

- **Claude:** the Claude Code sign-in (`~/.claude/.credentials.json`).
- **Codex:** the Codex sign-in (`~/.codex/auth.json`) and, when you open the Codex history, the session files, only to add up tokens. From Skydive, it reads only the times of its actions, to estimate how much time is left.
- **Grok Bot:** the sign-in kept by the Grok Bot app, decrypted in memory with your own system user's protection.
- **Muse (experimental, off until you sign in):** you sign in through a muse.ai window, opened in Edge, Chrome or Chromium with a separate profile that is deleted afterwards. Quotimeter does not see your password or read the Muse app's sign-in. It keeps only that session, encrypted for your Windows user; on Linux it is kept in the system keyring (gnome-keyring). The session gives access to your Muse account; Quotimeter uses it only to read the quota. "Sair" (Sign out), in the gear, deletes it from this computer.

Apart from that Muse session, sign-ins and tokens are never saved anywhere else. None is written to logs, and each is sent only to the service it belongs to.

## Who it talks to

| Address | Purpose |
|---|---|
| `api.anthropic.com` | Claude quota, profile and balance |
| `chatgpt.com` | Codex quota and resets |
| `auth.openai.com` | renewing an expired Codex sign-in |
| `api2.cursor.sh` | Grok Bot quota |
| `muse.ai` | Muse quota, only after you sign in |
| `support.claude.com` and `learn.chatgpt.com` | public promotion and news pages, with no account data |

These are unofficial addresses and may change without notice. The quota of a service you turn off in the gear is no longer queried.

Once a day, or when you click "Procurar atualização" (Check for updates), it also asks `github.com` for the latest Quotimeter version, without sending any of your data (as with any visit, GitHub sees the IP address). An update is downloaded only if you click, and installed only if its signature checks out. To turn this off: gear > "Avisar de versão nova" (New version notice).

## What it changes

- **Codex sign-in:** when it expires, it is renewed and written back to `auth.json`, as Codex itself does.
- **Entrar (Sign in) button:** only when you click it, opens the official sign-in (`claude auth login`, `codex login` or the app) and waits for the sign-in file to change. Quotimeter never sees the password.
- **Claude sign-in:** when it expires, Quotimeter runs `claude update`, which renews it. This may install a newer version of Claude Code.
- **Codex reset:** used only after your own click in the panel.

## What it keeps on your computer

- Preferences, percentage history and token totals (numbers only), in `%LOCALAPPDATA%\UsageMonitorForAI`, `%LOCALAPPDATA%\CodexUsage` and `%LOCALAPPDATA%\UsageMonitorForClaude`. These folders remain after uninstalling; you can delete them. The Muse session is the exception: uninstalling deletes it.
- A scheduled task to start with Windows, if you leave that option on, and the name and icon used in notifications, in your user's registry.

On Linux, all of this is in `~/.local/share/quotimeter`, and automatic start, if you turn it on, is a file in `~/.config/autostart`. `instalar.sh` deletes the Muse session when uninstalling; with `pacman`, use "Sair" in the gear first.

## Contact

[Open an issue](https://github.com/LightWolfMan/quotimeter-releases/issues). Do not paste tokens or sign-in files.
