# Win-CodexBar v0.41.0 — Windows Build

Windows-System-Tray-App für die Nutzungsanzeige von KI-Coding-Tools (Codex, Claude, Copilot, OpenRouter, Cursor, Gemini und 50 weitere Provider). Port von [steipete/CodexBar](https://github.com/steipete/CodexBar) auf Rust + Tauri.

## Downloads

| Datei | Beschreibung |
|---|---|
| `CodexBar-0.41.0-Setup.exe` | Installer (installiert WebView2 + VC++ Runtime bei Bedarf, Startmenü-Shortcut) |
| `codexbar-desktop-tauri.exe` | Portable Desktop-App (kein Installer nötig) |
| `codexbar-cli.exe` | Konsolen-CLI (z. B. `codexbar-cli usage -p codex`) |
| `checksums.sha256` | SHA-256-Prüfsummen der Binaries |

## Erste Schritte

1. `CodexBar-0.41.0-Setup.exe` ausführen (oder die portable `.exe` starten).
2. Tray-Icon anklicken, um das Nutzungs-Panel zu öffnen.
3. **Settings → Providers** öffnen und die gewünschten Provider aktivieren.
4. Passende Anmeldedaten hinzufügen: OAuth/Device-Login, API-Key, Browser-Cookies oder lokaler CLI-Login.

Für Codex: zuerst die Codex-CLI installieren und einloggen. Für Claude: Browser-Cookies/Session-Key werden bevorzugt.

## CLI-Beispiele

```bash
codexbar-cli --help
codexbar-cli usage -p claude
codexbar-cli usage -p all
codexbar-cli cost -p codex
codexbar-cli diagnose --pretty
```

## SHA-256 Prüfsummen

```
732800365f8a54e1c1f1cbde7adb8d326d03570ade5db28474f85d622b55f9cb  codexbar-desktop-tauri.exe
d741708f0e4116e2535f87b1117e7160c88f637888f2ff1336ee8a0d5319c918  codexbar-cli.exe
c8eb7ed726a6f8a1a3c1cf634311e5a1329d2bb20cfc324991e28594a96362e3  CodexBar-0.41.0-Setup.exe
```

## Build-Informationen

- Upstream: `Finesssee/Win-CodexBar` (Commit `4b613cc`)
- Toolchain: Rust 1.96.1 (x86_64-pc-windows-msvc), MSVC Build Tools, Node.js 20+ / pnpm
- Quellcode: siehe Branch `main` dieses Repos

## Datenschutz

Daten werden lokal gelesen (bekannte Pfade oder konfigurierte Provider-APIs). Cookies nur opt-in. Kein separater Backend-Service, keine Telemetrie.
