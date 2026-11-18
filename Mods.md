The start screen's **Mods** page installs mods and turns them on and off. A mod is a folder in `mods/` of the
[game folder](Installation#where-things-live); nothing of it is hosted by this project, and if something breaks only
with a mod, its author is the one to tell.

## Installing

- **Find** (GameBanana): browses and searches the Mario Kart World mods on [GameBanana](https://gamebanana.com).
  Open one, pick a file and press **Install**. Only files that GameBanana's virus scan marks clean can be installed.
- **Import**: a `.zip`, `.rar` or `.7z` you downloaded, or an extracted folder. When an archive holds several
  variants of a mod, the page asks which one.

The first install asks you to tick **I understand**: mods come from other people. An imported mod is turned on at
once; it applies at the next start of the game.

## What a mod can hold

A mod is laid out as on the emulators: its parts sit at its root, or under one folder, or under
`atmosphere/contents/<title id>/`. Any letter case works.

| Part | What it does | When it takes effect |
|---|---|---|
| `romfs/` | Replaces or adds game files (textures, models, text, music) | Next start |
| `exefs/` | Patches the game's code (`<build id>.ips`, `.pchtxt`). A patch made for another game version is kept but listed as not for this build | The game code is built again when you turn it on or off (a few minutes) |
| `plugin/` | A native plugin: a program of its own (`.dll` on Windows, `.so` on Linux) that the game loads beside it. See [Writing a plugin](Writing-a-plugin) | Next start |

A mod with a `plugin/` folder shows a warning on the Mods page: **it runs its own program on your computer**, with
the same rights as the game. Turn it on only if you trust where it comes from. A plugin that does not start (made for
another version, or missing a file) is said in a message box at start, and the game goes on without it.

## Order and conflicts

When two mods replace the same file, the one later in the list wins.

## Removing

**Delete** on the mod's row removes its folder from `mods/`. Updating mkw-recomp never touches `mods/`.

## Trying a mod for one run

`mkw --play --mod <name>` (`mkw.exe` on Windows) starts the game with that mod on for this run only, added to the
ones the Mods page has on. Repeat `--mod` for several.
