**mkw-recomp** turns your own dump of Mario Kart World (Nintendo Switch 2) into a native PC program for Windows and
Linux. Nothing of the game ships with it: the setup builds the game on your PC from your copy.

## Start here

| Page | For |
|---|---|
| [Installation](Installation) | Requirements, what dump you need, first setup, updating, where files live |
| [Settings and mkw.ini](Settings-and-mkw.ini) | Every option of the menu and of `mkw.ini`, resolution, ultrawide, HDR, frame rate |
| [Controls](Controls) | Keyboard, controllers, Switch 2 controllers, hotkeys, remapping, local multiplayer |
| [Steam Deck](Steam-Deck) | BIOS video memory, game folder on the card, the settings that help, what to expect |
| [Racing wheels](Racing-wheels) | Calibrating a wheel's pedals and paddles, steering lock, force feedback |
| [LAN play](LAN-play) | Racing between two PCs on one network: what they need, and the memory cap an integrated GPU wants |
| [Mods](Mods) | Installing mods from GameBanana or an archive, what a mod can change, order, plugins |
| [Writing a plugin](Writing-a-plugin) | For modders: a native library a mod carries, its API, building and packaging |
| [Troubleshooting](Troubleshooting) | Known errors by the line they leave in `logs/mkw.log`, and what to do |
| [FAQ](FAQ) | Game versions, LAN play, online, mods, Steam Deck, performance, legal |
| [Reporting a bug](Reporting-a-bug) | What to attach so the report can be acted on |

## The short version

1. Download the [latest release](https://github.com/adriadam10/mkw-recomp/releases/latest): the `.zip` on Windows,
   the `.AppImage` on Linux.
2. Run it, open **Game files**, choose your dump (folders or a `.nup`/`.nx` file) and press **Set up**.
3. Press **Play**. **F1** opens the settings in game.

If it stops, look up the last lines of `logs/mkw.log` in [Troubleshooting](Troubleshooting) before opening an issue.

Questions go to [Discussions → Q&A](https://github.com/adriadam10/mkw-recomp/discussions/categories/q-a), bugs to
[Issues](https://github.com/adriadam10/mkw-recomp/issues/new/choose).
