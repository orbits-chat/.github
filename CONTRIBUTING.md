# Contributing to orbits

Thanks for helping. This applies to every repository in the organization unless the repository has its own guide
(the server's [CONTRIBUTING.md](https://github.com/orbits-chat/orbits/blob/main/CONTRIBUTING.md) adds how to build
and test it).

- **Bugs and ideas:** open an issue in the repository it concerns. Search first; a reproduction or a concrete use case
  helps more than anything.
- **Pull requests:** keep them focused, explain the why in the description, and include tests for behaviour you
  change. CI must pass.
- **The protocol only grows.** `orbits.v1` gains fields and messages but never changes or removes them; CI checks this
  with `buf breaking`. A change that needs to break it is a new version, discussed in an issue first.
- **Licence and CLA.** The server is AGPL-3.0-only; the protocol, examples, apps and the marketplace are Apache-2.0.
  Contributions to the server are accepted under its [CLA](https://github.com/orbits-chat/orbits/blob/main/CLA.md),
  which a bot asks you to sign on your first pull request.
- **Security issues** never go into issues or pull requests: see [SECURITY.md](SECURITY.md).

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md). Questions about it, or anything you would
rather not say in public: [orbits-admin@startupme.me](mailto:orbits-admin@startupme.me).
