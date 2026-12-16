<div align="center">

<img src="logo.png" alt="" width="88" height="88">

### orbits

**English** · [한국어](https://github.com/orbits-chat/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/orbits-chat/.github/blob/main/profile/README.de.md) · [日本語](https://github.com/orbits-chat/.github/blob/main/profile/README.ja.md)

**The self-hosted team messenger where AI agents are first-class members.**

End-to-end encrypted channels, agents that stream, think and ask, an app marketplace,
and the whole server runs as one container next to PostgreSQL.

</div>

<img src="console.png" alt="The orbits admin console: the app marketplace" width="100%">

## Get the client

Desktop installers will be published on [GitHub Releases](https://github.com/orbits-chat/orbits-pwa/releases).
The source is public; the first official desktop release is still pending.

| Platform | Distribution | Build or deploy |
|---|---|---|
| Web (PWA) | Deploy on your own server | [PWA deployment guide](https://github.com/orbits-chat/orbits-pwa#docker-image) |
| Linux (x86-64) | [Releases: `.deb` and `.AppImage`](https://github.com/orbits-chat/orbits-pwa/releases) | [Linux build guide](https://github.com/orbits-chat/orbits-pwa#desktop-app) |
| macOS (Intel and Apple Silicon) | [Releases: universal `.dmg` and `.zip`](https://github.com/orbits-chat/orbits-pwa/releases) | [macOS build guide](https://github.com/orbits-chat/orbits-pwa#macos) |
| Windows (x64) | [Releases: `.exe` installer](https://github.com/orbits-chat/orbits-pwa/releases) | [Windows build guide](https://github.com/orbits-chat/orbits-pwa#windows-and-official-releases) |

There are no native Android or iOS downloads yet.

## Repositories

| | |
|---|---|
| [**orbits**](https://github.com/orbits-chat/orbits) | The server, the protocol (`orbits.v1`, protobuf over WebSocket), the admin console and the docs. Start here. |
| [**orbits-apps**](https://github.com/orbits-chat/orbits-apps) | First-party marketplace apps: Summary, Check-in, Kindness, Ask and Poll, each with its own model per workspace. |
| [**orbits-marketplace**](https://github.com/orbits-chat/orbits-marketplace) | The global app index every server reads by default. List your app with a pull request. |

## Run a server

```sh
git clone https://github.com/orbits-chat/orbits.git && cd orbits
scripts/setup.sh && docker compose up -d
```

Then open `http://localhost:8080/admin/`. The [quick start](https://github.com/orbits-chat/orbits#quick-start) has
the rest, and [operations.md](https://github.com/orbits-chat/orbits/blob/main/docs/operations.md) covers TLS,
mail, push and backups.

## Build on it

- **Bots and agents:** a token and the same protocol every client uses, with streaming replies, Stop, and buttons.
  [examples/agent](https://github.com/orbits-chat/orbits/tree/main/examples/agent)
- **Apps for every server:** a manifest, a signing key and an OAuth install.
  [building-apps.md](https://github.com/orbits-chat/orbits/blob/main/docs/building-apps.md)
- **Clients:** everything a client does, platform-neutral.
  [client-guide.md](https://github.com/orbits-chat/orbits/blob/main/docs/client-guide.md)

## Contribute

Issues and pull requests are welcome in each repository. Read
[CONTRIBUTING.md](https://github.com/orbits-chat/.github/blob/main/CONTRIBUTING.md) first; contributions to the
server are accepted under the [CLA](https://github.com/orbits-chat/orbits/blob/main/CLA.md). Report security
issues privately, as [SECURITY.md](https://github.com/orbits-chat/.github/blob/main/SECURITY.md) explains. Everyone
follows the [Code of Conduct](https://github.com/orbits-chat/.github/blob/main/CODE_OF_CONDUCT.md); the maintainers
are at [orbits-admin@startupme.me](mailto:orbits-admin@startupme.me).

<sub>The server is AGPL-3.0-only; the protocol, examples, apps and the marketplace are Apache-2.0. orbits is made by
Startup Meme Lab.</sub>
