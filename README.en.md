# Codex Shallows · 浅海

Interactive WebGL live wallpapers, themes, and skins for **OpenAI Codex Desktop** (ChatGPT Desktop) on **macOS**. Fish swim along sunlit coral reefs while the water stays calm under your cursor. Click once, and a ripple spreads across the surface as nearby fish gather toward it.

[简体中文](README.md) · **English** · [**Live Demo (Try in Browser)**](https://sokuse.github.io/codex-shallows/)

[Install from Source](#install-from-source) · [Scene Library](#scene-library) · [Display Modes](#two-display-modes) · [Create a Scene](SCENES.md) · [MIT License](LICENSE)

![Interactive preview of Codex Shallows in a light Codex window; clicking creates a ripple that draws small fish closer](docs/preview/codex-shallows.gif)

**Overlay Mode · Light** — Rendered live by Codex Shallows. Projects and messages shown above are fictional demo placeholders.

[View GIF](docs/preview/codex-shallows.gif) · [Light Screenshot](docs/preview/codex-light.jpg) · [Dark Screenshot](docs/preview/codex-dark.jpg) · [Try All 9 Scenes Online](https://sokuse.github.io/codex-shallows/)

| Coral Shallows (珊瑚浅海) | Aurora Night (极光之夜) | Sunset Mist (日落山岚) |
| :---: | :---: | :---: |
| ![Coral Shallows with silver fish and sea turtles gliding over reefs](docs/preview/shallows.gif) | ![Aurora Night with shooting stars over snowy peaks](docs/preview/aurora.gif) | ![Sunset Mist with birds flying through warm haze](docs/preview/evening.gif) |
| Click the water to draw fish to the ripple | Click the sky to send a shooting star | Click the hills to lift a flock of birds |

| Moonlit Tide (月白潮生) | Apricot Dunes (杏沙长风) | Ringed Letter (星环来信) |
| :---: | :---: | :---: |
| ![Moonlit Tide with moonlight shimmering over ocean waves](docs/preview/tide.gif) | ![Apricot Dunes with golden sand drifting along ridges](docs/preview/dunes.gif) | ![Ringed Letter with an icy blue ringed planet](docs/preview/orbit.gif) |
| Click to spread silver ripples | Click to lift a wisp of golden sand | Click to spark a four-point star |

| Quack Wave (鸭力山大) | Cat Toaster (猫面包机) | Moo Abduction (牛顿请假) |
| :---: | :---: | :---: |
| ![Sunglasses duck riding ocean waves](docs/preview/quack.gif) | ![Cat toast on a gingham tablecloth](docs/preview/toast.gif) | ![UFO and cow in a meadow](docs/preview/moo.gif) |
| Click to summon a rubber duck | Click to flip the cat toast with crumbs | Click for the UFO to beam up the cow for 2 seconds |

An independent open-source community project, not affiliated with OpenAI. The repository distributes source code only and builds natively on your Mac—no Apple Developer account, Developer ID certificate, Node.js, Homebrew, API key, or paid service required.

## Install from Source

Requires **macOS 14 or later**, [Apple Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools), and a WebGL 2 capable GPU. Verified on Apple Silicon Macs (builds for your host architecture; Intel Macs have not been tested on hardware).

1. If you do not already have Xcode or Command Line Tools installed, run:

   ```bash
   xcode-select --install
   ```

2. Clone and install. The installer compiles a native Swift app locally with ad-hoc signing and copies it to `~/Applications`—no `sudo`, Node.js, or Homebrew needed:

   ```bash
   git clone https://github.com/sokuse/codex-shallows.git
   cd codex-shallows
   bash scripts/install.sh
   ```

   Alternatively, click **Code → Download ZIP** on GitHub, unzip it, and run `bash scripts/install.sh` inside the extracted folder.

3. Open the ChatGPT / Codex desktop app first, then launch Shallows:

   ```bash
   open "$HOME/Applications/浅海 · Codex.app"
   ```

   Pick a scene in the gallery and click **在 Codex 中查看** (View in Codex). Closing the gallery keeps the background running; click the fish icon in the macOS menu bar to switch scenes, pause, or quit.

Want to test the scenes locally without starting Codex? Run:

```bash
swift -swift-version 5 scripts/assemble.swift
open 场景库.html
```

Or try the [online browser demo](https://sokuse.github.io/codex-shallows/) directly with zero installation.

## Scene Library

Includes **9 interactive live wallpapers**. Browse them with the arrows above the thumbnails or via the menu bar fish icon. Toggle **原景 / Codex 效果** (Original / Codex View) in the top-right corner of the preview to check readability before applying.

![Local Scene Library studio UI](主界面.png)

- **Zero distraction while working** — Moving the pointer, scrolling, holding, or dragging to select text never triggers ripples. A single clean click creates a gentle ~1.2s ripple that does not stack on rapid clicks, and click interaction can be toggled per scene.
- **Per-scene tuning & power saving** — Opacity/intensity, animation speed, density, and click effects are saved per scene. Eco mode lowers the target frame rate from 30 fps to 15 fps.
- **Custom local photos** — Click **导入图片** (Import Photo) to use any JPEG, PNG, HEIC, or WebP up to 30 MB with subtle floating light particles. Removing a photo deletes only the app's copy, leaving your original untouched.

## Two Display Modes

| Mode | How to Enter | Best For |
| --- | --- | --- |
| Overlay Mode (窗口模式) | Open Codex first, then open Shallows | No restart needed; softer tint. Click-through transparent window that hides when switching to other apps. |
| In-App Background (应用内背景) | Quit ChatGPT / Codex completely, then choose "Launch Codex with Native Background" from the menu bar fish icon (or launch Shallows first) | Richer colors rendered behind text and composer. Relies on the desktop app's DOM structure, so upstream updates may affect compatibility. |

Overlay mode matches the foreground client by bundle identifier and window size, so it may also appear on other main views of the same client. **Clicking existing UI buttons still activates them**—try interactive ripples on empty areas or inside the preview pane.

![Dark mode in-app background preview showing coral shallows behind a translucent Codex conversation](docs/preview/codex-dark.jpg)

### Permissions & Privacy

- Overlay mode reads window bounds, cursor coordinates, and click event counts only—it never captures screen pixels or logs keystrokes. In-app mode inspects page layout and light/dark theme only and never stores conversation text.
- **Before launching**: when Codex is not running, Shallows starts the desktop client via a local private DevTools pipe (no open TCP debugging port) to inject the scene without modifying the official `.app` bundle or code signature. Only build code you trust.
- To stick strictly to the standalone overlay window without auto-launching Codex, start Codex first or run `open "$HOME/Applications/浅海 · Codex.app" --args --overlay-only`.
- Everything renders locally offline. Imported photo copies live in `~/Library/Application Support/Shallows/Scenes/`, and preferences use the domain `local.codexocean.shallows`. No login item is registered.

## Build Your Own Scene

Copy the runnable [Morning Mist example](examples/mist) to start:

```bash
test -e src/scenes/mist || cp -R examples/mist src/scenes/mist
swift -swift-version 5 scripts/assemble.swift
open 场景库.html
```

Each scene has two files: [scene.json](examples/mist/scene.json) for metadata/controls and [scene.mjs](examples/mist/scene.mjs) for rendering and click interaction. New folders are discovered automatically on build. See [SCENES.md](SCENES.md) for the full guide.

## Update & Uninstall

- **Update**: Quit Shallows from the menu bar, run `git pull --ff-only`, then run `bash scripts/install.sh`. Your imported photos and preferences are preserved.
- **Uninstall**: Quit Shallows and move `~/Applications/浅海 · Codex.app` to Trash.

## License & Credits

Thanks to [@Kindness-7](https://github.com/Kindness-7) for contributing [Moonlit Tide, Apricot Dunes, and Ringed Letter](https://github.com/sokuse/codex-shallows/pull/1) as well as [Quack Wave, Cat Toaster, and Moo Abduction](https://github.com/sokuse/codex-shallows/pull/2).

Released under the [MIT License](LICENSE). See [assets/ARTWORK.md](assets/ARTWORK.md) for artwork provenance and prompts. Design and technical research referenced [Code-Codex](https://github.com/Rice-dog/code-codex), [Codex Dynamic Skin](https://github.com/CCDawn/Codex-Dynamic-Skin), [Oceanic](https://github.com/ProximaD/oceanic), [Fishtank](https://github.com/wayneyip/fishtank), and [codex-more-details](https://github.com/Mygod/codex-more-details).
