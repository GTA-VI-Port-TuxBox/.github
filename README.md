# 🐧 GTA VI Port Tuxbox — Front-End & Prefix Setup

### 🌴 Linux Build | Loader Pair & Tooling | Linux (Proton)

<p align="center">
  <strong>🐧 GTA VI PORT TUXBOX 🐧</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

<p align="center">
  <strong>Prefix Setup • Loader Pair • Tooling Match • Linux Quirks</strong>
</p>

## 🔥 Overview

TUXBOX is the Linux-facing front-end of the port scene: a wrapper that carries the prefix, the launch arguments and the loader pair so none of it has to be typed into a terminal every session. On Windows the same job is done by hand, which is why a Linux setup without a wrapper drifts within a day.

The framing is narrow on purpose. The prefix is the whole thing — a fresh one per build, kept out of the game folder, with the runtime strings set so Wine reports something the build accepts. The loader comes after the menu, and gamescope wraps the result. Everything else is match and maintenance: which build string the wrapper pins, which menu or extender version will actually attach to it.

The trade is a dependency: the wrapper becomes the thing you keep working, and a change in it can look like a change in the game. Keep one unedited copy and the exact command line visible, because a black window after an update is almost always the wrapper rather than the build.

## 🐧 Prefix

- 🐧 **Isolated Prefix** — A per-build prefix under the wrapper folder, never the shared default. Copying a working one is faster and safer than rebuilding.
- 🎛️ **Runtime Strings** — The Wine identity strings are set to what the build accepts, which is the step that stops an early black window.
- 🧹 **Clean on Update** — A build change gets a fresh prefix from the copy, not an edited one.

## 🚀 Launch

- 🚀 **Menu-First Order** — The wrapper waits for the main menu before starting the loader. This is the single rule that clears most failures.
- 🖥️ **Gamescope Wrap** — The run is wrapped in gamescope with a fixed internal and cap, which is also what keeps pacing sane under Wine.
- 🧊 **Cold Cache Note** — First run compiles from empty and takes minutes. The wrapper logs when the pre-pass finishes.

## 🧰 Tooling

- 🧰 **Menu Match** — Menus are pinned to the build string the wrapper holds; another version opens empty.
- 🧩 **Extender Match** — The script extender follows the same rule and refuses a mismatched build outright.
- 🗂️ **Config Location** — Tool configs stay inside the wrapper folder, so a game update cannot wipe them.

## ⚠️ Quirks

- ⚠️ **Black Window** — Wrong runtime string or an early loader start. Rebuild the prefix from the copy before touching the build.
- 🔁 **Wrapper Drift** — A wrapper edited by hand behaves differently from a stock one. Keep the diff small and written down.
- 📉 **Removal Exposure** — The build is as removable as any other copy. Local pin, hashes kept.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — TUXBOX is a Linux front-end wrapping one
- **Platform:** Linux (Proton, gamescope), x64, wrapper-paired build
- **Category:** Build reference — prefix, launch, tooling
- **Release status:** Reference build
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the wrapper author

## 🔗 Download

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

gta vi port tuxbox, gta 6 tuxbox, gta vi linux frontend, tuxbox prefix, gta vi port loader linux, gta vi tuxbox install, gta vi port black window, gta vi tuxbox tooling

isolated prefix, runtime strings, menu-first order, gamescope wrap, cold cache

gta vi tuxbox download, gta 6 port linux wrapper, gta vi tuxbox quirks, gta vi port proton, gta vi tuxbox archive
