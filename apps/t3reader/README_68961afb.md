# T3 Code for FruitBasket

The T3 Code mobile app on the phone in GTA VI. Built with FruitBasket’s React Native SDK.

You can start a thread, reply with the PS5 keyboard, handle approvals, review pull requests and check usage. The app runs on your PS5 and connects to T3 on your PC.

Use a trusted LAN. The connection is unencrypted. Someone on the network could read your messages or change requests, including actions on your repos.

## Pair

1. Enable network access in T3 on your PC. Go to Settings → Sharing & access → Authorized clients and create a pairing link.
2. Select View environment, Operate tasks, View diagnostics and usage and Change source control.
3. Open T3 Code on the in-game phone. Select PS5 keyboard. Edit 192.168.1.50:3773 to match your PC’s LAN address and T3 port, then confirm.
4. Check the address shown on the pairing screen. Enter the 12-character code with the PS5 keyboard, then press Cross to connect. You can also use the D-pad to pick characters.

Press Up from the first chat for New thread. L1/R1 switch between Chats, Pulls or Issues, Usage and Settings. Cross opens a row. Circle goes back.

Controls and features · Saved sign-ins · Optional workspace access · Builds and tests

## Build

On Linux, put FruitBasket v0.3.8 next to this repo. Install the SDK prerequisites and rsvg-convert. Set PS5_PAYLOAD_SDK to your SDK directory and TMPDIR to a folder on disk.

From this repo, run

Run build/install-t3reader.elf to install it, or build/t3reader.elf to try it for one session.

## Credits

I got the idea from @thallescomumh’s Xbox 360 demo. Check out his ports of React Native and T3 Code for the 360.

## License

The FruitBasket port is licensed under GPL-3.0. The original T3 Code code is covered by T3 Tools’ MIT license.
