First: **update to the [latest release](https://github.com/adriadam10/mkw-recomp/releases/latest)**. Many errors
below are fixed, and an issue on an old release is asked to retry first.

Then open `logs/mkw.log` (or `logs/setup.log` if the setup failed; see
[where it is](Installation#where-things-live)), go to its **last lines** and search this page (Ctrl+F) for the
error you see there. Each section names the issue that tracks it: add your log there instead of opening a new one.

A crash ending in `FATAL: vk: ... failed (-4)` (the start screen says *closed with code 70*) is the GPU being lost.
The line that names the cause is usually **further up** than the `FATAL` line, so attach the whole log.

## Setup

### "is not Mario Kart World 1.0.0" / "is not a known version of Mario Kart World"

The setup reads the version from `exefs/main`. 1.0.0, 1.8.0 (from v0.1.9) and 1.9.0 (from v0.1.22) are supported. The
usual cause is a dump with another update merged in. Dump 1.0.0 alone, or 1.0.0 with the 1.8.0 or 1.9.0 update. Tracked in
[#18](https://github.com/adriadam10/mkw-recomp/issues/18).

### "are from different versions (RomFS" / crash "in lifted function f_700078ab50"

Your `exefs` and `romfs` are from different versions (typically 1.0.0's `exefs/main` with 1.8.0's `romfs`). Take
both from the same dump. From v0.1.12 the setup refuses the mix and says which version each part is.
[#315](https://github.com/adriadam10/mkw-recomp/issues/315)

### Shaders step: "translate.py failed" with "KeyError: 'BITS_" or "classes carry no Opcode constant"

A garbled capture of NVIDIA's disassembler left a broken shader spec in the game folder's `sm86` folder, and every
later setup reused it. Delete that `sm86` folder and press **Set up** again. From v0.1.12 the setup only keeps a spec it
accepted and builds a broken one again. [#325](https://github.com/adriadam10/mkw-recomp/issues/325)

### Download fails with "sha256" (cuda_nvcc …archive.zip)

NVIDIA's shader tools arrived damaged, with a different checksum on each try: an antivirus scanning the download, a
proxy or VPN, or a broken connection. Pause the antivirus or VPN and press **Set up** again (v0.1.10 retries 3
times). [#207](https://github.com/adriadam10/mkw-recomp/issues/207)

### "Module use of python312.dll conflicts with this version of Python"

The setup took `PYTHONPATH` or `PYTHONHOME` from another Python on your PC. Fixed in v0.1.10; on older releases,
remove those variables. [#177](https://github.com/adriadam10/mkw-recomp/issues/177)

### SSL certificate errors on NixOS

Fixed in v0.1.8 (the setup brings its own CA file). On older releases set
`SSL_CERT_FILE=/etc/ssl/certs/ca-bundle.crt`. [#102](https://github.com/adriadam10/mkw-recomp/issues/102)

### Setup errors fixed in old releases

If you see one of these, you are on an old release: update.

| Log | Fixed in | Issue |
|---|---|---|
| `'gamelib.h' file not found` | v0.1.2 | [#1](https://github.com/adriadam10/mkw-recomp/issues/1) |
| stuck at 359/359 in *Compile the game code* | v0.1.4 | [#2](https://github.com/adriadam10/mkw-recomp/issues/2) |
| `spec.py`, `args.cc.split` (a space in the folder's path) | v0.1.5 | [#29](https://github.com/adriadam10/mkw-recomp/issues/29) |
| `max_workers must be <= 61` (more than 61 CPU threads) | v0.1.10 | [#222](https://github.com/adriadam10/mkw-recomp/issues/222) |
| `nogame` after moving the folder | v0.1.10 | [#188](https://github.com/adriadam10/mkw-recomp/issues/188) |
| `commit physical memory … failed` at the intro on 16 GB PCs | v0.1.10 | [#198](https://github.com/adriadam10/mkw-recomp/issues/198) |
| warm-up exits with `0xC0000409` on Windows | v0.1.12 | [#310](https://github.com/adriadam10/mkw-recomp/issues/310) |
| re-setup after an update stops with `moved` (a `copy`-mode source deleted) | v0.1.14 | [#501](https://github.com/adriadam10/mkw-recomp/issues/501) |
| *compile* fails on Windows when the folder's path has accents ("Área de Trabalho") | v0.1.14 | [#527](https://github.com/adriadam10/mkw-recomp/issues/527) |
| bar frozen in *Generate*, `setup.log` with only stack dumps | v0.1.14 | [#506](https://github.com/adriadam10/mkw-recomp/issues/506) |
| Linux, *shaders* fails with `from LD_PRELOAD cannot be preloaded` (a space in the folder's path) | v0.1.19 | [#904](https://github.com/adriadam10/mkw-recomp/issues/904) |

### "I updated and nothing changed" / black game / very slow after updating

After updating by hand, the shaders of the old version stay until the setup runs again (`prewarm: no pipeline keys`
in the log). Open the start screen and press **Set up**. From v0.1.9 this happens by itself.

### Very slow start or black screen with the dump on a USB, HDD or network drive

Listing the RomFS's ~205 000 files took minutes before v0.1.9. Update; an internal SSD is still faster.

## GPU crashes

### NVIDIA: "device fault: instruction pointer invalid"

The game closes in a race or a cup movie, sometimes with a driver reset. Two causes in our shader translator: the
first fixed in v0.1.11, the second (shaders that `discard` a pixel) fixed for v0.1.12. Update. To help, set
`GPU_CRUMBS_DRAW = 1` in `mkw.ini` and add that run's log and your driver version to
[#22](https://github.com/adriadam10/mkw-recomp/issues/22).

### NVIDIA: crash in nvgpucomp64.dll / libnvidia-gpucomp

The log stops with no error while a race builds its pipelines, and Windows' Event Viewer shows a crash in
`nvgpucomp64.dll`: NVIDIA's own shader compiler crashed. No fix yet. Set `PIPE_TRACE = 1` and add the log to
[#99](https://github.com/adriadam10/mkw-recomp/issues/99).

### NVIDIA on Windows: crash in nvoglv64.dll with a 2022 driver

The game closes a few seconds after it starts, as it builds its first pipelines, with `FATAL: access violation …
(nvoglv64.dll+…)` on the `pipe worker` thread. The log's `vk caps:` line shows an NVIDIA driver from 2022 (`511.65`,
`512.78`). Install the current driver for your card from NVIDIA's site and start the game again; that fixed every
report so far. If it still closes on a current driver, add the new log to
[#1281](https://github.com/adriadam10/mkw-recomp/issues/1281).

### AMD on Windows: device lost at the title or in the warm-up (RX 9070, RX 5500M, 890M)

The device is lost right after the same pair of programs (`61fb5ce3…` / `d50d2bc0…` in the log). Under
investigation, no workaround yet. [#220](https://github.com/adriadam10/mkw-recomp/issues/220)

### AMD on Windows: "a draw gave up on its pipeline after 30000 ms"

AMD's driver took minutes to compile a few shaders (black or broken screen, frozen splash). Fixed in v0.1.9.
[#111](https://github.com/adriadam10/mkw-recomp/issues/111)

### AMD on Windows: "Device lost detected; 0 addresses" a few seconds into the title

Fixed in v0.1.8 (the mesh shaders run as compute passes on AMD's driver). If you set `GPL = 0` for an old
workaround of [#36](https://github.com/adriadam10/mkw-recomp/issues/36), remove it. [#88](https://github.com/adriadam10/mkw-recomp/issues/88)

### AMD on Linux (RADV): device lost at the title

Log: `driver radv`, `task/mesh draws as mesh shaders`, `upload submit failed (-4)`. From v0.1.10 RADV draws the mesh
shaders as compute passes by default; on older releases set `MESH_COMPUTE = 1`. Later hangs (ROG Ally X) are still
followed in [#50](https://github.com/adriadam10/mkw-recomp/issues/50).

### AMD on Linux (RADV): GPU hang in the intro or a race, then "upload submit failed (-4)"

Log: `the GPU has not finished submission`, the breadcrumbs in a render pass with `colour formats 122, depth format
130`, then `upload submit failed (-4)`. One submission of the main scene never finishes and the kernel resets the GPU
at `amdgpu.lockup_timeout` (RX 6900 XT, RX 7900 GRE/XTX, Ryzen Z1 Extreme). Raising the timeout did not help on an RX 6900 XT. Not fixed
yet: followed in [#860](https://github.com/adriadam10/mkw-recomp/issues/860).

### AMD Polaris on Linux (RADV): stuck at the loading screen after "first write to level 10"

Log: `sparse: first write to level 10 of 8192x8192 layers 68`, then nothing or a crash in `libvulkan_radeon` (RX 580;
Mesa 26.2 to Mesa git). Fixed in v0.1.21 ([#554](https://github.com/adriadam10/mkw-recomp/issues/554)); on an older
version, `MKW_SPARSE_IMAGES=0` in `mkw.ini` gets past it.

### AMD Vega 7 and older GFX9 on Linux (RADV): the game closes around frame 150

The process dies inside `vkCreateImage` (an assert in Mesa's address library). Fixed in v0.1.14.
[#385](https://github.com/adriadam10/mkw-recomp/pull/385)

### AMD Vega 7 integrated (Ryzen 5000/7000): device lost while the first textures upload

Log: `device 0x1638`, `upload submit failed (-4)`. Not solved yet. Check the UMA frame buffer size in the BIOS and
add your log to [#152](https://github.com/adriadam10/mkw-recomp/issues/152).

### Intel: GPU hang (Iris Xe, UHD, Meteor Lake)

Log: `vendor 0x8086` and program `ccfd8df6…`. Fixed in v0.1.10.
[#174](https://github.com/adriadam10/mkw-recomp/issues/174)

### Intel Iris Xe: GPU lost at the start with a 2023 driver

The game closes before the title or shortly after it, with `upload submit failed (-4)`, and the log's `vk caps:` line
shows an Iris Xe with `version 101.45…` (a driver from 2023). Both reports with those drivers end like this; the ones
with `101.7088` or later play. Install the current Intel graphics driver from Intel's website and start the game again;
if it still closes, add the new log to [#1254](https://github.com/adriadam10/mkw-recomp/issues/1254).

### AMD on Windows: crash in amdvlk64.dll when the menu opens ("reading address 0xffffffffffffffff")

The game closes when the in-game menu opens (Esc), with `access violation … (amdvlk64.dll+0x245360), reading address
0xffffffffffffffff` on the `vk present` thread in the log (RX 6600 / 6600M / 6600 XT, AMD driver 26.11.2). Opening the
menu grows the overlay's vertex buffer; if the driver refused the bigger one, the old, already freed memory was used.
Fixed in v0.1.23: those buffers start large enough for the menu, a refused one only skips a frame, and the log says
`menu: Vulkan call of the overlay failed`. If it still closes on v0.1.23 or later, open an issue with the log
([#950](https://github.com/adriadam10/mkw-recomp/issues/950)).

### AMD on Windows: crash in amdvlk64.dll at the title with a 2025 driver (RX 7000 / RX 9000)

The game closes a second or two after the title appears, with `access violation … (amdvlk64.dll+…)` (or an unhandled
exception whose stack is all `amdvlk64.dll`) and `not on a guest thread`, while the driver builds a pipeline. The log's
`vk caps:` line shows an AMD driver from 2025 with the LLPC compiler (`25.12.1 (LLPC)`, `25.20.42.14 (LLPC)`, internal
version 2.0.373). Every report on a 26.x driver starts fine. Update the AMD Adrenalin driver to the current release
and start the game again; if it still closes on 26.x, add the new log to
[#1157](https://github.com/adriadam10/mkw-recomp/issues/1157).

### "upload submit failed (-2)" / "device-local allocation failed": out of GPU memory

The GPU ran out of memory (integrated GPUs, cards with 2–4 GB). Set **Texture quality** to Half or Quarter
(`TEX_QUALITY`) and a lower **Internal resolution**. Remove any `GPU_MEM_LIMIT`, `SPARSE_MIB` or `VRAM_MARGIN` you set
by hand. [#67](https://github.com/adriadam10/mkw-recomp/issues/67)

"physical pool chunk … device-local allocation failed" in a race (4 GB cards: a dark band on the road, flashing
colours) left part of the game's GPU memory empty; from 0.1.13 those blocks go to system memory instead, slower but
drawn right. [#443](https://github.com/adriadam10/mkw-recomp/issues/443)

### "memory: commit … failed" (Windows): the game closes at the intro or in the menus

Windows refused the game more memory. The game commits about 9 GB, which is normal for it, and Windows' limit is your
RAM plus the page file; with the page file off or small, other programs plus the game reach it even on 16–32 GB PCs.
Turn the page file on: Settings → System → About → Advanced system settings → Performance → Advanced → Virtual memory →
tick "Automatically manage paging file size for all drives" (or give one drive at least 16 GB), restart, and close
browsers and launchers before playing. [#467](https://github.com/adriadam10/mkw-recomp/issues/467)

### "vkCreateInstance failed (-9)": no Vulkan driver

The start screen or `logs/mkw.log` shows `gfx: SDL cannot load Vulkan (Installed Vulkan doesn't implement the
VK_KHR_surface extension)` and `vk: vkCreateInstance failed (-9)`, and the game ends with `no usable Vulkan device`.
The PC has no video driver that can draw Vulkan to a window. Most often the maker's driver is not installed (Windows'
basic display driver, or the one Windows Update brings, has no Vulkan): install the current one from NVIDIA, AMD or
Intel, restart, and start the game again. [#426](https://github.com/adriadam10/mkw-recomp/issues/426)

## Other crashes

### Crash when the window loses focus during boot ("reading address 0xd8", f_7002637e5c)

Fixed in v0.1.8. [#83](https://github.com/adriadam10/mkw-recomp/issues/83)

### "svc #0x1f unknown" when controllers are swapped

Fixed in v0.1.9. [#123](https://github.com/adriadam10/mkw-recomp/issues/123)

### 1.8.0: crash at 2160p ("reading address 0xa0", main+0xa66e0)

Fixed in v0.1.11 (photo mode at 1440 lines in v0.1.12). [#255](https://github.com/adriadam10/mkw-recomp/issues/255)

### "does not decompress": the game copy is damaged

A line like `RomFS: … in … does not decompress` or `resolution: … does not decompress` in `logs/mkw.log` means a
file of your copy of the game is damaged or cut short (a copy interrupted midway, a full or failing drive), so the
game stops when it needs that file: always at the same course or screen. Copy the dump again from where you keep it,
or dump it again, and run the setup with the new copy. From v0.1.21 the setup reads a `.nup` or
`.nx` dump back whole before using it and names the first damaged file.
[#684](https://github.com/adriadam10/mkw-recomp/issues/684)

### 1.8.0: crash right after pressing Play ("reading address 0x150", main+0xb879f0)

The game's own code reads a setting it loads from `romfs/System/GymlArchive/general_format.Product_180.sarc.zs`. On
one PC that had it, that file was a damaged copy. Check its SHA-256 (on Windows, in the game folder: `certutil
-hashfile romfs\System\GymlArchive\general_format.Product_180.sarc.zs SHA256`): the 1.8.0 one is
`71b176b9523d3b117823a28b25f917fc64ee0123927921f897bdbbc9cf71aa9a` (1,351,830 bytes). If yours differs, delete the
game folder's `romfs` and run the setup again, or copy the dump again (see the section above); if it matches, attach
your `logs/mkw.log` to [#404](https://github.com/adriadam10/mkw-recomp/issues/404).

### 1.8.0 with mods: crash while an area loads ("reading address 0x198", main+0x5cf6e0)

So far seen only with mods that replace character or vehicle models (for example a Minecraft boat): the game reads a
model part the mod's file does not have. Turn that mod off in the Mods tab. If it happens with every mod off, attach
your `logs/mkw.log` to [#502](https://github.com/adriadam10/mkw-recomp/issues/502).

### 1.8.0 in Thai closes after the loading screen

`no function at guest pc main+0x1bb0b34`. Fixed for v0.1.12.
[Discussion #193](https://github.com/adriadam10/mkw-recomp/discussions/193)

### Linux: error while loading shared libraries: libvpx.so.6

The game closes at once (RecompLauncher says "closed with code 127 after 0 s") and the output has `libvpx.so.6: cannot open shared object file`. Your distro has no libvpx 6; the package carries its own in `lib/`, and the AppImage's start script points the game at it. Releases from 0.1.19 find `lib/` beside `mkw` on their own. Before that: start the game from its folder with `LD_LIBRARY_PATH="$PWD/lib" ./mkw`, or run the AppImage.
Tracked in [#825](https://github.com/adriadam10/mkw-recomp/issues/825) (also #839, #840).

### Racing wheel: crash in SDL3.dll right after pressing Play ("reading address 0x30")

With a force feedback wheel (a Moza R5), pressing Play on the start screen closes the game with `access violation … (SDL3.dll+0x1d9de5), reading address 0x30` and `input: wheel force feedback closed` beside it. The start screen and its wheel thread both closed the wheel's force feedback at the same moment. Fixed in v0.1.21; on v0.1.20, do not open the Controls tab on the start screen before Play.
Tracked in [#1004](https://github.com/adriadam10/mkw-recomp/issues/1004).

## Picture and performance

### Stretched or exploding geometry after the first race

Not reported on AMD or NVIDIA since v0.1.17, so update first. It showed on dedicated GPUs that keep a copy of the game's memory in VRAM (the
`mirror` memory mode). Try `MEMORY = import` in `mkw.ini` (**F1 → Advanced → GPU memory mode**; it made the
artifacts go away in [#279](https://github.com/adriadam10/mkw-recomp/issues/279)) and say in
[#124](https://github.com/adriadam10/mkw-recomp/issues/124) whether it changes anything, with that run's log.

### Black ground or terrain

Remove `SPARSE_MIB`, `GPU_MEM_LIMIT` or `VRAM_MARGIN` if you set them: too low leaves terrain without memory.

Graphics cards with 4 or 6 GB, AMD integrated graphics and the Steam Deck, up to v0.1.27: stretches of road dark or
black, with "tile slots over MKW_SPARSE_MIB" in the log, because the largest terrain textures do not fit the memory set
aside for them. The version after v0.1.27 leaves out their largest size on these GPUs. Until then, set **Texture
quality** to Quarter in the F1 menu (Graphics) and restart the game.

AMD RX 400 and RX 500 series (Polaris) on Linux: the kernel gives the card a GPU address space sized from the PC's RAM
(`sudo dmesg | grep "vm size"`, often 64 GB), too small for the terrain textures; the log may say `the GPU's address
space is full`. Raise it:

1. Create `/etc/modprobe.d/amdgpu.conf` with the line `options amdgpu vm_size=1024`.
2. Rebuild the initramfs (`sudo mkinitcpio -P`, `sudo dracut -f` or `sudo update-initramfs -u`, depending on the
   distribution) and reboot.
3. `sudo dmesg | grep "vm size"` should then say 1024 GB. Remove `SPARSE_IMAGES = 0` from `mkw.ini` if you set it.

[#314](https://github.com/adriadam10/mkw-recomp/issues/314), [#708](https://github.com/adriadam10/mkw-recomp/issues/708)

Intel Arc on Windows (A770, B390, B570, B580, 140V, integrated Arc) up to 0.1.12: ground, roads and trees black or
missing in every race, with "Vulkan block 64x64" and "tile slots over MKW_SPARSE_MIB" in the log. Fixed in 0.1.13.
[#14](https://github.com/adriadam10/mkw-recomp/issues/14)

Intel Iris Xe on Windows with 0.1.13: black textures (the ASTC ones). Fixed in v0.1.14.
[#540](https://github.com/adriadam10/mkw-recomp/issues/540)

Intel Arc (A770, B580, Windows and Linux) up to 0.1.25: black "explosions" and stripes in the 3D. Fixed in v0.1.26 (the
mesh shaders run as compute passes on Intel too); on older releases set `MESH_COMPUTE = 1`.
[#640](https://github.com/adriadam10/mkw-recomp/issues/640)

### AMD on Linux: everything dark except what the kart's lights reach

Log: `3D 64x64x64 levels 7 made without block-view COLOR_ATTACHMENT` (v0.1.14 to v0.1.18 with Mesa's RADV on a Steam
Deck, Radeon 600M/700M, RX 6000/7000 with Mesa before 26, or Polaris). Fixed in v0.1.19; on an older version,
updating Mesa to 26 fixes it on RDNA GPUs (not on Polaris).

Still dark on a Steam Deck with v0.1.23 or later: SteamOS Stable's own Mesa 24.3 does it, and a newer RADV loaded for
this game alone lights the courses right; a player's
[build script and steps](https://github.com/adriadam10/mkw-recomp/issues/708) are in #708. On an RX 500 it is the
address space: see "Black ground or terrain" above.
[#708](https://github.com/adriadam10/mkw-recomp/issues/708), [#815](https://github.com/adriadam10/mkw-recomp/issues/815)

### Trees and bushes popping in and out

Up to v0.1.13 the scenery lists lost entries at random from frame to frame, on every GPU. Fixed in v0.1.14.
[#524](https://github.com/adriadam10/mkw-recomp/issues/524)

### Internal resolution or other settings ignored on 1.8.0

Fixed in v0.1.10 (docked) and v0.1.11 (handheld). [#195](https://github.com/adriadam10/mkw-recomp/issues/195)

### Short hitches the first time something is drawn

From v0.1.14 the setup builds the shader libraries of every shader in your copy, so a new place should not skip
draws or stutter the first time. A pipeline still compiled in play is saved in `pipeline-keys.bin` and built in the
background at the next start, so a hitch should happen once. If it repeats after a restart, report it with that
second run's log.

### The game runs too fast or freezes with Logic rate above 60 Hz

Log: `game: logic at 120 Hz` (or 144, 240) `(MKW_LOGIC_HZ, set logichz on)`. v0.1.16 to v0.1.18 had a Logic rate
setting above 60 Hz that was not finished: menus and races run too fast, and the game can stop at a loading screen or
freeze in a race. Set Settings > Performance > Logic rate back to 60 Hz; v0.1.19 takes the setting out.
[#817](https://github.com/adriadam10/mkw-recomp/issues/817)

### AMD on Windows: stuck at the warm-up, or the game crawls after "no library finished in 20000 ms"

AMD's Windows driver never finishes some of the shader libraries the setup and the start build ahead: `warm.log`
stays at the same `pairs prewarm: N of M shader libraries` for minutes, or `mkw.log` says `pairs prewarm: no library
finished in 20000 ms` and the game then runs at `speed 0.02x`. The threads stuck in the driver kept the CPU from the
game. Fixed in v0.1.22: the setup gives up on them after 5 minutes and the game leaves
them to its draws at the lowest priority. Tracked in [#1031](https://github.com/adriadam10/mkw-recomp/issues/1031).

### The game runs slow, not just at a low frame rate

The game's logic is tied to its frames, as on the console: if your GPU cannot hold 60 fps the race slows down.
Lower **Internal resolution**, or set **FPS** to 30 (with **Frame generation** 2 for smoothness).

### Split screen (2-4 players) below 60 fps

In split screen the game draws the whole course once per player. Each view's draws are replayed on the CPU and then
drawn by the GPU, one after the other, so a frame costs about the sum of both; with 3 or 4 players most machines
fall below 60 fps. Work on it is tracked in [#600](https://github.com/adriadam10/mkw-recomp/issues/600): please
post your `logs/mkw.log` of a split-screen race there, with your CPU and GPU. Meanwhile, set **FPS** to 30 (with
**Frame generation** 2 for smoothness) so the race keeps its full speed; a lower **Internal resolution** helps only
when the GPU is the slower half.

### Slow on GPUs with 4 GB or less

**Texture quality: Half** (`TEX_QUALITY = half`) and 720 lines. From v0.1.23 the render targets and buffers stay in
video memory on these cards (on a 3.5 GB card, 50 → 33 ms a frame; #1091, #1092). **Frame generation** costs GPU time too: on an RTX 3050 Ti Laptop (4 GB, 1080p) the
race went from ~33 fps in slow motion to ~58 fps at full speed with it off
([#398](https://github.com/adriadam10/mkw-recomp/pull/398)).

### The 4K picture looks soft or oversharpened

With the upscaler set to FSR (the default is bilinear), that is FSR's sharpening: set **Sharpness** to 0 or the upscaler back to bilinear. The internal resolution applies after a
restart.

### Washed-out colours

That is the game's own SDR grading. With an HDR display, turn HDR on in the OS: **HDR** on *auto* shows the game's
HDR picture.

### Very slow in Docker or Podman

Allow `userfaultfd` in the container's seccomp profile.

## Mods

A crash or glitch with mods on is reported to the mod's author first. Check that each mod is enabled once, that it
was added with **Import** on the Mods page (folders copied by hand into `mods/` are not loaded: the log says
`RomFS overlay: none`), and that it is made for your game version (1.0.0, 1.8.0 or 1.9.0). Try with mods off before
opening an issue.

A mod made for another game version (its file list names a file your copy lacks, `which the RomFS lacks`) closed the
game at start up to 0.1.25. From v0.1.26 it is left out with a line in the log and the game starts without it.
[#1221](https://github.com/adriadam10/mkw-recomp/issues/1221)

## Reports from RecompLauncher

RecompLauncher (a third-party launcher) posts only the end of the log. Attach the whole file, which it keeps in
`%APPDATA%\com.recomplauncher.app\game-output\mkw-recomp.log`. From v0.1.21 the game also writes
`logs/mkw.log` in its data folder under RecompLauncher, as it does on its own.
