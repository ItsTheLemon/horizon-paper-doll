# Paper Doll for Horizon

A small live model of your player on the HUD while you sprint, swim, crawl, crouch, fly or glide.

This is an unofficial port of the Fabric mod **[Paper Doll](https://modrinth.com/mod/paper-doll)** by **Fuzss** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-paper-doll/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/paper-doll> |
| Source code | <https://github.com/Fuzss/paperdoll> |

![Gliding over a forest by day](screenshots/day.jpg)

## What it does

- **A live doll of your player** in the corner, with your skin, armor and held items, moving as you move.
- **Shows when it matters.** Sprinting, swimming, crawling, crouching, creative flight and elytra gliding turn it on. Riding, spin attacks and item use can be switched on too.
- **The head follows your view**, sideways, up and down, or both.
- **Place it anywhere.** Nine anchor points, offsets, size, transparency, and how long it stays.
- **The original's config file.** `paperdoll-client.toml` has the same keys and defaults, so your Fabric file works.

## How to use it

Open **Options > Mods > Paper Doll > Config**. To keep the doll on screen all the time, set *Display Time* to 0.

## Screenshots

All taken in game with this port.

| ![The same flight at sunrise](screenshots/glide.jpg) |
| --- |
| The same flight at sunrise |
| ![Creative flight](screenshots/fly.jpg) |
| Creative flight |
| ![Crouching](screenshots/crouch.jpg) |
| Crouching |
| ![The settings screen](screenshots/config.jpg) |
| The settings screen |

## Good to know

- Transparency below 100% may blend a little differently from the original.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `paperdoll-26.3.0-horizon.2.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-paper-doll/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-paper-doll`

## Credits and licence

- **Paper Doll** by Fuzss, MPL-2.0. 
- **Puzzles Lib and Forge Config API Port** by Fuzss ([MPL-2.0](https://github.com/Fuzss/puzzleslib)), ported along with it.
- **Cloth Config** by shedaniel ([LGPL-3.0](https://github.com/shedaniel/cloth-config)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MPL-2.0**, the original's licence: [LICENSE.md](LICENSE.md). Bundled libraries keep their own: [LICENSE-cloth](LICENSE-cloth), [LICENSE-configscreen](LICENSE-configscreen), [LICENSE-forge](LICENSE-forge), [LICENSE-night-config](LICENSE-night-config). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
