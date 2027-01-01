# Unity UI Toolkit Design System

[![Unity](https://img.shields.io/badge/Unity-6000.0%2B-black?logo=unity&logoColor=white)](https://unity.com)
[![By Exceptionly](https://img.shields.io/badge/by-Exceptionly-FF2A17)](https://exceptionly.com/open-source/unity-ui-toolkit-design-system/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Live demo](https://img.shields.io/badge/demo-live-22C55E)](https://open.exceptionly.com/unity-ui-toolkit-design-system/)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Stars](https://img.shields.io/github/stars/sinanata/unity-ui-toolkit-design-system?logo=github)](https://github.com/sinanata/unity-ui-toolkit-design-system/stargazers)

A drop-in **design system for Unity 6 UI Toolkit** (UIDocument/PanelRenderer + UXML + USS). Tokens, components, icons, mobile responsiveness, and a runtime helper — all themed dark, all keyboard-and-touch-ready, all editable from one stylesheet. Works both on flat screens and, on Unity 6000.5+, in world space: the same components render on 3D surfaces, and the live showcase ships a walkable world-space gallery to prove it. Open-sourced as part of a small giving-back set of Unity tools — alongside the [Voronoi mesh fracturer](https://github.com/sinanata/unity-mesh-fracture), the [3D-to-sprite baker](https://github.com/sinanata/unity-3d-to-sprite-baker), the [prefab-thumbnail renderer](https://github.com/sinanata/unity-prefab-thumbnail-renderer), and the [cross-platform build orchestrator](https://github.com/sinanata/unity-cross-platform-local-build-orchestrator).

<blockquote>
<a href="https://exceptionly.com/open-source/unity-ui-toolkit-design-system/"><img src="docs/exceptionly.png" align="left" width="70" height="70" hspace="12" alt="Exceptionly"></a>
Made by <strong><a href="https://exceptionly.com/">Exceptionly</a></strong>, an indie game studio, for its own games. Every menu, HUD, lobby and store screen in <strong><a href="https://leapoflegends.com/">Leap of Legends</a></strong> (free, with cross-play on <a href="https://store.steampowered.com/app/2269500/">Steam</a>, the <a href="https://apps.apple.com/us/app/leap-of-legends/id6761757484">App Store</a> and <a href="https://play.google.com/store/apps/details?id=com.exceptionly.leapoflegends">Google Play</a>) is built on it, and <strong><a href="https://geometrytd.com/">Geometry TD</a></strong> uses it, too. What it does, what it doesn't and the demo, on one page: <a href="https://exceptionly.com/open-source/unity-ui-toolkit-design-system/">exceptionly.com/open-source</a>.
</blockquote>

> **🎉 Our bug report became a Unity engine fix.** While putting GPU materials on world-space panels we traced a WebGL crash (`GfxDevice::CopyBufferRanges: range reads out of bounds`) to one line in Unity's UI geometry updater, [reported it with the root cause and a suggested fix](https://discussions.unity.com/t/webgl-6000-5-2f1-ui-toolkit-staged-updater-under-sizes-its-staging-buffer-copybufferranges-reads-out-of-bounds-on-large-single-frame-restyles/1731377), and shipped a build-machine patch in the meantime. Unity's UI Toolkit team took it as [**UUM-151098**](https://issuetracker.unity.com/issues/24430/webgl-crash-when-consolidated-range-is-larger-than-the-sum-of-individual-ranges) and fixed it in **Unity 6000.6.2f1** and **6000.7.0b1**, the way the report proposed. What goes wrong and what to do in every version of Unity, in plain words: [CopyBufferRanges: range reads out of bounds](https://exceptionly.com/blog/unity-webgl-copybufferranges-range-reads-out-of-bounds/). On those editors world-space materials just work in WebGL, no patch and no flag; on 6000.5 (Won't Fix upstream) [`Tools/UirStagingPatch`](Tools/UirStagingPatch/README.md) still has you covered. Thank you, Unity.

> **Using an AI coding assistant?** This repo ships an [`AGENTS.md`](AGENTS.md) and an [`llms.txt`](llms.txt) so Copilot, Cursor, Codex, and Claude Code use the `ds-` classes and tokens correctly instead of guessing.

> **Using Unreal?** There is an Unreal version of the same approach from the same author: [unreal-umg-design-system](https://github.com/sinanata/unreal-umg-design-system)

---

## Contents

- [Live showcase](#live-showcase)
- [Why this exists](#why-this-exists)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Fonts](#fonts)
- [Materials](#materials)
- [Mobile](#mobile)
- [Icons](#icons)
- [Architecture](#architecture)
- [Components reference](#components-reference)
- [What makes this robust](#what-makes-this-robust)
- [Contributing](#contributing)
- [Credits & support](#credits--support)
- [Licence](#licence)

## Live showcase

[![UI Toolkit Design System — interactive web showcase. Hover or tap to inspect, toggle day/night, click classes to copy.](docs/screenshots/design_system_showcase.gif)](https://open.exceptionly.com/unity-ui-toolkit-design-system/)

**[Open the interactive web demo →](https://open.exceptionly.com/unity-ui-toolkit-design-system/)** (click the gif, too)

Hover (desktop) or tap (mobile) any component to surface its **selector chain** — every parent class on the way down to the leaf, plus the leaf's class list ready to copy. Click the classes line to copy to clipboard. Toggle day / night in the COLORS section header and the whole tree retheme over 240 ms via the var() cascade. Slim themed scrollbar throughout, mobile flip below 768 px.

**World-space gallery (Unity 6000.5+).** The switch under the hero flips the showcase from the flat page into a walkable 3D corridor where every section hangs on the walls as a live world-space panel: same UXML, same USS, fully interactive (type in the inputs, flip the toggles, pick a codigrate theme from inside the gallery and every exhibit re-paints). Walk with W/A/S/D or the arrow keys, hold right-mouse or use Q/E to look, click anything, Esc or the Screen Space tab to exit. On touch devices two on-screen sticks handle walking and looking, so taps stay reserved for the components. Built on `PanelRenderer` + world-space `PanelSettings` with one panel per section, and driven by the same `DesignSystemBehaviour` backends the drop-in ships. (`UIDocument` can host world-space UI too; the showcase uses `PanelRenderer` because it is Unity's go-forward native renderer for UI Toolkit, and its reload-callback model fits one procedural panel per section.)

**External theme provider.** The COLORS section also ships a dropdown of 12 [Codigrate](https://codigrate.com) IDE themes (Sequoia, Sakura, Tokyo, Paris, …) plus a `Randomize colors` button. Each of the twelve is baked into a `ThemeData` asset at build time, so picking one adds **one stylesheet** to the panel root and the `var()` cascade repaints the tree — which is why `:hover`, `:disabled` and `:checked` re-theme along with everything else. The DS USS stays the single source of truth for spacing, radii, transitions, and layout; only the colours flow from the external source. The day / night toggle is suppressed while a third-party palette is active (codigrate carries its own `appearance` field) and re-enabled when you select `Design System default`. `Randomize` generates an HSV-driven palette in the toggle's current mood for try-until-you-like-it exploration — and it is the one palette that *cannot* be an asset, because it is invented at runtime and Unity cannot compile a stylesheet from a string in a player build, so it alone is stamped inline onto every element. The THEMING section prints the live USS of whichever theme you have picked. See [CHANGELOG `[1.4.7]`](CHANGELOG.md#147--2026-07-13) for the mechanics and [`[1.4.0]`](CHANGELOG.md#140--2026-05-16) for the colour coverage matrix.

Build the demo locally any time:

```powershell
git clone --recurse-submodules https://github.com/sinanata/unity-ui-toolkit-design-system
# or, after a plain clone: git submodule update --init --recursive
.\Tools\Build\Build-Showcase.ps1 -Serve
```

Serves at `http://localhost:3000`. The build flow lives in a shared [cross-platform orchestrator](https://github.com/sinanata/unity-cross-platform-local-build-orchestrator) vendored as a submodule at `Tools/.orchestrator/`. See [`Tools/Build/README.md`](Tools/Build/README.md) for daily usage — no cloud builds, no Unity license secret, entirely local.

The showcase covers 36 sections: colors (with the theme provider), typography, typeface, font weights, multilingual, buttons, icons, inputs, tabs & filters, tabbed panels, vertical tabs, game meters, animal card, animal detail, navigation, badges & labels, toggles & checks, sliders, modals / panels, toasts, empty states, tooltip, drag & drop, bottom sheet, confirm dialog, quantity stepper, pagination, loading states, notification badge, avatar, drawers, scrollbars, auto-hiding scrollbar, theming — every one of them browsable flat or hung on the world-space gallery walls.

---

```
.ds-btn ds-btn--primary       →  rounded green CTA, hover/press/disabled built in
.ds-input    .ds-search       →  text fields with leading-icon slot + placeholder
.ds-tab      .ds-tabs         →  segmented strip with .is-active state
.ds-toggle   .ds-check        →  iOS-style switch + square checkbox (auto-knob via runtime)
.ds-modal    .ds-toast        →  overlays with header / body / actions slots
.ds-icon ds-icon--paw         →  60+ SVG icons, parent-state-driven tints
.mobile .ds-…                 →  one-class layout flip for touch targets
.theme-light                  →  add to .ds-root — every var(--color-*) re-paints, animated
```

## Why this exists

UI Toolkit ships great primitives but no design language. Every project re-invents tokens, button hierarchy, input shells, mobile breakpoints, modal scaffolding, and an icon system — usually inconsistently across screens, usually as a side-project of the actual game/app. This repo is that work, finished, kept evergreen by [a real shipping product](https://leapoflegends.com).

What you get on day one:

- **A dark-themed token palette** — primary / secondary / tertiary / warning / danger / surface stack, all referenced via `var(--color-...)`. Swap one token, the whole UI follows. The showcase ships a `.theme-light` override under `Assets/Showcase/Resources/ShowcaseTheme.uss` so you can see the cascade animate to a light palette in real time.
- **42 ready components** — buttons (5 variants × 4 states + icon + sizes), inputs (text / textarea / search / dropdown), tabs and view toggles, toggles, checkboxes, radios, sliders + range, meters, progress, scrollbars, drag & drop, cards (plain / animal / detail), carousels, info rows, modals, dialogs, sheets, drawers, tooltips, toasts, badges, chips, tags, avatars, notification dots, navigation (side / rail / bottom / profile), pagination, steppers, empty states, skeleton loaders, spinners, icons.
- **121 SVG icons** — the original UI set (arrows, chevrons, status glyphs, action icons, cosmetics) plus a gaming pack: hardware (gamepad, joystick, d-pad, arcade, cartridge, console, handheld, VR headset), combat and gear (sword, axe, bow, hammer, pickaxe, helmet, bomb), fantasy and adventure (castle, crown, gem, ghost, portal, potion, robot, wand, treasure, map, compass), and progression (trophy, medal, leaderboard, star, coin, dice, cards). White-fill SVGs that tint via `-unity-background-image-tint-color` so the same artwork serves passive / hover / active / muted states.
- **Themes are assets, not code.** A `ThemeData` holds every token, bakes them into a real stylesheet stored inside the asset, and a `ThemeApplier` adds that one sheet to your panel root. The `var()` cascade repaints the whole tree, so `:hover`, `:disabled` and `:checked` re-resolve on their own — no per-component work, and nothing to keep in sync when you add a component. `Dark` and `Light` ship ready to apply; author your own in `Design System > Theme Configurator`, which previews live against real components. Scope a theme to `:root` for the whole panel, or to a class like `.theme-night` so two themes can live side by side.
- **One `.mobile` class** — add it to your screen root to flip every spacing token, tap target, and dropdown to touch-friendly sizes. Same UXML, same USS, two layouts.
- **A runtime helper with two backends** — a generic `DesignSystemBehaviourBase<TComponent>` with concrete components for `UIDocument` and `PanelRenderer` (Unity 6000.5+). Both host flat or world-space UI; the showcase uses `PanelRenderer` for its world-space gallery because it is Unity's go-forward native renderer for UI Toolkit, while `UIDocument` now sits under UI Toolkit > Legacy yet stays fully supported. It auto-attaches in every scene, injects toggle knobs (Unity's `Toggle` doesn't render the iOS-style sliding pill on its own), drives spinner rotation (USS transitions can't loop), animates skeleton shimmer, and wires drag & drop.
- **Slim themed scrollbars** — 8 px-wide pill thumb in `var(--color-border-strong)` that brightens on hover, scoped to `.ds-root` so it doesn't leak into editor windows. Auto-themes with the rest of the system.

## Requirements

| Requirement | Notes |
| --- | --- |
| **Unity 6** (6000.x or newer) | Uses Unity 6 USS additions (`@import`, `background-size`, `-unity-background-image-tint-color`, parent-state cascades). Earlier versions partially work but components like the checkbox icon shrink rule rely on Unity 6 `background-size`. |
| **Unity 6000.5+** (optional) | Only for the `PanelRenderer` backend and the showcase's world-space gallery: both compile out on older editors behind `UNITY_6000_5_OR_NEWER`, so the flat-screen path still works everywhere. This repo's host project sits on 6000.6.7f1. |
| `com.unity.ui` (UI Toolkit) | Built-in module — already enabled by default in Unity 6. |
| `com.unity.modules.vectorgraphics` | Built-in module in Unity 6 — already enabled by default. The standalone `com.unity.vectorgraphics` *package* is not required; Unity 6's engine ships the SVG ScriptedImporter (`fileID: 12408`) directly. The repo ships `.meta` files for every icon preset to `svgType: 3` (Texture) so they import correctly on first open. |

No other external dependencies. No NuGet, no asmdef requirements, no editor scripts.

## Installation

The design system is a single folder you drop into your project's `Assets/`:

```
your-unity-project/
└── Assets/
    └── DesignSystem/                  ← drop the whole folder
        ├── package.json               ← also consumable as a UPM package
        ├── Resources/
        │   ├── UI/Styles/DesignSystem/    ← the 14 USS files
        │   ├── UI/Themes/                 ← Dark + Light, ready to apply
        │   └── Textures/Icons/            ← 121 SVG icons
        ├── Runtime/
        │   ├── Behaviour/
        │   │   ├── DesignSystemBehaviourBase.cs     ← generic behaviors (knobs, spinners, shimmer, drag & drop, dropdown menus)
        │   │   ├── UIDocument/                      ← auto-attach backend for flat screens
        │   │   └── PanelRenderer/                   ← auto-attach backend for world-space panels (6000.5+)
        │   └── Theme/
        │       ├── Data/ThemeData.cs                ← ScriptableObject that stores every design token
        │       └── Applier/                         ← ThemeRuntime + ThemeApplier (UIDocument / PanelRenderer)
        └── Editor/
            ├── EditorHelpers.cs                     ← stylesheet-attach menu helper
            └── Theme/                               ← Theme Configurator, baker, built-in presets
```

**Option A — copy files:**

```powershell
# From your Unity project root, on Windows or macOS:
git clone https://github.com/sinanata/unity-ui-toolkit-design-system ../design-system-src
cp -r ../design-system-src/Assets/DesignSystem Assets/DesignSystem
```

**Option B — git submodule (recommended for keeping the system updated):**

The submodule must live **outside** `Assets/` and the drop-in folder gets linked into `Assets/DesignSystem`. Putting the submodule directly under `Assets/` would make Unity import this repo's host project (`Assets/Showcase/`, `Assets/Editor/`, `Assets/WebGLTemplates/`) into the consuming project — and a symlink alongside that would produce duplicate-GUID errors.

```bash
cd your-unity-project
git submodule add https://github.com/sinanata/unity-ui-toolkit-design-system Vendor/unity-ui-toolkit-design-system
```

Then create an OS-level link from `Assets/DesignSystem` to the vendored copy:

```powershell
# Windows — directory junction (no admin / Developer Mode required)
cmd /c mklink /J Assets\DesignSystem Vendor\unity-ui-toolkit-design-system\Assets\DesignSystem
```

```bash
# macOS / Linux — symbolic link
ln -s ../Vendor/unity-ui-toolkit-design-system/Assets/DesignSystem Assets/DesignSystem
```

Add the link itself to your `.gitignore` so each contributor re-creates it after their first clone (the link path is per-OS and per-clone state — junctions can't roundtrip through git, and symlinks don't roundtrip cleanly across Windows / *nix):

```gitignore
# Per-clone link to the vendored design system
Assets/DesignSystem
Assets/DesignSystem.meta
```

> **Working example:** [unity-mesh-fracture](https://github.com/sinanata/unity-mesh-fracture) consumes the design system this way — see the "Cloning this demo project" section of its README for the end-to-end recipe.

**Option C — via git URL:**

Unity's Package Manager supports Git URLs directly. Add the design system as a package using one of these two methods:

- **Add to `Packages/manifest.json`:**
  ```json
  {
    "dependencies": {
      "com.sinanata.designsystem": "https://github.com/sinanata/unity-ui-toolkit-design-system.git?path=/Assets/DesignSystem"
    }
  }
  ```

- **Or use the Package Manager window:** go to **Window → Package Manager → ＋ → "Add package from git URL..."** and paste:
  ```
  https://github.com/sinanata/unity-ui-toolkit-design-system.git?path=/Assets/DesignSystem
  ```

This installs the design system as an immutable package under `Packages/com.sinanata.designsystem/` — ideal for projects that prefer package-manager workflows and don't need to edit the system source.

**Option D — from OpenUPM:**

```bash
openupm add com.sinanata.designsystem
```

New versions then show up in the Package Manager. The [package's page on OpenUPM](https://openupm.com/packages/com.sinanata.designsystem/) also has the way without the command line.

After Unity reimports, every screen with a UIDocument can opt into the system by attaching the master stylesheet:

```xml
<ui:UXML xmlns:ui="UnityEngine.UIElements">
  <Style src="project://database/Assets/DesignSystem/Resources/UI/Styles/DesignSystem/DesignSystem.uss" />

  <ui:VisualElement class="ds-root">
    <ui:Button text="Get started" class="ds-btn ds-btn--primary" />
  </ui:VisualElement>
</ui:UXML>
```

That's it. The runtime auto-attaches to every UIDocument; no per-screen wiring needed.

## Quick start

```xml
<!-- A login form, fully styled, no inline CSS -->
<ui:VisualElement class="ds-root" style="padding: 24px;">

  <ui:Label text="Sign in" class="ds-h2" style="margin-bottom: 16px;" />

  <ui:VisualElement class="ds-search" style="margin-bottom: 8px;">
    <ui:VisualElement class="ds-icon ds-icon--sm ds-icon--user ds-search__icon" />
    <ui:TextField class="ds-search__field" />
  </ui:VisualElement>

  <ui:TextField class="ds-input" style="margin-bottom: 16px;" password="true" />

  <ui:VisualElement class="ds-row" style="justify-content: space-between; margin-bottom: 16px;">
    <ui:Toggle class="ds-check" />
    <ui:Label text="Remember me" class="ds-body-1" />
  </ui:VisualElement>

  <ui:Button text="Sign in" class="ds-btn ds-btn--primary ds-btn--block" />

</ui:VisualElement>
```

Set `searchField.textEdition.placeholder = "Username"` from C# and you have a complete, themed, mobile-ready form in 12 lines of UXML.

## Fonts

**Design System > Google Fonts.** Search any of 2045 families, pick your weights, import. You get one `FontAsset` per weight, a wired weight table, and a stylesheet:

```xml
<Style src=".../DesignSystem.uss" />
<Style src=".../DsFonts/Inter/Inter.uss" />   <!-- after DesignSystem.uss -->
```

That is the whole setup. `-unity-font-definition` is inherited, so one declaration on `.ds-root` reaches every text element under it.

**Real bold, out of one file.** Point Unity's own Font Asset Creator at Inter, Roboto or any Noto family and you get *one weight* — those families ship as a single variable font, and FreeType opens one at its default instance. The importer reads the font's `fvar` table instead and pulls out every named instance, so an 850 KB file yields nine typefaces with genuinely different outlines. It wires each face's `fontWeightTable`, which means every `-unity-font-style: bold` rule already in the design system starts resolving to the family's *real* Bold instead of a synthetically dilated Regular. All 42 components, no changes.

USS has no `font-weight` property, so the in-between weights get a class each — and the type ramp finally lands where it was always specified: `.ds-h3` on true SemiBold, `.ds-caption` on true Medium.

```xml
<ui:Label text="SemiBold" class="ds-body-1 ds-weight-600" />
```

**Multilingual, honestly.** Give a family a fallback chain and it covers Arabic, Hebrew, Devanagari, Thai, CJK and the rest. Scripts that must be *shaped* to be readable — Arabic letters *join*, Arabic and Hebrew lay out right-to-left, Devanagari clusters reorder — need Unity's advanced text generator, and `DsFonts` picks it per line: shaping scripts get the advanced generator, everything else (Latin, CJK) the standard one. It writes the choice inline, from the content, so you don't manage it.

The trap it exists to close: with no chain, Unity quietly serves missing glyphs from an **OS font** — Arabic becomes Arial, Japanese becomes Microsoft YaHei. Your multilingual UI looks perfect in the Editor and renders as empty boxes in a WebGL build, with no warning in either place. `DsFonts.Coverage` resolves through the explicit chain only and never asks the OS, so what it reports is what a *build* does.

**Fetch any of ~2000 families at runtime, in a browser** — `DsGoogleFonts.Load` downloads a family from the `google/fonts` repo and builds a live typeface, weights and all. And a downloaded font is **shaped like any other**: fetch Cairo and you get Arabic in Cairo, joined; fetch Noto Sans JP and you get kanji. Full detail — the shaping trick, Han unification, why the chain's order is load-bearing, and what to bundle vs fetch — in [docs/FONTS.md](docs/FONTS.md).

## Materials

Real GPU surfaces for UI Toolkit — stock, linework, depth, engraved lettering — rendered by a custom shader per element. Needs **Unity 6000.5+** (it is built on `style.unityMaterial`); on 6000.0–6000.4 the rest of the design system is unaffected.

```xml
<ui:Button text="Get started" class="ds-btn ds-fx-blueprint ds-fx-text-carve" />
```

```csharp
DsFx.ApplyMarkers(root);   // that button is now a blueprint plate with engraved lettering
```

Or material-theme a whole screen, which is the interesting one:

```csharp
DsFxManager.ActiveTheme = DsFxThemeColors.FromThemeData(myTheme);  // or null for native hues
DsFxTheme.Apply(root, DsFxBlueprintFamily.Family, "cyanotype");    // post-layout
```

`DsFxTheme` knows what these components *are* — that a `ds-btn` is a board standing proud, a `ds-input`'s inner box a tray carved into the panel, a slider's rail furniture and its dragger the control. It puts every element on a four-rung tone ladder (page, panel, plate, well) and enforces the readability rules, first among them that **body text is never material**: every text element gets an ink chosen for the tone it actually rides. Semantic color survives a chroma gate, so a danger button becomes red-stained blueprint rather than losing its meaning.

**The whole runtime is one float per frame.** Every animation — idle, hover, press, click, entrance — is a pure function of a global clock evaluated against tuples stamped at event time. There is no per-element update and no repaint scheduling, so a screen full of animating materials costs the CPU nothing between events. Pin the clock and rendering becomes reproducible to the byte.

**One family ships — `blueprint` — plus the engine to write your own.** That is deliberate: the engine is the point. A family is a shader plus a registration:

```csharp
DsFxRegistry.Register(new DsFxFamily("moss", "Hidden/MyGame/Moss", "Shaders/Moss", variants));
// ds-fx-moss--spring now works in UXML, and DsFxTheme.Apply themes a whole screen in it.
```

Every skinned element is one extra draw call — materials are hero treatment, not wallpaper. The abilities, the grammar, a copy-paste family skeleton, and the rules that cost a day if you skip them (the descendant contract, the FXC crash) are in [docs/MATERIALS.md](docs/MATERIALS.md).

**Materials work in the world-space gallery, not just on flat screens.** Pick *Blueprint (shader)* and every wall exhibit becomes a GPU material that stays sharp at any camera distance. Getting there on WebGL took two things. The first was root-causing a Unity renderer buffer overrun, which Unity has since fixed upstream from our report ([UUM-151098](https://issuetracker.unity.com/issues/24430/webgl-crash-when-consolidated-range-is-larger-than-the-sum-of-individual-ranges), in 6000.6.2f1 and 6000.7.0b1; on 6000.5 the build-machine patch in [`Tools/UirStagingPatch`](Tools/UirStagingPatch/README.md) covers it). The second is a RenderTexture-per-panel fallback for a native draw-path gap, which the showcase applies automatically. The mechanics are in [docs/MATERIALS.md](docs/MATERIALS.md).

## Mobile

Add the `.mobile` class to your screen root and the entire stylesheet flips:

```csharp
if (Screen.width < 768)              // or your own platform check
    root.AddToClassList("mobile");
```

- Buttons grow from 36 px to 48 px (touch target minimum).
- Inputs grow to 48 px height with 15 px font.
- Tabs spread to 48 px tall.
- Sliders / range thumbs grow 18 px → 24 px with recomputed centering.
- Modals widen, side rails compact, bottom-nav bar takes over from side-nav.

All in `Mobile.uss` — one file, ~350 lines, parallel-class structure to the desktop tokens. Full pattern in [docs/MOBILE.md](docs/MOBILE.md).

## Icons

120 white-fill SVGs under `Resources/Textures/Icons/`. Each has a class in `Icons.uss`:

```xml
<!-- Default tint = text-secondary -->
<ui:VisualElement class="ds-icon ds-icon--paw" />

<!-- Tint variant -->
<ui:VisualElement class="ds-icon ds-icon--lg ds-icon--accent" />

<!-- Inside a button — tint follows the button's hover/active state -->
<ui:Button class="ds-btn ds-btn--icon">
  <ui:VisualElement class="ds-icon ds-icon--search" />
</ui:Button>
```

Adding a new icon: drop the SVG into `Resources/Textures/Icons/`, set `svgType: 3` (Texture) in the importer, add one line to `Icons.uss`. SVGs ship as `fill="white"` so the design system's tint cascade can multiply onto any colour. Black-fill SVGs render black regardless of tint — see [docs/ICONS.md](docs/ICONS.md) for why and how.

## Architecture

```
Assets/
├── DesignSystem/                       ← the drop-in design system
│   ├── Resources/UI/Styles/DesignSystem/
│   │   ├── DesignSystem.uss            ← master, @imports the rest in order
│   │   ├── DesignTokens.uss            ← :root variables (colors, radii, spacing, motion)
│   │   ├── Typography.uss              ← .ds-h1 / .ds-h2 / .ds-h3 / .ds-body-1 / .ds-caption
│   │   ├── Icons.uss                   ← .ds-icon + 120 .ds-icon--<name> + state cascade
│   │   ├── Buttons.uss                 ← .ds-btn + variants + sizes + icon button
│   │   ├── Inputs.uss                  ← .ds-input / .ds-search / .ds-dropdown / .ds-textarea
│   │   ├── TabsAndFilters.uss          ← .ds-tabs / .ds-tab / .ds-view-toggle
│   │   ├── Cards.uss                   ← animal card, info row
│   │   ├── Navigation.uss              ← .ds-side-nav / .ds-side-rail / .ds-bottom-nav / profile
│   │   ├── Badges.uss                  ← .ds-badge / .ds-tag / .ds-chip / .ds-avatar / notif dot
│   │   ├── Controls.uss                ← .ds-toggle / .ds-check / .ds-radio / .ds-slider / .ds-range / scrollbars
│   │   ├── Overlays.uss                ← .ds-modal / .ds-dialog / .ds-toast / .ds-sheet / empty
│   │   ├── Feedback.uss                ← .ds-progress / .ds-spinner / .ds-skeleton / .ds-pagination
│   │   ├── Mobile.uss                  ← every .mobile-prefixed responsive override (loaded LAST)
│   │   └── DropdownPopup.uss           ← NOT imported: popup chrome a HOST hoists to panel scope (popups parent outside every UXML subtree)
│   ├── Resources/UI/Themes/
│   │   ├── Dark.asset                  ← the design system's own palette; duplicate this to start a brand theme
│   │   └── Light.asset                 ← day mode, scoped to .theme-light
│   ├── Resources/Fx/Shaders/
│   │   ├── DsFx.cginc                  ← the material foundation every family builds on (context, passthrough, SDF, text kit, motion)
│   │   └── DsFxBlueprint.shader        ← the shipped material family and the worked example — read it before writing your own
│   ├── Runtime/
│   │   ├── Behaviour/
│   │   │   ├── DesignSystemBehaviourBase.cs  ← generic behaviors (knobs, spinners, shimmer, drag & drop, dropdown menus)
│   │   │   ├── DesignSystemEvents.cs         ← host hooks (DropdownPopupOpened); one copy, both backends raise through it
│   │   │   ├── UIDocument/                   ← auto-attaches to every UIDocument
│   │   │   └── PanelRenderer/                ← auto-attaches to every PanelRenderer (6000.5+)
│   │   ├── Fx/                          ← material FX pipeline (6000.5+, behind UNITY_6000_5_OR_NEWER)
│   │   │   ├── DsFx.cs                       ← ds-fx- marker walker: Apply / Remove / Rewire
│   │   │   ├── DsFxSkin.cs                   ← element facts → shader uniforms: geometry, states, adoption, focus
│   │   │   ├── DsFxManager.cs                ← the one global clock, material cache, RunAfter ticker
│   │   │   ├── DsFxSpec.cs                   ← the ds-fx- marker grammar
│   │   │   ├── DsFxRegistry.cs               ← the open family table (families register themselves)
│   │   │   ├── DsFxPalette.cs                ← tone ladder, enamel ink, contrast floors
│   │   │   ├── DsFxTheme.cs                  ← the role mapper: whole-tree material theming + readability rules
│   │   │   └── DsFxBlueprintFamily.cs        ← blueprint's registration (variants + params)
│   │   ├── Typography/
│   │   │   ├── OpenTypeFace.cs               ← name/OS2/head/fvar reader — pure C#, runs in editor AND player
│   │   │   ├── DsFonts.cs                    ← runtime typeface seam: apply, weights, fallbacks, coverage, shaping
│   │   │   ├── DsFontFamily.cs               ← ties one family's weight ramp together
│   │   │   ├── DsGoogleFonts.cs              ← runtime family fetch (behind DS_WEBREQUEST)
│   │   │   └── DsScripts.cs                  ← script detection driving the per-line text generator
│   │   └── Theme/
│   │       ├── Applier/
│   │       │   ├── ThemeRuntime.cs           ← the mechanism: add one stylesheet, add the scope class
│   │       │   ├── ThemeApplierBase.cs       ← binds it to a component lifecycle
│   │       │   ├── UIDocument/ThemeApplier.cs
│   │       │   └── PanelRenderer/ThemeApplier.cs
│   │       └── Data/ThemeData.cs         ← token-store ScriptableObject + USS generator; carries its baked StyleSheet as a sub-asset
│   ├── Editor/
│   │   ├── EditorHelpers.cs             ← attach-DesignSystem.uss menu action
│   │   ├── Fx/DsFxCompileCheck.cs       ← force-compiles every registered material family (menu + batch)
│   │   ├── Typography/                  ← Google Fonts window, catalogue, importer, FontAssetFactory, FontUssWriter
│   │   └── Theme/
│   │       ├── ThemeConfiguratorWindow.cs   ← split-pane live-preview theme editor
│   │       ├── ThemeDataEditor.cs           ← custom inspector with save / revert
│   │       ├── ThemeDataGUI.cs              ← the inspector body both of them share
│   │       ├── ThemeBaker.cs                ← compiles a theme's tokens into its StyleSheet sub-asset
│   │       ├── ThemePresets.cs              ← generates Dark + Light
│   │       └── ThemePreview.uxml            ← default preview snapshot for the configurator
│   └── package.json                    ← UPM package (com.sinanata.designsystem)
│
├── Showcase/                           ← showcase host project (only if cloning the repo)
│   ├── Showcase.unity                  ← minimal scene; bootstrap creates UIDocuments at runtime
│   ├── Resources/
│   │   ├── DesignSystemShowcase.uxml    ← living style guide (moved from package to host project)
│   │   ├── ShowcaseTheme.uss           ← .theme-light override + ds-no-transition swap guard + drawer-frame helpers
│   │   ├── ShowcaseFocusRing.uss       ← :focus rules for keyboard / gamepad navigation
│   │   ├── DefaultPanelSettings.asset  ← base PanelSettings cloned per panel
│   │   ├── CorridorLit.mat             ← Simple Lit base for the 3D gallery (pins shader variants into WebGL builds)
│   │   ├── DsRtScreen.shader           ← unlit RT-over-plate blend for WebGL world exhibits (see Materials notes)
│   │   ├── DsFonts/                    ← bundled Noto Sans family + shaping fallback chain
│   │   ├── UnityDefaultRuntimeTheme.tss
│   │   ├── sinanata.jpg                ← avatar texture (Showcase only)
│   │   └── CodigrateThemes/            ← 13 bundled JSONs (list + 12 palettes), WebGL fallback
│   └── Runtime/
│       ├── ShowcaseBootstrap.cs        ← spawns docs, wires toggle, theme dropdown, promo links, world-mode switch
│       ├── WorldSpaceCorridor.cs       ← 3D gallery: one world-space panel per section, fit + plates + theming + RT fallback
│       ├── FirstPersonController.cs    ← walker (keyboard/mouse + WorldNavInput touch-stick bridge)
│       ├── ShowcaseModeHud.cs          ← in-gallery chrome: mode tabs, hints, virtual sticks
│       ├── ShowcaseDocOverlay.cs       ← selector-chain hover overlay
│       ├── ShowcaseFonts.cs / ShowcaseFontSet.cs ← typeface sections + LANGUAGE AVAILABILITY table
│       ├── FxProbeRunner.cs / ShowcaseBlueprintProbeRunner.cs ← play-mode halves of the FX render / showcase probes (editor-only)
│       ├── CodigrateThemeProvider.cs   ← UnityWebRequest fetch + bundled fallback
│       ├── CodigrateThemeApplier.cs    ← maps codigrate colours onto every .ds-* class via inline styles
│       └── WebGLDevicePixelRatio.jslib ← exposes window.devicePixelRatio for HiDPI panel scale
│
├── Settings/                           ← URP pipeline + renderer assets (the scene's actual pipeline)
├── Editor/                             ← host-project tooling: BuildCli (batch WebGL) + probes and bakers
│                                         (FxRenderProbe, ShowcaseBlueprintProbe, font baker/verifier, popup/pipeline/world-layout probes)
└── WebGLTemplates/ShowcaseTemplate/    ← custom WebGL template (mobile-friendly)

Tools/Build/
├── Build-Showcase.ps1                  ← shim: forwards to orchestrator submodule with our title + method + URL
├── config.example.json                 ← copy to config.local.json (gitignored)
└── README.md                           ← orchestrator docs

Tools/UirStagingPatch/
├── Apply-UirStagingPatch.ps1           ← 6000.5 only: patches the editor's WebGL UIElements module (fixed upstream in 6000.6.2f1+ as UUM-151098; backup + -Restore)
└── Program.cs / uir-patcher.csproj     ← the one-instruction Cecil patcher BuildCli auto-detects (DS_UIR_STAGING_PATCHED); refuses on fixed editors

Tools/.orchestrator/                    ← submodule: unity-cross-platform-local-build-orchestrator
└── Tools/Build/
    ├── Build-WebGL.ps1                 ← parameter-driven WebGL flow (lockfile cleanup, Burst retry, ...)
    └── Deploy-GhPages.ps1              ← single-commit force-push via git worktree
```

Import order is load-bearing — Inputs.uss specialises selectors that Icons.uss generalises; Mobile.uss intentionally loads last so its specificity always wins. Don't reorder unless you read the comments first.

The `Assets/Showcase/`, `Assets/Editor/`, `Assets/WebGLTemplates/`, and `Tools/Build/` folders are the **host project** that runs the live demo. They're not part of the drop-in design system — if you copy `Assets/DesignSystem/` into your own project, leave them behind. Use them when you clone this repo to iterate on the design system itself.

Full architectural reasoning in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Build pipeline docs in [Tools/Build/README.md](Tools/Build/README.md).

## Components reference

One-line summary per component lives in [docs/COMPONENTS.md](docs/COMPONENTS.md). The showcase UXML is the second source of truth — every class appears there with its expected DOM structure.

## What makes this robust

- **Tokens, not hex.** Every colour, radius, spacing, motion timing references a `var(--…)` variable. Theme by editing one file (`DesignTokens.uss`).
- **Parent-state cascades for icons.** A `.ds-icon` inside `.ds-btn:hover` retints automatically — you don't write per-component `:hover .icon` rules.
- **Per-axis radius tokens.** Unity 6 USS clamps `border-radius` per axis to half the element's side. We ship `--radius-pill-9 / -16 / -20 / -28 / -36` so a circle stays a circle and a pill stays a pill regardless of element height.
- **Auto-knob injection.** Unity's `Toggle` doesn't render the sliding pill on its own. `DesignSystemBehaviour` injects a `.ds-toggle__knob` child every 250 ms — covers UXML-authored screens, C#-cloned templates, and world-space panels alike.
- **No `Resources.Load<Texture2D>` in C#.** Icons resolve via USS `resource(...)` so they survive Sprite-vs-Texture import differences. The runtime never touches a backgroundImage.
- **MinMaxSlider thumbs cross-centred via `top: 50% + margin-top: -<half>px`** — Unity's stock slider positions thumbs at `top: 0` which floats them above the track. Same trick for the single slider.
- **Checkbox tick shrunk via `background-size: 12px 12px`** — the `check.svg` viewBox runs path-edge to viewBox-edge; default `stretch-to-fill` made the tick overflow the box's 2 px border. Constraining the rendered size leaves a clean inner margin.
- **Day / night theme via single class.** Adding `.theme-light` to `.ds-root` redefines every colour token under that scope; the var() cascade re-paints the whole tree, instantly. Same pattern works for any custom theme — just author the token block. Do **not** animate the swap with a universal transition rule: see `docs/ARCHITECTURE.md`, "Do not animate the swap".
- **Progress-bar `min-height: 0` overrides.** Unity's stock `.unity-progress-bar` ships with `min-height: 21px`. `.ds-progress` resets it to 0 across container, background, and progress layers so an 8 px bar reserves exactly 8 px of vertical space (not the 21 px Unity defaults to).
- **Spinner rotation is C#-driven, no USS transition.** `DesignSystemBehaviour.StartSpinners` writes `style.rotate` every 16 ms. We deliberately omit `transition-property: rotate` from `.ds-spinner` — a transition would try to ease between consecutive per-frame writes and the spinner visibly jiggles instead of spinning.

Every "why is this ugly?" complaint we hit while shipping the game lives as a comment on the rule that fixed it. Read the USS files — half of them are documentation.

## Contributing

Issues and PRs welcome. The whole system is ~1700 lines of USS plus a small runtime (a generic base and two thin backends) — readable in an afternoon, hackable in a weekend.

Areas where help is especially useful:

- Light theme — the token structure supports it (just override `:root`); a polished `LightTokens.uss` is on the roadmap.
- Localisation — RTL flips for nav-item icons / chevrons / arrow buttons, and a doc note on which classes need a mirror modifier.
- Additional icons — particularly platform glyphs (Steam / Apple / Google), gameplay glyphs (D-pad, button prompts), and currency icons.
- Editor scripts — a Unity menu item that toggles `.mobile` on the active UIDocument's root for live preview, like the showcase but for any screen.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the naming convention, file-load order, and PR checklist.

## Credits & support

Made by **[Exceptionly](https://exceptionly.com/)** and [Sinan Ata](https://sinanata.com/). We make games, and we [find game developers and AI engineers](https://exceptionly.com/talent/) for other teams. If this saved you time:

- ⭐ Star the repo
- 🎮 Play [Leap of Legends](https://leapoflegends.com/), free: [Steam](https://store.steampowered.com/app/2269500/) · [App Store](https://apps.apple.com/us/app/leap-of-legends/id6761757484) · [Google Play](https://play.google.com/store/apps/details?id=com.exceptionly.leapoflegends)
- 🛰️ Or [Geometry TD](https://geometrytd.com/), tower defense on a starship you fly yourself: [Steam](https://store.steampowered.com/app/2451080/)
- 🐦 Shout out [@sinanata](https://x.com/sinanata)

Coming next: [City'n Stuff](https://cityandstuff.com/), a crime town in Unreal, and [How They Built the Great Wall](https://exceptionly.com/games/how-they-built-the-great-wall/), a comedy about stolen bricks. All our packages: [exceptionly.com/open-source](https://exceptionly.com/open-source/).

## Licence

MIT — see [LICENSE](LICENSE). Free for commercial use. No warranty.

The 121 SVG icons under `Resources/Textures/Icons/` are released under the same MIT licence — use them in your own projects, ship them in commercial products, modify them freely.

