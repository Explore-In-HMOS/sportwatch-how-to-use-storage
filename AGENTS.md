# How To Use Storage

SportWatch codelab that sets, reads, deletes and clears key-value data with `@system.storage`. One page with four buttons works on the key `name` and shows the value last read and the status of the last write. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | Compatible 5.0.0(12); no target set (`build-profile.json5`) |
| System modules | `@system.storage`: `get`, `set`, `delete`, `clear` |
| Permissions | None |
| Supported devices (README) | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | App and module config: bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/common/storageManager.js` | `storeManager` with `get`, `set`, `delete`, `clear` over `@system.storage`; the reusable part |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Button handlers that call `storeManager` |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | Values, status and four buttons |

## How the storage helper works

- `set(key, value, success, fail)` converts the value with `String()`; parse numbers and objects after reading.
- `get(key, defaultValue, callback)` returns the default for a missing key, an empty string and a read error alike.
- Set Data always writes `john`. Get Data uses `rick` as the default, so `rick` on screen means the key is not stored.
- Delete Data and Clear Storage change only `status`; "Latest Name" keeps the old value until Get Data is pressed.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later (`modelVersion` 5.1.0 in `hvigor/hvigor-config.json5`) and let it sync.
2. UI work: open `pages/index/index.hml` and use the Previewer.
3. `signingConfigs` is empty in `build-profile.json5`; set up signing locally before installing on a watch. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. There are no tests in the repo.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` imports, no ArkUI components.
- Go through `storeManager` in pages instead of importing `@system.storage` directly.
- A new page needs its `.hml`, `.css` and `.js` files plus an entry in `module.js[0].pages` of `config.json`.
- Write "SportWatch" in this repo, not the older platform name. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and no space.
- The first line of `README.md` is the catalog index note; keep it first. Title-case "How To ..." in every word.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
