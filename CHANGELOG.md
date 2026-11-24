# Changelog

Each section is a version of the mod, the `version` in `mod.json`. The release workflow copies the
section of a tagged version into the release notes.

## 1.0.2

Needs loader 2.35.0.

- The mod no longer calls `rq.shop.install()`, deprecated in loader 2.70.0: the first call that needs the
  game's patch places it, and raises its error there when it cannot. No change in the game.

## 1.0.1

- The code names the game's characters, skills, items and states with `rq.ids` instead of
  numbers. Needs loader 1.15.0. No change in the game.

## 1.0.0

First version.

- Frostbuy always stocks Skill Again (item 306) after its restock.
- An error when the patch cannot be placed points at `logs/rqmod.log`.
