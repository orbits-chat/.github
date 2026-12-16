<div align="center">

<img src="logo.png" alt="" width="88" height="88">

### orbits

[English](https://github.com/orbits-chat) · **한국어** · [Deutsch](README.de.md) · [日本語](README.ja.md)

**AI 에이전트도 팀원으로 참여하는 자체 호스팅 팀 메신저.**

종단 간 암호화 채널, 답변을 스트리밍하고 생각 중임을 알리며 질문을 건네는 에이전트, 앱 마켓플레이스를 제공합니다. 서버는 PostgreSQL과 함께 컨테이너 하나로 실행됩니다.

</div>

<img src="console.png" alt="orbits 관리자 콘솔의 앱 마켓플레이스" width="100%">

## 클라이언트 자료실

데스크톱 설치 파일은 [GitHub Releases](https://github.com/orbits-chat/orbits-pwa/releases)에 올라옵니다. 소스는 공개되어 있으며, 첫 공식 데스크톱 릴리스는 아직 준비 중입니다.

| 플랫폼 | 배포 | 빌드·설치 안내 |
|---|---|---|
| 웹 (PWA) | 자체 서버에 배포 | [PWA 배포 가이드](https://github.com/orbits-chat/orbits-pwa#docker-image) |
| Linux (x86-64) | [릴리스: `.deb`, `.AppImage`](https://github.com/orbits-chat/orbits-pwa/releases) | [Linux 빌드 가이드](https://github.com/orbits-chat/orbits-pwa#desktop-app) |
| macOS (Intel 및 Apple Silicon) | [릴리스: 유니버설 `.dmg`, `.zip`](https://github.com/orbits-chat/orbits-pwa/releases) | [macOS 빌드 가이드](https://github.com/orbits-chat/orbits-pwa#macos) |
| Windows (x64) | [릴리스: `.exe` 설치 파일](https://github.com/orbits-chat/orbits-pwa/releases) | [Windows 빌드 가이드](https://github.com/orbits-chat/orbits-pwa#windows-and-official-releases) |

Android와 iOS 네이티브 앱은 아직 배포되지 않았습니다.

## 저장소

| | |
|---|---|
| [**orbits**](https://github.com/orbits-chat/orbits/blob/main/README.ko.md) | 서버, 프로토콜(`orbits.v1`, WebSocket을 통한 protobuf), 관리자 콘솔, 문서. 여기서 시작하세요. |
| [**orbits-apps**](https://github.com/orbits-chat/orbits-apps/blob/main/README.ko.md) | 공식 마켓플레이스 앱: Summary, Check-in, Kindness, Ask, Poll. 워크스페이스별로 모델을 설정할 수 있습니다. |
| [**orbits-marketplace**](https://github.com/orbits-chat/orbits-marketplace/blob/main/README.ko.md) | 모든 서버가 기본으로 읽는 글로벌 앱 목록. 풀 리퀘스트로 앱을 등록할 수 있습니다. |

## 서버 실행

```sh
git clone https://github.com/orbits-chat/orbits.git && cd orbits
scripts/setup.sh && docker compose up -d
```

`http://localhost:8080/admin/`을 여세요. 나머지 절차는 [빠른 시작](https://github.com/orbits-chat/orbits/blob/main/README.ko.md#빠른-시작), TLS·메일·푸시·백업은 [operations.md](https://github.com/orbits-chat/orbits/blob/main/docs/operations.md)를 참고하세요.

## 개발하기

- **봇과 에이전트:** 토큰과 모든 클라이언트가 사용하는 공통 프로토콜로 스트리밍 답변, 중지, 버튼을 구현합니다. [examples/agent](https://github.com/orbits-chat/orbits/tree/main/examples/agent)
- **모든 서버에서 설치할 수 있는 앱:** 매니페스트, 서명 키, OAuth 설치로 구성됩니다. [building-apps.md](https://github.com/orbits-chat/orbits/blob/main/docs/building-apps.md)
- **클라이언트:** 플랫폼에 관계없이 구현할 수 있도록 클라이언트의 동작을 설명합니다. [client-guide.md](https://github.com/orbits-chat/orbits/blob/main/docs/client-guide.md)

## 기여하기

각 저장소에서 이슈와 풀 리퀘스트를 환영합니다. 먼저 [CONTRIBUTING.md](https://github.com/orbits-chat/.github/blob/main/CONTRIBUTING.md)를 읽어 주세요. 서버 기여에는 [CLA](https://github.com/orbits-chat/orbits/blob/main/CLA.md)가 적용됩니다. 보안 문제는 [SECURITY.md](https://github.com/orbits-chat/.github/blob/main/SECURITY.md)에 따라 비공개로 신고해 주세요. 모든 참여자는 [행동 강령](https://github.com/orbits-chat/.github/blob/main/CODE_OF_CONDUCT.md)을 따릅니다. 관리자 연락처: [orbits-admin@startupme.me](mailto:orbits-admin@startupme.me).

<sub>서버는 AGPL-3.0-only, 프로토콜·예제·앱·마켓플레이스는 Apache-2.0입니다. orbits는 Startup Meme Lab이 만듭니다.</sub>
