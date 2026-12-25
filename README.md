# RikuGame

RikuGame ("ree-koo-gah-meh", リクガメ, Japanese for "tortoise") is a port and soft fork of [TortOS](https://github.com/ericreinsmidt/TortOS)
and its components ([diatom](https://github.com/ericreinsmidt/diatom),
[plastron](https://github.com/ericreinsmidt/plastron)) for the Anbernic RG ARC-S.

The ARC-S is a criminally overlooked device. Upon release, it was quickly dismissed for
struggling with Saturn emulation, despite its signature six-button layout. 
At the time of writing (Nov. 2026), few projects support it well. The excellent Knulli and
ROCKNIX are the notable ones, and RikuGame owes a great deal to ROCKNIX in
particular: its kernel patches, and its work figuring out the hardware's quirks.

RikuGame is a curated, opinionated and user-focused take on retro handheld gaming, tailored to
its host hardware. We built on TortOS and added some features: more cores, shaders, overlays, rewind. Speed and our
idea of pleasant visuals are what drove our choices.


## Goals

- Bring the blazing-fast boot and leanness of TortOS to the ARC-S.
- Make full use of the ARC-S's hardware: six face buttons, HDMI out, a second
  SD slot, and a faster chip than the devices supported by TortOS.
- Offer a plug-and-play "docked mode": plug in an HDMI cable and keep playing, with
  multiplayer as seamless as we can make it.
- Add features that upstream TortOS doesn't plan to include most notably rewind, overlays
  and shaders (single pass, GPU Accelerated)

## What RikuGame adds

Everything TortOS does is still here: the snappy and smooth UI, preloading of core for instant launch/resume,
Muse for music, Lore for audiobooks, read-along books and ebooks, RetroAchievements, box art, Wifi "Over The Hare" and USB "Down To The Wire" transfer, 
save states with pictures. What follows is what RikuGame changes or adds on top:

### Systems

| System | Core |
|---|---|
| NES, Famicom Disk System | Nestopia instead of fceumm (patched: the disk drive mark), additional shelf for FDS games|
| SNES | Snes9x instead of snes9x2010|
| Game Boy, Game Boy Color | Gambatte instead of mgba|
| Game Boy Advance | mGBA |
| Master System, Game Gear, Genesis, Sega CD | Genesis Plus GX (patched: the disc access mark), additional shelf for Sega/Mega CD|
| 32X | PicoDrive (new)|
| TurboGrafx-16, TurboGrafx-CD | Beetle SuperGrafx instead of Beetle PCE Fast (patched: sound rate, 6-button pad kept through save states, no crash on a multitap change between games, the disc access mark), additional shelf for TurboGrafx-CD, SuperGrafx games on the TurboGrafx-16 shelf |
| Neo Geo Pocket, Color | Beetle NeoPop |
| Saturn | [Yabanjin](https://github.com/PitiBatou/yabanjin) 0.7.1 (new), RikuGame's own core: a hard fork of Yabause by way of Yabadabadoo, with an ARM64 SH-2 recompiler. How it was made: its [design notes](https://pitibatou.github.io/yabanjin/) |
| PlayStation | PCSX ReARMed (new; patched: the disc access mark)|
| Arcade | FinalBurn Neo (new). The shelf opens on board cards: CPS, Neo Geo, Cave, Toaplan and the rest, each board from FinalBurn Neo's drivers |
| ST-V | Yabanjin 0.7.1 (new), the same core as the Saturn's: Sega's arcade Saturn, the 33 sets Mednafen runs, and Astra SuperStars, Final Fight Revenge and Steep Slope Sliders through their 315-5881 protection chip. Each game's settings and high scores are kept |

Arcade games show their real names, through the same map.txt as NextUI

### Six buttons

Every system gets the pad it was made for, laid out where that pad had its
physical buttons: 

- Genesis as A B C over X Y Z, 
- SNES: double binding for L and R (also mapped to the Arc Z and C like a Hori Fighting Commander)
- PC-Engine: support for the 6-button Avenue Pad.
- PlayStation: Cross and Circle along the bottom, Square and Triangle above.

Two-button systems (NES, SMS, GB/C, GBA) have a turbo above each button. On the GBA, L2 and R2 are
turbo L and R.

### HDMI "Mini Docked Mode"

- Plug in an HDMI cable at any time: the picture and sound move to the TV automatically.
  Selectable resolution of 1080p or 720p (60 Hz)
  Pull the cable and you're back on the handheld.
- The TV and the handheld screen each keep their own settings: scaling,
  shader, overlay and video options. Set up the TV once and it comes back every
  time you "dock".
- Overlay/Borders available at integer and non-integer format. True black borders to limit OLED burn-in.

### Controllers and multiplayer

A lot of thoughts went into controller support to make it as painless and "console-like" as possible:

- Support for USB pads on the Arc-S OTG port and Bluetooth pads.
- Support for Generic XBOX pads, DualShock4, DualSense and Switch Controllers (XBOX ONE / XBOX SERIES over Bluetooth are NOT supported)
- Plug & Play thanks to the amazing folks at SDL_GameControllerDB
 (unless you are unlucky enough to have a controller not in their db, contribute your mappings to them if you can!)
- The Arc-S built-in controls are always Player 1 and always open the menu, so a flat battery in a pad never locks you out.
  If you connect an external controller (OTG or Bluetooth), it is also assigned Player 1 by default so you can seamlessly switch from the handheld to the TV for example. If a friend joins you mid-game, he will join as player 2 automatically.
  If you only have one game pad, you can reassign player 1 to the built-in controls and the external joypad to Player 2.
- Players are assigned in the order the pads are pressed and can be re-assigned in the in-game "Controllers" menu.
  The Controllers menu shows which controller is assigned to which player.
- Hassle free support for up to four players (NES, SNES, Genesis, Sega CD, TurboGrafx-16, PlayStation and Saturn), 
  - NES and TurboGrafx work out of the box (Nestopia's own database, the TurboGrafx multitap on by default)
  - Devised an automatic set up for 4-player SNES and Genesis (internal database look up)
  - Saturn: the 6Player turns on by itself for the games that take it (from the disc's header)
  - PlayStation and Sega CD: turn the 4-Player Adapter on in the Controllers menu
- A pad that drops out pauses the game and says whose it was; when/if it comes back, the game counts down and carries on. 

### How games look

- **Overlays** on the handheld screen: bezels, LCD grids and CRT screen masks for each system (ourigen, 1playerinsertcoin, mugwomp93 and drkhrse), and TV borders by Watomsk
- **Shaders**: run on the GPU, through Mesa's open-source Panfrost driver. Single pass only due to the Mali G52 limited power and to keep latency reasonable.
  Sharp (shimmer-less sharp), 
  Scanlines (zfast-crt), 
  LCD Grid (zfast-lcd), 
  Modern (Hyllian's DDT)
- **Video Signal**: composite, S-Video or RGB, as the original console sent
  it to a CRT, for the NES, SNES, Master System, Genesis, Sega CD, 32X,
  TurboGrafx-16, PlayStation and Saturn (added by RikuGame for the 32X, TG16,
  PlayStation and Saturn)
- **Palettes and colour**: Curated selection of palettes for the Game Boy and NES.
  Colour correction and frame blending for the Game Boy Color and Advance.
- **Crops**: overscan for the NES and SNES, the Master System's blank column.

### Playing

- **Rewind**: hold Select and L1, faster the longer it's held (1x, 2x,
  4x), every frame kept (not on the PlayStation, the Saturn or the ST-V: their
  states are too big).
- **Fast forward**: hold Select and R1, faster the longer it's held (2x,
  3x, 4x).
- **Quick save and load**: Select and R2 saves, Select and L2 loads;
  MENU and Left or Right picks the slot.
- Added a Controllers page, an Info page (core, version, memory, battery) and a
  reorganised in-game menu: Display, Controllers, Info.

### Play Activity and Performance

Over The Hare, and Down To The Wire over USB, get two new tabs beside Files, behind the same PIN:

- **Play Activity:** your play sessions by day, game and system, with time charts. Each game shows
  its box art, a MobyGames search, and its RetroAchievements set: what you earned and when, with
  the badges.
- **Performance:** in game, an overlay shows the frame rate (Off, FPS, Graph or Full), stepped with
  MENU+Up and MENU+Down. Turn Record on in the in-game Info page, and each session's frame times and
  readings are saved. The Performance tab lists them with a verdict, charts, and the files to
  download.

A recording also keeps your button presses, so a session can be replayed on another build to
compare speed. That's a developer tool.

### Sound

The speaker, headphones, HDMI, Bluetooth headsets and USB DACs, each with
its own volume, switching as you plug them in.

When playing on TV, priority is as follows:
USB DAC > 3.5 jack > Bluetooth headphones (if connected) > HDMI > Speaker
Can be changed from the Sound menu at the top shelf (before system selection)

### Two SD cards

The ARC-S's second card slot can hold your games, BIOS files, music,
audiobooks, ebooks, overlays, saves and library. The system card stays small and
fast. A migration tool (developer builds only, over SSH) copies an existing library over,
merging play time, favourites and achievements rather than overwriting them.

### Menus

- The TortOS menu in groups (Sound, User Interface, Accounts, Library,
  Settings, About) instead of one long list.
- A system's menu with Sort By, Display, Controllers, Box Art and Rescan.
- Two themes, each in EU, JP and US card sets: Black Belt, from Dan Patrick's logos, and Segata
  White, after the white Saturn and its pad.
- Shelf Order: the shelves by release date, A to Z, by maker, most played or recently played.

### Under the hood

- Boots to the shelf in about six seconds, with a splash as soon as the system starts.
- Kernel 7.3.5 with ROCKNIX's ARC-S patches, cut down to what the device needs; Mesa's
  open-source Panfrost driver for the Mali G52 GPU;
  U-Boot built from source (Rockchip's BL31 and DDR init are their blobs); a read-only system, so a power cut can't
  damage the system itself (the games card is checked and repaired at the next boot).
- Every change runs through offline checks before a card is built:
  controller rules, the library merge, card updates and kernel deploys that
  undo themselves on failure.

## Installing

1. Download `RikuGame-v<version>-arcs.img.xz` from [Releases](https://github.com/PitiBatou/RikuGame/releases) and write it to a microSD card with
   balenaEtcher or Raspberry Pi Imager (both take the `.xz` as it is), or from a
   terminal:
   `xz -dc RikuGame-v<version>-arcs.img.xz | sudo dd of=/dev/sdX bs=4M oflag=direct conv=fsync`.
   This erases the card.
2. Put it in the ARC-S's first card slot and power on. The first start takes a
   little longer: it makes the games partition (`TORTOS`, exFAT) over the rest of
   the card and copies TortOS onto it.
3. Put the card in a computer and copy your games into `Roms/`, one folder per
   system: `NES`, `Famicom Disk System`, `SNES`, `Game Boy`, `Game Boy Color`,
   `Game Boy Advance`, `Master System`, `Game Gear`, `Genesis`, `Sega CD`, `32X`,
   `Saturn`, `TurboGrafx-16`, `TurboGrafx-CD`, `Neo Geo Pocket`, `Neo Geo Pocket Color`,
   `PlayStation`, `Arcade`, `ST-V`. Cartridges can stay zipped, one game per zip; CD games
   as `.chd` (or `.cue`/`.bin`); arcade games as FinalBurn Neo's zips; ST-V games as
   MAME-format zips. A game on
   several discs, named `(Disc 1)`, `(Disc 2)`…, becomes one game with its own
   `.m3u`, and the in-game menu's Disc row changes discs.
4. BIOS files go loose in `Bios/`:
   - Famicom Disk System: `disksys.rom`
   - Sega CD: `bios_CD_U.bin`, `bios_CD_E.bin`, `bios_CD_J.bin` (one per region)
   - TurboGrafx-CD: `syscard3.pce`
   - PlayStation: `scph5501.bin` (USA), `scph5500.bin` (Japan), `scph5502.bin`
     (Europe); PCSX ReARMed has its own fallback, but the real ones are better
   - Saturn: `sega_101.bin` (Japan) or `mpr-17933.bin` (USA, Europe), or either
     renamed `saturn_bios.bin`; one is required. The King of Fighters '95 and
     Ultraman cartridges: `mpr-18811-mx.ic1` and `mpr-19367-mx.ic1`
   - Arcade, Neo Geo: `neogeo.zip`
   - ST-V: `stvbios.zip`
   - Game Boy Advance runs without its BIOS; add `gba_bios.bin` for the original
     boot animation.
5. Optional, a second card in the other slot: one exFAT partition (we use 32 KB
   clusters: `mkfs.exfat -c 32K`) holding any of `Roms`, `Bios`, `Music`,
   `Audiobooks`, `Books`, `Overlays`, `Saves` and `.userdata/shared` (the library and save
   states) at its root, laid out as above. The ARC-S uses those from card 2, and
   keeps the system card for the system.

## Thanks and credits

None of this would exist without Eric Reinsmidt (TortOS, diatom, plastron), the
ROCKNIX team, and the dozens upon dozens of people who give their work to the
retro handheld hobby: overlay artwork, shaders, emulator cores and more. We've
tried to credit and document every source as thoroughly as we can. See TortOS's
[CREDITS.md](https://github.com/PitiBatou/TortOS/blob/arc-s/CREDITS.md) and
[THIRD-PARTY-LICENSES.md](https://github.com/PitiBatou/TortOS/blob/arc-s/THIRD-PARTY-LICENSES.md),
plastron's [THIRD-PARTY.md](https://github.com/PitiBatou/plastron/blob/arc-s/THIRD-PARTY.md) and
diatom's [THIRD-PARTY.md](https://github.com/PitiBatou/diatom/blob/arc-s/THIRD-PARTY.md) for what we hope
is a complete list of RikuGame's building blocks. If we missed you, please tell us.

RikuGame is not affiliated with or supported by the TortOS project. Please
report RikuGame problems here, not upstream.

## About AI

Last, and certainly not least: this project is entirely AI-coded, using Claude
Code. The Arc-S being a niche and somewhat old product, I had little hope to see 
new development for it. This  was the occasion to get familiar with these new tools. 
I understand and share many of the concerns around their use, and I'd rather be 
upfront about it than leave anyone guessing. If that's a dealbreaker for you, 
I understand and respect that.

From a novice's perspective, being able to iterate quickly and stay focused on
the user experience has felt like sorcery. One example: the screen showed
nothing at first, and the device has no serial port, so we debugged the boot
by counting the seconds between an LED's colour changes, with nothing but a USB
cable to work with.

Every change was tested by me on real hardware, and the commit history records
the AI's involvement throughout.
