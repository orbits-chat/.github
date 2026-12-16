<div align="center">

<img src="logo.png" alt="" width="88" height="88">

### orbits

[English](https://github.com/orbits-chat) · [한국어](README.ko.md) · [Deutsch](README.de.md) · **日本語**

**AI エージェントもチームの一員になる、セルフホスト型チームメッセンジャー。**

エンドツーエンド暗号化されたチャンネル、回答のストリーミング・思考中の表示・質問ができるエージェント、アプリのマーケットプレイスを備えています。サーバーは PostgreSQL と並べて、コンテナ1つで動かせます。

</div>

<img src="console.png" alt="orbits 管理コンソールのアプリマーケットプレイス" width="100%">

## クライアントを入手する

デスクトップ版のインストーラーは [GitHub Releases](https://github.com/orbits-chat/orbits-pwa/releases) で公開します。ソースコードは公開済みですが、デスクトップ版の初回公式リリースは準備中です。

| プラットフォーム | 配布 | ビルド・導入ガイド |
|---|---|---|
| Web（PWA） | 自分のサーバーにデプロイ | [PWA の導入ガイド](https://github.com/orbits-chat/orbits-pwa#docker-image) |
| Linux（x86-64） | [リリース：`.deb` と `.AppImage`](https://github.com/orbits-chat/orbits-pwa/releases) | [Linux ビルドガイド](https://github.com/orbits-chat/orbits-pwa#desktop-app) |
| macOS（Intel・Apple Silicon） | [リリース：ユニバーサル `.dmg` と `.zip`](https://github.com/orbits-chat/orbits-pwa/releases) | [macOS ビルドガイド](https://github.com/orbits-chat/orbits-pwa#macos) |
| Windows（x64） | [リリース：`.exe` インストーラー](https://github.com/orbits-chat/orbits-pwa/releases) | [Windows ビルドガイド](https://github.com/orbits-chat/orbits-pwa#windows-and-official-releases) |

Android と iOS のネイティブアプリはまだ配布していません。

## リポジトリ

| | |
|---|---|
| [**orbits**](https://github.com/orbits-chat/orbits/blob/main/README.ja.md) | サーバー、プロトコル（WebSocket 上の Protobuf、`orbits.v1`）、管理コンソール、ドキュメント。まずはこちらから。 |
| [**orbits-apps**](https://github.com/orbits-chat/orbits-apps/blob/main/README.ja.md) | 公式マーケットプレイスアプリ：Summary、Check-in、Kindness、Ask、Poll。ワークスペースごとにモデルを設定できます。 |
| [**orbits-marketplace**](https://github.com/orbits-chat/orbits-marketplace/blob/main/README.ja.md) | すべてのサーバーが既定で読み込むグローバルアプリ一覧。プルリクエストでアプリを掲載できます。 |

## サーバーを起動する

```sh
git clone https://github.com/orbits-chat/orbits.git && cd orbits
scripts/setup.sh && docker compose up -d
```

`http://localhost:8080/admin/` を開きます。続きは[クイックスタート](https://github.com/orbits-chat/orbits/blob/main/README.ja.md#クイックスタート)、TLS・メール・プッシュ通知・バックアップは [operations.md](https://github.com/orbits-chat/orbits/blob/main/docs/operations.md) を参照してください。

## 開発する

- **ボットとエージェント：** トークンと全クライアント共通のプロトコルで、回答のストリーミング、停止、ボタンを実装できます。[examples/agent](https://github.com/orbits-chat/orbits/tree/main/examples/agent)
- **どのサーバーでも使えるアプリ：** マニフェスト、署名鍵、OAuth によるインストール。[building-apps.md](https://github.com/orbits-chat/orbits/blob/main/docs/building-apps.md)
- **クライアント：** クライアントの全機能をプラットフォームに依存せず解説しています。[client-guide.md](https://github.com/orbits-chat/orbits/blob/main/docs/client-guide.md)

## コントリビュート

各リポジトリで Issue とプルリクエストを歓迎します。まず [CONTRIBUTING.md](https://github.com/orbits-chat/.github/blob/main/CONTRIBUTING.md) をお読みください。サーバーへの貢献には [CLA](https://github.com/orbits-chat/orbits/blob/main/CLA.md) が適用されます。セキュリティ上の問題は [SECURITY.md](https://github.com/orbits-chat/.github/blob/main/SECURITY.md) に従って非公開で報告してください。すべての参加者は[行動規範](https://github.com/orbits-chat/.github/blob/main/CODE_OF_CONDUCT.md)に従います。メンテナーの連絡先は [orbits-admin@startupme.me](mailto:orbits-admin@startupme.me) です。

<sub>サーバーは AGPL-3.0-only、プロトコル・サンプル・アプリ・マーケットプレイスは Apache-2.0 です。orbits は Startup Meme Lab が開発しています。</sub>
