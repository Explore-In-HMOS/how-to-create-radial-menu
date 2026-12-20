# How To Create Radial Menu in Wearable

HarmonyOS smart watch codelab with a radial menu. A round button in the center opens eight colored `SymbolGlyph` items (home, search, music, settings, game, clock, trash, radio) that fan out on a 70 vp circle with a staggered rotation animation; the button then shows a close icon. Tapping an item highlights it and opens a small custom dialog with that symbol. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch); also declares phone, `deviceTypes: ["phone", "wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`UIContext`, `PromptAction.openCustomDialog`, system symbols `sys.symbol.*`) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/RadialMenu.ets` | The whole sample: items, colors, `calculatePosition`, `onMenuHandler` open/close animation, item dialog |
| `entry/src/main/resources/base/profile/main_pages.json` | Single page `pages/RadialMenu` |

## How the menu animates

- Each item has an entry in `expandProgressList` (0 closed, 1 open). Positions come from `calculatePosition`: angle step `2π / items`, start at the top, plus `rotationAngle`, radius `70 * progress`.
- Opening and closing set one item every 90 ms with `setTimeout` and change `rotationAngle` by 10 degrees per item; `.animation({ duration: 500, curve: EaseOut })` tweens position and opacity.
- Items and colors are two parallel arrays (`menuItems`, `menuItemColors`); keep their lengths equal.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK 6.0.0(20)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
