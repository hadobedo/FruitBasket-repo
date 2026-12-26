# FruitBasket-repo

The default source for [FruitBasket](https://github.com/hadobedo/FruitBasket), the package manager for the GTA VI phone
(PS5). FruitBasket reads it straight from `https://github.com/hadobedo/FruitBasket-repo`.

| file | what |
| --- | --- |
| `Release` | the source's name |
| `Packages` | one stanza per package: name, version, description, what's new, depends, file, size, SHA256 |
| `apps/<slug>/<slug>_<version>_<sha8>.elf` | the package: an app, a payload, or FruitBasket system (`phoned`) |
| `apps/<slug>/icon.bc7` | its icon (optional) |
| `apps/<slug>/README_<sha8>.md` | its README page: a cleaned-up copy of its README (optional) |

Don't edit these by hand: `make repo` in FruitBasket and this repo's update workflow write them. The list of apps
the workflow picks up is [`mirrors.json`](mirrors.json).

## Add your package here

Packages here must be free software: source public under an OSI-approved license, built from that source.

1. Make the app with the [FruitBasket SDK](https://github.com/hadobedo/FruitBasket#publish-your-app).
2. Run `make release` and attach just `build/install-<APP>.elf` to a GitHub release. Payloads attach their ELF.
3. Open a PR here that adds one line for it to [`mirrors.json`](mirrors.json), like
   `{"slug": "myapp", "github": "you/MyApp", "install": "install-myapp.elf"}`.
   `slug` is your app's slug. Say in the PR where the source and license are.

Once it's listed, each new release should usually show up here within about an hour. The app's page in FruitBasket fills itself
in: its description from the start of your README, What's New from your release notes, and a README page. See
[the store docs](https://github.com/hadobedo/FruitBasket/blob/main/docs/store.md) for what comes from where.

Payloads without a phone app work the same way: started at boot, with the game or at install. Give yours a
single-instance check and say how to see it (`running`), so FruitBasket never sends it twice.

## Host your own repo

```sh
git clone https://github.com/hadobedo/FruitBasket && cd FruitBasket
make repo REPO=../my-repo        # your apps (apps/<name>), plus the mirrors in ../my-repo/mirrors.json if it has one
```

Push `my-repo` to a public GitHub repo, then add its page, `https://github.com/<you>/<repo>`, to
`/data/fruitbasket/sources.txt` on the console (one URL per line). FruitBasket reads the files of its default branch
(`https://github.com/<you>/<repo>/tree/<branch>` for another). Any HTTPS or HTTP server works too.

Run `make repo` again for each new version: it adds the new ELF, keeps the one before (for lists fetched earlier),
and updates `Packages`. Players see the update in Installed.

## Source

Every ELF here is built from public source. Each release's source is tagged in its repo.

| package | source | license |
| --- | --- | --- |
| `phoned`, `fruitbasket`, `hello`, `fgng` | [FruitBasket](https://github.com/hadobedo/FruitBasket) | GPL-3.0 |
| `fruityfish`, `fruityfish_radio` | [FruityMusic](https://github.com/hadobedo/FruityMusic) | GPL-3.0 |
| `pedswap` | [PedSwitcher](https://github.com/hadobedo/PedSwitcher) | GPL-3.0 |
| `gullybird` | [Gully Bird](https://github.com/hadobedo/GullyBird) | GPL-3.0 |
| `digamma` | [Digamma](https://github.com/Bentley734/Digamma) by Bentley734 | GPL-3.0 |
| `digammarn` | [Digamma RN](https://github.com/Bentley734/Digamma-RN) by Bentley734 | GPL-3.0 |
| `sixify` | [Sixify](https://github.com/Bentley734/Sixify) by Bentley734 | GPL-3.0 |
| `plexvideo` | [Netsix](https://github.com/Bentley734/Netsix) by Bentley734 | GPL-3.0 |
| `fruitcord` | [Fruitcord](https://github.com/rigid94/Fruitcord) by rigid94 | GPL-3.0 |
| `freebies` | [FruitFreebies](https://github.com/rigid94/FruitFreebies) by rigid94 | GPL-3.0 |
| `fruitchess` | [FruitChess](https://github.com/rigid94/FruitChess) by rigid94 | GPL-3.0 |
| `fruitdabs` | [FruitDabs](https://github.com/rigid94/FruitDabs) by rigid94 | GPL-3.0 |
| `fruitsurf` | [FruitSurf](https://github.com/rigid94/FruitSurf) by rigid94 | GPL-2.0-or-later; links NetSurf (GPL-2.0-only) |
| `fruitscape` | [FruitScape](https://github.com/rigid94/FruitScape) by rigid94 | GPL-3.0 |
| `fruitscores` | [FruitScores](https://github.com/rigid94/FruitScores) by rigid94 | GPL-3.0 |
| `fruitstats` | [FruitStats](https://github.com/rigid94/FruitStats) by rigid94 | GPL-3.0 |
| `fruitweather` | [FruitWeather](https://github.com/rigid94/FruitWeather) by rigid94 | GPL-3.0 |
| `fruitdoom` | [FruitDoom](https://github.com/rigid94/FruitDoom) by rigid94, with [Freedoom: Phase 1](https://freedoom.github.io/) | GPL-3.0; Freedoom BSD-3-Clause |
| `ufoairsupport` | [UFO Air Support](https://github.com/bemfavivaEC807E52/gtavi-ps5-ufo-air-support) by bemfavivaEC807E52 | GPL-3.0 |
| `ps5_fgng` | [FGNG](https://github.com/Swordpdf/ps5-fgng) by Swordpdf | GPL-3.0 |
| `fruitslice` | [FruitSlice](https://github.com/rigid94/FruitSlice) by rigid94 | GPL-3.0 |
| `fruittube` | [FruitTube](https://github.com/rigid94/FruitTube) by rigid94 | GPL-3.0 |
| `puffco` | [Vice City Vapor](https://github.com/bennyshoes420/vice-city-vapor) by bennyshoes420 | GPL-3.0 |

## License

The apps are under their own licenses (see the table above). This index: GPL-3.0, as FruitBasket.

Not affiliated with Rockstar Games, Take-Two or Sony. GTA and iFruit are trademarks of Take-Two Interactive.
