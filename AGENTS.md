# How To Use Display

HarmonyOS smart watch codelab for the display API (`display.getDefaultDisplaySync`). The "Display Lab" page lists width, height, orientation, refresh rate and density of the default display, with a refresh icon to read them again and a button meant to open a pseudo Always-On Display page. The AOD page is a black screen with a dimmed clock (`HH:mm:ss`, updated every second), the date and the display size. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, two `@Entry` pages in `main_pages.json` |
| SDK | HarmonyOS 5.1.1(19), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`display` from `@kit.ArkUI`), Basic Services Kit |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_use_display` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `DisplayInfoPage`: reads the default display into `widthInfo`, `heightInfo`, `orientationInfo`, `refreshRateInfo`, `densityInfo`; refresh icon (`loading_arrow.png`) and AOD button |
| `entry/src/main/ets/pages/AlwaysOnDisplay.ets` | Pseudo AOD clock with `setInterval`, cleared in `aboutToDisappear` |
| `entry/src/main/resources/base/profile/main_pages.json` | `pages/Index`, `pages/AlwaysOnDisplay` |

## Known gaps

- The width and height lines print `this.width` and `this.height` instead of `widthInfo` and `heightInfo`, so the values read from the display are not shown.
- The AOD button calls `pageInfos.pushPath({ name: 'AlwaysOnDisplay' })`, but no `Navigation` uses that `NavPathStack` and there is no `navDestination` or route map. `AlwaysOnDisplay` is a router page; open it with `this.getUIContext().getRouter().pushUrl({ url: 'pages/AlwaysOnDisplay' })` or convert it to a `NavDestination`.
- The code does not change window brightness or keep the screen on; the AOD effect is only the dark UI.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- Clear timers in `aboutToDisappear`, as the AOD page does.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
