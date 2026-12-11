# FruitBasket-repo

The default source for [FruitBasket](https://github.com/hadobedo/FruitBasket), the package manager for the GTA VI phone
(PS5). FruitBasket reads it straight from `https://github.com/hadobedo/FruitBasket-repo`.

| file | what |
| --- | --- |
| `Release` | the source's name |
| `Packages` | one stanza per package: name, version, description, depends, file, size, SHA256 |
| `apps/<slug>/<slug>_<version>_<sha8>.elf` | the package: an app, a payload, or FruitBasket system (`phoned`) |
| `apps/<slug>/icon.bc7` | its icon (optional) |

Don't edit these by hand: `make repo` in FruitBasket and this repo's update workflow write them.

## Add your package here

Packages here must be free software: source public under an OSI-approved license, built from that source.

1. Make the app with the FruitBasket SDK ([Make an app](https://github.com/hadobedo/FruitBasket#make-a-package)).
2. Publish a release on your app's GitHub repo with the ELF attached. A phone app also attaches the `app.json` and
   `icon.bc7` from its build.
3. Open an issue or a PR here with the link to that repo, its license and the release asset's name.

Once it's listed, each new release reaches this repo by itself within the hour.

Payloads without a phone app work the same way: started at boot, with the game or at install. Give yours a
single-instance check and say how to see it (`running`), so FruitBasket never sends it twice.

## Host your own repo

```sh
git clone https://github.com/hadobedo/FruitBasket && cd FruitBasket
make repo REPO=../my-repo        # your apps (apps/<name>) and the mirrors in repo/mirrors.json
```

Push `my-repo` to a public GitHub repo, then add its page, `https://github.com/<you>/<repo>`, to
`/data/fruitbasket/sources.txt` on the console (one URL per line). FruitBasket reads the files of its default branch
(`https://github.com/<you>/<repo>/tree/<branch>` for another). Any HTTPS or HTTP server works too.

Run `make repo` again for each new version: it adds the new ELF, keeps the one before (for lists fetched earlier),
and updates `Packages`. Players see the update in Installed.

## License

The apps are under their own licenses (see each app's source). This index: GPL-3.0, as FruitBasket.
