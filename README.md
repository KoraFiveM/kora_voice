> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# kora_voice

First-party voice for Kora: proximity modes, server-authoritative radio channels, phone calls, submixes and wall muffling.

Full documentation: see [.workspace/docs/](.workspace/docs/index.md).

## Install

1. Install with the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe), or copy this folder into your `resources` directory.
2. Make sure its dependencies start first: `kora_lib`, `kora_core`.
3. Add `ensure kora_voice` to your `server.cfg`.

## Configuration

Settings live in `config.lua`. Debug output is off by default.
