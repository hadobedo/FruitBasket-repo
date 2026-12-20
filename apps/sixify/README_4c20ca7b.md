# Sixify for PS5 · v0.1.3

Download the latest Sixify installer · Release history · Launch screen gallery

## Description

Sixify plays music from your Plex Media Server on the iFruit phone through official FruitBasket 0.2.9. You can put the phone away and keep listening through the TV.

Browse artists, albums, genres and playlists, search by name, or add tracks to a queue. When Netsix plays a video, Sixify pauses for it. Pick one of eight themes and match the home icon or choose it separately.

## App icons in v0.1.3

Choose Match theme or one of eight icons in Settings. Sixify restores a previously saved icon choice when available. The header previews your selection immediately, and the iFruit home screen uses it at Sixify’s next full startup.

Library · Now playing · Settings
·  ·

*FruitBasket SDK previews with sample music data.*

## Install or upgrade

1. Close the game, stop the current FruitBasket session and back up /data/fruitbasket/apps/sixify/ if it exists.
2. Download install-sixify.elf and run it with your usual ELF loader. For an FTP install, use the manual steps below instead.
3. Keep any working Plex configuration. For a new connection, follow Plex setup below.
4. Start FruitBasket 0.2.9 with App audio enabled. Launch the game, open Sixify and choose Library. After editing your connection settings, use Settings → Refresh.

### Manual FTP install

Use the three files from build/ps5/ after a standalone build. To extract the same three files from a downloaded installer, open the source folder with Python 3 and the FruitBasket 0.2.9 SDK available. Replace  with the path to the directory containing sdk/.

The extractor writes to FTP/. Upload only app.elf, app.json and icon.bc7 to /data/fruitbasket/apps/sixify/. Keep queue.txt, plex.txt and all existing preferences. Turn off any sync option that deletes unmatched files. Continue with step 3 above.

## Plex setup

Copy plex.txt.example to /data/fruitbasket/apps/sixify/plex.txt. Set url to the Plex server origin reachable from the console, including its port. Set token to your Plex token. Keep that file private. Use the direct server URL. Sixify rejects redirects and leaves the console’s HTTPS certificate settings unchanged. Use plain HTTP only on a trusted LAN because it sends the token without encryption.

If its own configuration is absent, Sixify checks the following files in order. It uses the first one it finds and leaves it unchanged.

- /data/fruitbasket/apps/spotify/plex.txt
- /data/plexify/plex.txt
- /data/fruityfish/plex.txt

Only one music library or playlist is needed. Set library or section_id to choose a music library. Set playlist or playlist_id for an ordered Plex playlist. The default limit=0 loads the complete selection.

## Controls

- L1 and R1 move between Playing, Library, Search, Queue and Settings. Use the D-pad and Cross to select items. Circle returns to the parent page.
- Library offers artists, albums, genres and songs. Choose A–Z to jump by initial. Switch Play to Add to queue before selecting a song to save it for later.
- Search → Enter search opens the on-screen keyboard. In Queue, cycle through Play, Remove, Move up and Move down, then select a track.
- Playing has previous, play or pause, next, shuffle, repeat and volume controls. Settings includes a stop button.

## Themes and app icons

In Settings → Theme, use Left and Right to change the wallpaper and menu colors immediately. The next one-second launch screen follows the chosen theme.

In Settings → App icon, use Left and Right to cycle through the thumbnails. Match theme is the default. Choosing an individual icon keeps it in place across theme changes. Start a fresh FruitBasket session to see the updated home icon. Closing and reopening the phone keeps the current home icon. The store artwork stays Vice Pink.

## Playback

Music pauses during Netsix playback and resumes at the retained position when Netsix releases audio. Manually paused music stays paused. The queue, volume, shuffle and repeat are saved per server URL. Refresh preserves the current track unless you change your server or account.

Sixify uses FFmpeg for direct playback of compatible audio files and sends 48 kHz stereo PCM to FruitBasket. A track that requires server-side transcoding may fail. If playback reports Waiting for FruitBasket audio, check the FruitBasket speaker service.

## Build and checks

The shared/ folder includes the phone client, artwork and audio focus code. The release build uses Python 3 with Pillow and NumPy, the FruitBasket 0.2.9 SDK, the PS5 payload SDK, LLVM with Clang and LLD, and the PS5 media libraries. Run the following from the project root on Windows. The homebrew path must contain include/ and lib/. Use a host compiler with pthreads for the offline tests.

The installer is written to build/ps5/install-sixify.elf. Offline checks use synthetic library data and simulated decoder and host output. They cover navigation, preferences, queue persistence, playback pacing, interruptions, short writes, HTTP redirects and installer contents. The layout checks cover 312 combinations of themes, navigation, icon selection and text length.

## Credits

Sixify grew out of the standalone Plexify rewrite. It uses the FruitBasket SDK by Nick’s Works (@hadobedo) and contributors for the phone interface and background audio. Digamma supplied the theme controls and wallpapers. FFmpeg decodes music and cover art.

Thanks to Nick’s Works for FruityFish, now FruityMusic, the foundation of the original Plexify radio app, and to @mastersword64 for the GTA6-FM radio research behind that earlier project.

See LICENSE and the dependency notices.
