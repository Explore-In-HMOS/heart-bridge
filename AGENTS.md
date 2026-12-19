# Heart Bridge

Smart wearable (HarmonyOS watch) app with two flows. "Heart Flow" reads the heart rate sensor and sends each value to a paired phone app over Wear Engine P2P messages, and shows messages coming back. "Authentication" signs in to Huawei ID in a WebView (OAuth authorization code), exchanges the code for tokens and then fetches burned calories from the Huawei Health Kit cloud REST API. The phone app is not in this repo. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a router map (`route_map.json`) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Module | `application` (not `entry`), main ability `HiWearMainAbility` |
| Kits | Wear Engine (`wearEngine` DeviceClient, P2pClient), Sensor Service Kit (HEART_RATE), Network Kit (`http`), ArkWeb (`webview`), ArkTS (`util.TextEncoder`), `@ohos.taskpool`, `@ohos.data.preferences`, Ability Kit |
| Permissions | `ohos.permission.READ_HEALTH_DATA` (requested in `SendToPhone`), `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `application/src/main/ets/pages/Index.ets` | Two buttons: Heart Flow, Authentication |
| `application/src/main/ets/pages/SendToPhone.ets` | Heart rate subscription, device lookup, P2P send and receive |
| `application/src/main/ets/pages/AuthenticationPage.ets` | WebView on `AUTH_URL`; `onLoadIntercept` picks the `code` from the redirect |
| `application/src/main/ets/pages/CaloriesPage.ets` | Shows calorie values per time slot |
| `application/src/main/ets/viewmodel/AuthenticationViewModel.ets` | Token request, stores access and refresh token in Preferences |
| `application/src/main/ets/viewmodel/CaloriesViewModel.ets` | POST to the sample set polymerize endpoint for `com.huawei.continuous.calories.burnt` |
| `application/src/main/ets/utils/Constants.ets` | Phone bundle name, fingerprint, OAuth values (placeholders) |
| `application/src/main/ets/utils/APIConstants.ets` | `authUrl`, `sampleSet` endpoint URLs (empty, real URLs in comments) |
| `application/src/main/ets/model/` | Response types for token and calorie data |

## Before it runs

| Where | What |
|---|---|
| `application/src/main/module.json5` | `metadata` `wearEngineRemoteAppNameList`: the phone app bundle name |
| `utils/Constants.ets` | `bundleName`, `fingerprint` of the phone app; `AUTH_URL`, `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URL` from your AppGallery Connect app |
| `utils/APIConstants.ets` | `authUrl` (token endpoint) and `sampleSet` (Health Kit endpoint) |
| `AppScope/app.json5` | Bundle name (`com.hmosdemos.wearable.hearth_bridge`) must match your AGC app and the Wear Engine permission application |

- The calorie request uses a fixed `startTime`/`endTime` range in `CaloriesViewModel.ets`; adjust it to get current data.
- The phone side needs a Wear Engine app with the matching watch bundle name and fingerprint.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` is empty. Wear Engine needs a manual signature whose fingerprint is registered with the phone app.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch paired with the phone. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep placeholders in `Constants.ets` and `module.json5`; never commit real client secrets, fingerprints or signing material (`*.p12`, `*.cer`, `*.p7b`).
- Call `sensor.off(HEART_RATE)` and unregister the P2P receiver when leaving `SendToPhone`.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
