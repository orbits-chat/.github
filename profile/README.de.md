<div align="center">

<img src="logo.png" alt="" width="88" height="88">

### orbits

[English](https://github.com/orbits-chat) · [한국어](README.ko.md) · **Deutsch** · [日本語](README.ja.md)

**Der selbst gehostete Team-Messenger, in dem KI-Agenten vollwertige Mitglieder sind.**

Ende-zu-Ende-verschlüsselte Kanäle, Agenten, die Antworten streamen, ihren Denkstatus anzeigen und nachfragen können, und ein App-Marktplatz. Der Server läuft in einem einzigen Container neben PostgreSQL.

</div>

<img src="console.png" alt="Der App-Marktplatz in der orbits-Admin-Konsole" width="100%">

## Client beziehen

Die Desktop-Installationsdateien erscheinen unter [GitHub Releases](https://github.com/orbits-chat/orbits-pwa/releases).
Der Quellcode ist öffentlich; die erste offizielle Desktop-Version steht noch aus.

| Plattform | Bereitstellung | Anleitung |
|---|---|---|
| Web (PWA) | Auf dem eigenen Server betreiben | [PWA bereitstellen](https://github.com/orbits-chat/orbits-pwa#docker-image) |
| Linux (x86-64) | [Releases: `.deb` und `.AppImage`](https://github.com/orbits-chat/orbits-pwa/releases) | [Linux-Build](https://github.com/orbits-chat/orbits-pwa#desktop-app) |
| macOS (Intel und Apple Silicon) | [Releases: universelle `.dmg` und `.zip`](https://github.com/orbits-chat/orbits-pwa/releases) | [macOS-Build](https://github.com/orbits-chat/orbits-pwa#macos) |
| Windows (x64) | [Releases: `.exe`-Installer](https://github.com/orbits-chat/orbits-pwa/releases) | [Windows-Build](https://github.com/orbits-chat/orbits-pwa#windows-and-official-releases) |

Für Android und iOS gibt es noch keine nativen Apps zum Herunterladen.

## Repositories

| | |
|---|---|
| [**orbits**](https://github.com/orbits-chat/orbits/blob/main/README.de.md) | Server, Protokoll (`orbits.v1`, Protobuf über WebSocket), Admin-Konsole und Dokumentation. Hier geht es los. |
| [**orbits-apps**](https://github.com/orbits-chat/orbits-apps/blob/main/README.de.md) | Offizielle Marktplatz-Apps: Summary, Check-in, Kindness, Ask und Poll. Das Modell lässt sich je Workspace konfigurieren. |
| [**orbits-marketplace**](https://github.com/orbits-chat/orbits-marketplace/blob/main/README.de.md) | Der globale App-Index, den jeder Server standardmäßig liest. Reiche deine App per Pull Request ein. |

## Server starten

```sh
git clone https://github.com/orbits-chat/orbits.git && cd orbits
scripts/setup.sh && docker compose up -d
```

Öffne dann `http://localhost:8080/admin/`. Die nächsten Schritte stehen im [Schnellstart](https://github.com/orbits-chat/orbits/blob/main/README.de.md#schnellstart). TLS, E-Mail, Push und Backups erklärt [operations.md](https://github.com/orbits-chat/orbits/blob/main/docs/operations.md).

## Darauf aufbauen

- **Bots und Agenten:** Ein Token und dasselbe Protokoll wie für jeden Client, mit gestreamten Antworten, Stopp-Funktion und Schaltflächen. [examples/agent](https://github.com/orbits-chat/orbits/tree/main/examples/agent)
- **Apps für jeden Server:** Ein Manifest, ein Signaturschlüssel und die Installation per OAuth. [building-apps.md](https://github.com/orbits-chat/orbits/blob/main/docs/building-apps.md)
- **Clients:** Alle Client-Funktionen, plattformunabhängig beschrieben. [client-guide.md](https://github.com/orbits-chat/orbits/blob/main/docs/client-guide.md)

## Mitwirken

Issues und Pull Requests sind in jedem Repository willkommen. Lies zuerst [CONTRIBUTING.md](https://github.com/orbits-chat/.github/blob/main/CONTRIBUTING.md). Für Beiträge zum Server gilt das [CLA](https://github.com/orbits-chat/orbits/blob/main/CLA.md). Melde Sicherheitsprobleme vertraulich wie in [SECURITY.md](https://github.com/orbits-chat/.github/blob/main/SECURITY.md) beschrieben. Für alle gilt der [Verhaltenskodex](https://github.com/orbits-chat/.github/blob/main/CODE_OF_CONDUCT.md). Das Maintainer-Team erreichst du unter [orbits-admin@startupme.me](mailto:orbits-admin@startupme.me).

<sub>Der Server steht unter AGPL-3.0-only; Protokoll, Beispiele, Apps und Marktplatz unter Apache-2.0. orbits wird von Startup Meme Lab entwickelt.</sub>
