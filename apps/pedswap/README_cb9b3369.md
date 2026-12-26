# PedSwitcher

Use FruitBasket on the GTA VI phone to copy another ped's clothes, body, head or height onto Jason or Lucia.

Become a ped is off for now, since the game could save with the wrong character. The pictures above show an earlier version.

Before updating, use the old app to switch back to Jason or Lucia and reset your look. 0.1.4 and later can't undo a swap from an older version.

## Requirements

- FruitBasket 0.2.9 or newer
- GTA VI PPSA38500, version 01.002.001 (other versions are refused for now)

## Install

1. Install the latest FruitBasket.
2. Install PedSwitcher from Get Apps in FruitBasket.

Offline, or if you prefer: send install-pedswap.elf from Releases to port 9021 while FruitBasket is running. It installs PedSwitcher to the phone.

## Changing your look

Open Change my look and pick someone nearby or a name from the list. If the app can't tell which ped it created, it leaves everyone alone. Remove leftover peds can only remove a ped the app can still identify as its own.

Use Back to my own look before switching characters. Missions can change your look too. PedSwitcher leaves saving to the game. Use a disposable offline save for testing.

## Build

Needs the PS5 payload SDK and a FruitBasket checkout at v0.3.1.

CI tests the pinned SDK on pushes and pull requests. Every Monday it also tests the latest stable FruitBasket release. You can run either check from Actions.

## License

GPL-3.0
