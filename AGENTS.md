# PetTranningSampleApp

Smart watch app with one screen of dog-training command buttons (Sit, Down, Stand, Come, Stay, Dog Repellent) and an English / Turkish label switch. Each button is meant to play a bundled sound with Media Kit `AVPlayer`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | HarmonyOS 5.0.2(14) compatible; no target set (`build-profile.json5`) |
| Kits | Media Kit (`media.AVPlayer`), Ability Kit |
| Permissions | None |
| Tested on | Huawei Watch 4 and Watch 5 series |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | The whole app: `commands` list, language switch, `playCommandSound`, player state callbacks |
| `entry/src/main/ets/components/` | `CustomButton.ets` and `MediaButton.ets`; both export a `CustomButton` and neither is used |
| `entry/src/main/resources/rawfile/` | Sounds |

## How playback works

- One `AVPlayer` is created on the first tap and reused: `reset()`, then set `fdSrc` from `getRawFd`. The `stateChange` callback drives it from `initialized` (prepare) to `prepared` (play), `completed` (stop) and `stopped` (reset).
- The `sound` values in `commands` do not match the bundled files, so `getRawFd` fails and nothing plays until this is fixed:

| Code asks for | In `rawfile/` |
|---|---|
| `Sit.mp3`, `Down.mp3`, `Stand.mp3`, `Come.mp3`, `Stay.mp3` | `EN_Sit.mp3`, `EN_Down.mp3`, `EN_Stand.mp3`, `EN_Come.mp3`, `EN_Stay.mp3` |
| `Repellent.mp3` | Not present |
| Turkish commands | Not present; `TR/` has only `alert.wav`, `beep.wav`, `click.wav` |

- The language switch changes labels only; `playCommandSound` does not look at `currentLang`.
- Errors are only logged (`[Audio Error]`, `[AVPlayer Error]`); check the log when a button is silent.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- All sounds are bundled; the app has no network access.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
