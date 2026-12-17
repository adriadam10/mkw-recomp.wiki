## The game

### Which game versions work?

**1.0.0**, **1.8.0** and **1.9.0** (1.8.0 from v0.1.9, 1.9.0 from v0.1.22), dumped from your own Switch 2. Each
version is a different program that has to be recompiled and patched on its own, so other versions (those in between,
or newer ones) are not supported and have no date. On 1.8.0, Polish and
Thai are also available as game languages. See [Installation](Installation#what-you-need-from-your-console).

### Can you send me the game, its files or keys?

No. Nothing of the game ships with the project, issues asking for it are closed, and please do not post game files.

### Where is my save?

In `profile/` in the game folder (other players' in `profile/players/<n>/`); see
[where the game folder is](Installation#where-things-live).

### Can I use my save from an emulator?

Yes: **Import a save** on the start screen's **Tools** page (from v0.1.26) takes the save's folder (Ryujinx, Eden,
JKSV) and zips your current save first; see [Saves and backups](Installation#saves-and-backups). Use a save of the same
game version you play: 1.0.0 and 1.8.0 saves have different layouts.

### Can I skip the start screen?

Start the game with `--play` (the same as `MKW_NO_LAUNCHER=1`) and it goes straight in:

- Windows: a shortcut whose target is `"C:\path\to\mkw-recomp\mkw.exe" --play`, or that line as the program and its
  argument in Steam, Playnite or LaunchBox.
- Linux: `./mkw-recomp-x86_64.AppImage --play` (in Steam, add the AppImage as a non-Steam game with `--play` in its
  launch options).

After an update, open it once without `--play`: the start screen is what sets the game up again for the new version.

### How do I update?

When a new release is out, the start screen offers **Update to vX**: it downloads it, replaces the program and sets up
again only what changed, with no full recompile. A zip downloaded by hand works too: open it, choose your old game
folder on **Game files** and press **Set up**; it reuses what is already there.

### How do I unlock Mirror mode?

On the console: win every Grand Prix cup and every Knockout Tour rally in 150cc, and in Free Roam 10 P-switch
missions, 10 ? panels and 10 Peach medallions; then win the Special Cup in 150cc again and Mirror appears after the
credits. Or turn on **F1 → Hacks → Unlock everything** (Mirror included from v0.1.12); it is written into the save.

## Playing together

### Does local multiplayer work?

Yes, split screen for 2–4 players, with **one controller per player** (the keyboard is only player 1). See
[Controls](Controls#local-multiplayer-split-screen). Two players run at 60 fps, three and four at 30 like the console.

### Can I play with other PCs?

On the same local network, yes: turn on **Settings → General → LAN play** (`LAN = 1`) and restart. *Wireless Play* then
becomes LAN Play. Open UDP ports **49152** and **35000** in the firewall; the host starts the race with **+** (Tab).
It only reaches local addresses, never the internet. If it picks the wrong network card, set `LAN_IP = <your IPv4>`.
Between two places too: ZeroTier as is, Tailscale from v0.1.14 with the other PCs' addresses in `LAN_PEERS`, Hamachi
and Radmin VPN from v0.1.18.
The whole recipe, and the error both PCs show when a PC with an integrated GPU runs out of memory:
[LAN play](LAN-play).

### Online play?

Not in this repository: code that talks to or stands in for Nintendo's online services, and servers or rooms for
playing over the internet, belong in a separate project (the rule is in
[CONTRIBUTING](https://github.com/adriadam10/mkw-recomp/blob/main/CONTRIBUTING.md)). What stays here is split screen
and [LAN play](LAN-play) with other PCs on a local network.

## Platforms and hardware

### Steam Deck / SteamOS

It is detected and gets its own defaults (fullscreen, 1280x800, VSync, 720 lines). Add the AppImage as a non-Steam
game; once set up, `--play` in its launch options skips the start screen. AMD's Linux driver notes are in
[Troubleshooting](Troubleshooting#amd-on-linux-radv-device-lost-at-the-title). BIOS video memory, game folder on the
card, the settings that help and what to expect: [Steam Deck](Steam-Deck).

### macOS?

No build. Linux on ARM (AArch64) has an AppImage.

### Does my CPU need AVX2?

No: each release has a package for CPUs without AVX2, `-windows-x64-noavx2.zip` on Windows (from v0.1.16) and
`-x86_64-noavx2.AppImage` on Linux (from v0.1.22). Both need SSE4.2.

### What performance can I expect?

Player reports with their frame times are collected in
[docs/project/performance.md](https://github.com/adriadam10/mkw-recomp/blob/main/docs/project/performance.md). Integrated graphics
are best at 720 lines (**Internal resolution**). See also
[Troubleshooting → Picture and performance](Troubleshooting#picture-and-performance).

### DLSS, FSR 3/4, XeSS?

DLSS and FSR 3.1 (upscaling and frame generation) and NVIDIA Reflex are in from v0.1.17, AMD FSR 4 from v0.1.25, all
off by default: **Graphics > Resolution** in the F1 menu, or `temporal` in `[display]` of `mkw.ini` (see
[Settings](Settings-and-mkw.ini#graphics-and-game)). On Windows their libraries download when you pick them. On Linux,
DLSS from v0.1.19 (downloaded from v0.1.22) and FSR 3.1 built in from v0.1.22; FSR 4 on Linux needs a Vulkan build of AMD's library that
you provide ([upscaling.md](https://github.com/adriadam10/mkw-recomp/blob/main/docs/project/upscaling.md#fsr-4)).
XeSS is not there.

### NVIDIA Reflex 2 (Frame Warp)?

Not yet: NVIDIA has not published the Reflex 2 SDK (checked on 17/12/2026; it only ships inside THE FINALS, and
NVIDIA's [Reflex page](https://developer.nvidia.com/reflex) still has a «Notify Me» for Frame Warp). Once it is public
we will check whether it supports Vulkan, which the game uses. Reflex low-latency mode (Reflex 1) is already in, see
above. Frame Warp shifts the finished frame to the latest mouse camera position; in Mario Kart the camera follows the
kart, so the gain would be smaller than in a shooter.

### Ultrawide, 32:9, three screens?

**Aspect ratio**: 21:9, 32:9, 48:9 or *Window* (any shape wider than 16:9), then restart. Races show more at the
sides; menus and HUD keep 16:9. A wider picture draws more pixels: lower the internal resolution if it gets slow.
See [Settings](Settings-and-mkw.ini#graphics-and-game).

### 5.1 surround?

**F1 → Sound → Speakers**: on *Automatic* the game outputs 5.1 when the playback device has 6 or more channels.

### Can I download a shader cache?

No. The setup's warm-up compiles the known pipelines, and each new one is saved and rebuilt at the next start.

## Mods

The start screen's **Mods** page browses and installs mods from GameBanana, or imports a zip, rar, 7z or folder.
Mods that change the game's code rebuild the game when turned on or off (a few minutes). Mods are made by other
people: if something breaks only with a mod, report it to its author. More in [Mods](Mods); modders who need more
than file replacements and patches: [Writing a plugin](Writing-a-plugin).

## The project

### Is there a Discord?

Yes: **https://discord.gg/8uYBkjQkEg**. Its #rules channel asks you to link your GitHub account before the rest opens;
the announcement in [discussion #539](https://github.com/adriadam10/mkw-recomp/discussions/539) explains how. Bugs
still go to issues with their log. The whole repository (code, issues, discussions, releases) is also copied every
night to the [Internet Archive](https://archive.org/search?query=subject%3A%22mkw-recomp%22).

### Is this an emulator?

No. The game's code is translated into native PC code (a static recompilation) and its graphics are translated to
Vulkan; the rest of the console is replaced by native code. The [README](https://github.com/adriadam10/mkw-recomp#readme)
explains how.

### A security scanner flags the project

`tools/shaders/shaderc_lib.py` has a method named `compile` that turns GLSL into SPIR-V through libshaderc; it is not
Python's `compile()`. The code is all here to read.

### How can I help?

Report bugs with their log ([Reporting a bug](Reporting-a-bug)), add frame times for your GPU, translate the menus
(`i18n/*.po`), or open a pull request.
