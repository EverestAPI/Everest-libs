# Everest Libraries

Provides third-party libraries used by Everest, using trusted sources such as GitHub Actions or offical downloads to obtain them.
Some libraries have patches applied to them, to account for Everest-specific needs.

## Libraries Versions

### Open-Source Libraries
These libraries are open source and are built in CI.

- SDL3 [`3.4.23-999ea7e`](https://github.com/libsdl-org/SDL/commit/999ea7e9f5a39e08c6b33f57c0a964bb01ab67b2)
- FNA3D [`26.12-86e6472`](https://github.com/FNA-XNA/FNA3D/commit/86e6472a909664747c033f94575da96fd97a6a48) with patches
- FAudio [`26.12`](https://github.com/FNA-XNA/FAudio/commit/fc207d37223bc93d8e00e0db6f679b289d08e8e3)
- Theorafile [`70fef0f`](https://github.com/FNA-XNA/Theorafile/commit/70fef0f8f38727da61039a23c7003f481f583e1c)
- Piton [`1ff7c16`](https://github.com/Popax21/Piton/tree/1ff7c16461d61d0178c69c0abed05b7f9e25d366)

### Closed-Source Libraries
These libraries are closed source and cannot be built in CI.  

- DiscordGameSDK `3.2.1` (downloaded: https://dl-game-sdk.discordapp.net/3.2.1/discord_game_sdk.zip)
