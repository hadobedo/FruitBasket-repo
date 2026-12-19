A package manager for the iFruit phone in GTA VI. Think Cydia, but on your in-game phone.

Install, update and remove apps and payloads from the phone. Needs a jailbroken PS5.

## Install

1. Send FruitBasket.elf from Releases before starting the game. You'll get a "FruitBasket is ready" notification.
2. Start GTA VI (01.002.001) and open the phone. FruitBasket should appear on the home screen!
3. Not there? Close and reopen the phone a few times. Still missing? Open an issue with /data/fruitbasket/phoned/phoned.log (FTP).

Browse apps in the Apps tab. Updates, FruitBasket's own included, show up in Installed.

You can install more than 8 apps! Up to 8 run at once, including FruitBasket. If an app says Waiting, go to Installed, pick a running app and press Stop. Its settings stay, and its icon stays on the home screen while there's room for it: opening it there starts it again, as Start in Installed does.

Using LeonidaLoader? If GTA VI won't start again after you close it, that comes from LeonidaLoader and ps5debug, not FruitBasket. Restarting the console clears it.

## Apps

- ps5-mvfg (fork): my fork of Sword_PDF's ps5-mvfg frame generation, with a phone menu. Works alongside ViceTuner, VI-Patch and GTA6-FM. I will switch it to Sword's version once my changes are merged.
- FruityMusic: play Jellyfin, Plex or local music on the in-game radio.
- PedSwitcher: copy another ped's look onto Jason or Lucia.
- Gully Bird: flap a gull through the towers with Cross.
- T3 Code lets you chat, review pull requests and check usage from the phone.
- Hello World shares a counter between C and React Native.

My apps are in FruitBasket-repo. Want your app or menu in it? PLEASE open a PR!!! To add other repos, put their URLs in /data/fruitbasket/sources.txt, one per line.

## Make your own apps

Start with the FruitBasket SDK.

- Build your first app in C. Try Starter on your PC with make test APP=starter. You only need Make, Python 3 with NumPy and Pillow, and a C compiler.
- Build a React Native app with RN Notes. You’ll need a separate toolchain.
- Use both in one app. Hello World shares a tap counter between C and React Native. Build it with HYBRID=1 on this branch.

For the full build, install the PS5 payload SDK and NASM too. Run make release for FruitBasket and the bundled installers. See the store to host your own repo.

## Publish your app

Run make release in your app's folder and attach build/install-.elf to a GitHub release. That one file installs offline, and the store reads your app from it too. Then PR a line into mirrors.json in FruitBasket-repo:

That's it: the store page's description comes from your README, What's New from your release notes, and there's a README page too. Details, and payloads without a phone app, in docs/store.md.

## Credits

- saurik's Cydia, the inspiration
- Sword_PDF for ps5-mvfg
- Bentley734 for fixes (#1, #2, #4), live pages with DualSense input (#9), and Digamma in the store plus the idea for keeping Circle in apps (#11), and the LeonidaLoader fix (#10)
- rigid94 for the save-load crash fix (#14), the home icon hang fix (#13), stopped apps keeping their icons (#18), toast popups at the TV (#16), the car-radio crash fix (#19) and the logo flash fix (#17)
- Simple Icons (CC0), PS5 payload SDK
- The SDK uses React Native, Hermes, Yoga and Mbed TLS
- Made by Nick's Works (me!)

GPL-3.0 (LICENSE).

Not affiliated with Rockstar Games, Take-Two or Sony. GTA and iFruit are trademarks of Take-Two Interactive.
