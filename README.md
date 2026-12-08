# Awesome 2D GameDev Free Tools

Curated list of free & freemium 2D game development tools (sprite sheet packers, tilemap editors, pixel art editors, SFX generators, engines) — English & 中文独立游戏免费工具导航.

> A neutral, practical reference for 2D indie developers. Tools are grouped by workflow stage with clear licensing/pricing notes (`Free`, `Open Source`, or `Freemium`).
> 本仓库整理了 2D 独立游戏开发常用免费与开源工具，涵盖像素画编辑、精灵表打包切片、瓦片地图、AI 动画辅助、游戏引擎与音效制作，并提供工程流水线指南与中文开发者速查表。

## Contents

- [1. Pixel Art & 2D Sprite Editors](#1-pixel-art--2d-sprite-editors)
- [2. Sprite Sheet Slicers, Packers & Calculators (Browser & Desktop)](#2-sprite-sheet-slicers-packers--calculators-browser--desktop)
- [3. 2D Tilemap & Level Editors](#3-2d-tilemap--level-editors)
- [4. AI-Assisted 2D Sprite Animation & Prompting](#4-ai-assisted-2d-sprite-animation--prompting)
- [5. Free 2D Game Engines](#5-free-2d-game-engines)
- [6. Free Sound Effects & Chiptune Music](#6-free-sound-effects--chiptune-music)
- [7. Engineering Guides & Open-Source Scripts](#7-engineering-guides--open-source-scripts)
- [8. 中文独立游戏开发者速查 (CN Indie Dev Quick Index)](#8-中文独立游戏开发者速查-cn-indie-dev-quick-index)

---

## 1. Pixel Art & 2D Sprite Editors

- **[LibreSprite](https://libresprite.github.io/)** — Open-source (GPLv2) animated sprite & pixel art editor forked from the last GPL release of Aseprite. Desktop (Windows, macOS, Linux).
- **[Piskel](https://www.piskelapp.com/)** — Free, open-source browser and desktop pixel art & sprite animation editor with live preview and PNG/GIF/spritesheet export.
- **[Pixilart](https://www.pixilart.com/)** — Free browser-based pixel art drawing and frame-by-frame animation platform with layer and palette support.
- **[Lospec Pixel Editor](https://lospec.com/pixel-editor/)** — Free, lightweight browser pixel editor integrated with Lospec community color palettes.
- **[GraphicsGale](https://graphicsgale.com/us/)** — Freeware Windows pixel art and sprite animation editor featuring onion skinning, palette control, and multi-format export.
- **[Aseprite](https://www.aseprite.org/)** *(Paid / Source-Available)* — Industry-standard pixel art & animation tool. Paid prebuilt binaries ($19.99), or [source-available](https://github.com/aseprite/aseprite) to compile yourself under its EULA (non-OSI license).

---

## 2. Sprite Sheet Slicers, Packers & Calculators (Browser & Desktop)

- **[FrameSprite Sprite Sheet Slicer & Packer](https://www.framesprite.com/tools/sprite-sheet)** ([中文站](https://cn.framesprite.com/tools/sprite-sheet)) — Free, no-login browser sprite sheet slicer, packer, and animation previewer. Supports grid/auto slicing, padding/extrusion, and frame-by-frame playback.
- **[FrameSprite Sprite Sheet Size Calculator](https://www.framesprite.com/tools/sprite-sheet-size-calculator)** — Free browser VRAM & grid dimension calculator for 2D texture atlases (power-of-two sizing, frame count, and memory footprint estimates).
- **[FrameSprite Sprite Animation Timing Calculator](https://www.framesprite.com/tools/sprite-animation-timing-calculator)** — Free browser FPS / millisecond frame-hold / cycle duration calculator for tuning walk, idle, and attack loops.
- **[Free Texture Packer](https://free-tex-packer.com/)** — Open-source (MIT) browser & desktop texture atlas packer with JSON, Unity, Phaser, PixiJS, and Cocos2d export formats.
- **[Leshy SpriteSheet Tool](https://www.leshylabs.com/apps/sstool/)** — Free browser sprite sheet packer & HTML5 canvas remapper supporting drag-and-drop packing and XML/JSON/CSS output.
- **[SpriteSheetMaker Splitter](https://spritesheetmaker.io/sprite-sheet-splitter?utm_source=github&utm_medium=outbound_pr&utm_campaign=active_hunt_202612)** — Free browser splitter for regular-grid sprite sheets. Exports individual PNG frames.
- **[TexturePacker](https://www.codeandweb.com/texturepacker)** *(Freemium)* — Desktop sprite sheet packer with a free Essential mode and paid Pro features (polygon trimming, advanced compression, CLI automation).

---

## 3. 2D Tilemap & Level Editors

- **[Tiled Map Editor](https://www.mapeditor.org/)** — Open-source (GPL/BSD) flexible 2D level and tilemap editor supporting orthogonal, isometric, and hexagonal maps, with native plugins for Godot, Unity, Phaser, and Defold.
- **[LDtk (Level Designer Toolkit)](https://ldtk.io/)** — Open-source (MIT) modern 2D level editor by the creator of *Dead Cells*, featuring auto-layer rules, entity placement, and clean JSON export.
- **[Ogmo Editor](https://ogmo-editor-3.github.io/)** — Open-source (MIT) lightweight, project-agnostic 2D level editor built for fast indie prototyping.
- **[FrameSprite 2D Tilemap Builder](https://www.framesprite.com/tools/tilemap-builder)** — Free browser tilemap builder for assembling, painting, and testing 2D tile grids directly in the browser without installation.

---

## 4. AI-Assisted 2D Sprite Animation & Prompting

- **[FrameSprite](https://www.framesprite.com/)** ([中文国内直连：帧灵 FrameSprite](https://cn.framesprite.com/)) *(Freemium)* — Single-image to transparent 2D character animation & engine-ready sprite sheets for Unity, Godot, and Cocos (30 free credits on sign-up, no card required).
  - Includes free **[Image to Prompt](https://www.framesprite.com/tools/image-to-prompt)** ([中文站](https://cn.framesprite.com/tools/image-to-prompt)) for extracting structured character/style descriptions from reference sprites.

---

## 5. Free 2D Game Engines

- **[Godot 4](https://godotengine.org/)** — Open-source (MIT) cross-platform 2D/3D engine with a dedicated pixel-accurate 2D renderer, `AnimatedSprite2D`, `TileMapLayer`, and GDScript/C# support.
- **[Phaser 3](https://phaser.io/)** — Open-source (MIT) HTML5 / TypeScript & JavaScript 2D game framework for browser and mobile WebView games.
- **[PixiJS](https://pixijs.com/)** — Open-source (MIT) fast WebGL/WebGPU 2D rendering engine ideal for custom browser games and interactive graphics.
- **[Defold](https://defold.com/)** — Free, source-available zero-royalty 2D-first game engine with small runtime footprints and built-in atlas/tilemap tools.
- **[LÖVE (Love2D)](https://love2d.org/)** — Open-source (zlib) Lua-based 2D game framework prized for fast iteration and game jams.
- **[Cocos Creator](https://www.cocos.com/en/creator)** — Free cross-platform 2D/3D engine (TypeScript) widely used in mobile, mini-game (WeChat/Douyin), and web deployments.
- **[GDevelop](https://gdevelop.io/)** — Open-source (MIT) event-driven no-code/low-code 2D game engine running in browser and desktop.

---

## 6. Free Sound Effects & Chiptune Music

- **[jsfxr](https://sfxr.me/)** — Open-source browser procedural retro SFX generator (jumps, lasers, coins, explosions) with WAV export.
- **[BFXR](https://www.bfxr.net/)** — Free classic retro sound effect synthesizer extending sfxr with extra waveforms and filters.
- **[ChipTone](https://sfbgames.itch.io/chiptone)** — Free browser & desktop procedural sound generator with visual envelope controls and preset randomization.
- **[Audacity](https://www.audacityteam.org/)** — Open-source (GPL) multi-track audio editor for trimming, normalizing, looping, and converting game SFX/BGM.
- **[LMMS](https://lmms.io/)** — Open-source (GPL) cross-platform DAW with built-in chiptune/synth plugins (NES, Game Boy, SID-style sounds).

---

## 7. Engineering Guides & Open-Source Scripts

- **[2D Sprite Sheet Pipeline Guide (`Unity C# Postprocessor`, `Godot 4 Checklist`, `Python Alpha-Bleed`)](https://github.com/2017303100/2d-sprite-sheet-pipeline-guide)** — Open-source import scripts, alpha-bleed edge dilation utilities, and engine checklists for crisp 2D sprites.
- **[Why AI-Generated 2D Sprite Sheets Look Broken in Unity & Godot](https://dev.to/member_ecae9f8e/why-ai-generated-2d-sprite-sheets-look-broken-in-unity-godot-and-4-engineering-fixes-that-made-16jc)** — Breakdown of common sprite-sheet failure modes (half-pixel drift, fringe halos, inconsistent pivots, non-uniform grids) and 4 concrete engineering fixes.
- **[Godot 4 2D Sprite Sheet Pipeline Guide](https://dev.to/member_ecae9f8e/godot-4-2d-sprite-sheet-pipeline-fixing-blurry-pixels-foot-sliding-pivots-and-loop-jitter-in-3jho)** — Practical Godot 4 workflow for fixing blurry pixel filtering, foot sliding, pivot offsets, and animation loop jitter.

---

## 8. 中文独立游戏开发者速查 (CN Indie Dev Quick Index)

面向国内网络环境的 2D 独立游戏免费工具与直连入口速查：

| 类别 | 工具名称 | 免费/开源协议 | 核心用途 | 直达链接 |
| :--- | :--- | :--- | :--- | :--- |
| **AI 角色动画** | 帧灵 FrameSprite | 注册送 30 积分（免绑卡） | 单图生成透明 2D 角色动作与引擎精灵表（Unity/Godot/Cocos） | [cn.framesprite.com](https://cn.framesprite.com/) |
| **精灵表切片/打包** | 帧灵精灵表工具 | 完全免费（免登录浏览器端） | 精灵表切图、自动打包、间距填充与帧动画预览 | [cn.framesprite.com/tools/sprite-sheet](https://cn.framesprite.com/tools/sprite-sheet) |
| **图生提示词** | 帧灵 Image to Prompt | 完全免费 | 从参考角色图提取结构化英文提示词 | [cn.framesprite.com/tools/image-to-prompt](https://cn.framesprite.com/tools/image-to-prompt) |
| **2D 游戏引擎** | Godot 4 | 开源免费 (MIT) | 轻量级 2D/3D 引擎，原生像素渲染与 TileMap 支持 | [godotengine.org](https://godotengine.org/) |
| **2D 关卡地图** | Tiled Map Editor | 开源免费 (GPL/BSD) | 通用 2D 瓦片地图编辑器，主流引擎全支持 | [mapeditor.org](https://www.mapeditor.org/) |
| **像素画编辑** | LibreSprite | 开源免费 (GPLv2) | 经典开源像素画与逐帧精灵动画编辑器 | [libresprite.github.io](https://libresprite.github.io/) |
| **图集打包** | Free Texture Packer | 开源免费 (MIT) | 跨平台桌面/网页精灵图集打包器 | [free-tex-packer.com](https://free-tex-packer.com/) |
| **复古音效** | jsfxr | 开源免费 | 浏览器一键生成跳跃/射击/拾取等 8-bit 音效 | [sfxr.me](https://sfxr.me/) |
| **工程流水线** | 2D Sprite Sheet Pipeline Guide | 开源脚本与清单 | Unity C# 后处理脚本、Godot 4 检查清单、Python 边缘溢色修复 | [GitHub 仓库](https://github.com/2017303100/2d-sprite-sheet-pipeline-guide) |

---

## Contributing

Suggestions for genuinely free or open-source 2D game development tools are welcome via Pull Request or Issue. Please include the tool's official URL, license/pricing model, and a concise neutral description.
