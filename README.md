# Granular Hunger (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Granular Hunger in the game](./docs/cover.webp)

![hungry](./docs/hungry.webp)
<!-- /pictures -->

A hunger bar of 60 points instead of 20, for Minecraft `26.4.1` with
[Marrow](https://marrowmc.com), written in Blood.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Tetro48/FabricMod-GranularHunger](https://github.com/Tetro48/FabricMod-GranularHunger) (commit
> `7d5db95136258a9d2aa58425193338be5885bf48`). It is not made by, endorsed by, or affiliated with
> the upstream author or Mojang Studios. It was written new in Blood after the behaviour of the
> upstream mod.

## What changes

- Food counts three times. Each icon of the bar is six points.
- Saturation is shown as a fat outline. In the default BTW mode only food that does not fit turns
  into fat, and fat burns first only while there is more of it than food.
- Healing needs a share of the bar (40% in BTW mode), starving starts at zero food and fat.
- You cannot eat while poisoned by the hunger effect. Cake can be eaten with a full bar.
- At 18 points or less you cannot sprint.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Install

In the Marrow launcher, or `marrow add granularhunger`.

## Status

Its in-game test, [`tests/e2e/granularhunger.json`](./tests/e2e/granularhunger.json), passes in the real Minecraft 26.4.1.

Tested with the Marrow test host and a short fuzz run. That test covers eating cake with a full bar and the bar draining under the hunger effect. Healing and starving have not been tested yet, neither in the game nor by a unit test.

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream mod: CC0 1.0 ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)). The fat outline sprite and
  the setting texts are from upstream.
