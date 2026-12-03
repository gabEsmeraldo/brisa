# Brisa architecture

Brisa is a single-target Swift Package (`Package.swift`, macOS 14+) with no third-party dependencies. It is an AppKit menu-bar accessory app whose UI is written in SwiftUI. About 1,500 lines of Swift in `Sources/Brisa/`.

```mermaid
flowchart LR
    subgraph macOS["Brisa.app (accessory, no Dock icon)"]
        AD["AppDelegate<br/>NSStatusItem + NSPopover"]
        PV["PopoverView / SettingsView<br/>(SwiftUI)"]
        ST["ACStore<br/>@Observable, @MainActor"]
        TC["ThinQClient<br/>official API (PAT)"]
        LT["LegacyThinQ<br/>private v2 API (OAuth)"]
        KC["Keychain"]
        UD["UserDefaults"]
    end
    AD -- hosts --> PV
    PV -- reads state / calls setX() --> ST
    ST -- onChange --> AD
    AD -- startPolling(60s / 300s) --> ST
    ST --> TC
    ST -- Jet only --> LT
    ST <--> KC
    LT <--> KC
    ST <--> UD
    TC -- HTTPS --> API["api-{aic,eic,kic}.lgthinq.com"]
    LT -- HTTPS --> V2["route.lgthinq.com gateway<br/>→ thinq2 + LG OAuth"]
    Browser["User's browser<br/>LG sign-in page"] -- "lgaccount.lgsmartthinq:/?code=…" --> AD
```

## Components

| File | Role |
|---|---|
| `App.swift` | Entry point. `--screenshot <dir>` renders sample panels and exits; otherwise starts `AppDelegate` as an `.accessory` app. Owns the status item, the transient popover, the polling cadence and the custom URL scheme handler. Also holds `Log` (`~/Library/Logs/Brisa.log`). |
| `ACStore.swift` | The single source of truth. `@Observable` state (power, mode, fan, temperatures, eco, sleep, airflow, jet), device list, unit capabilities parsed from the ThinQ profile, settings (token, device, °F, launch at login via `SMAppService`). All commands go through it. |
| `ThinQClient.swift` | Minimal client for LG's official **ThinQ Connect** API, authenticated with a Personal Access Token. Picks the regional host (`aic` Americas, `kic` Asia-Pacific, `eic` elsewhere) from the system region and sends the same headers as LG's `thinqconnect` SDK. Endpoints: `devices`, `devices/{id}/profile`, `/state`, `/control`. |
| `LegacyThinQ.swift` | Client for the ThinQ **v2 private** API used by the phone app, needed only for Jet mode. Resolves service URLs through LG's gateway, builds the LG sign-in URL, exchanges the redirect `code` for OAuth tokens, refreshes them, and reads/writes device snapshot keys such as `airState.wMode.jet`. Based on homebridge-lg-thinq. |
| `Keychain.swift` | Generic-password wrapper; the PAT is stored under account `thinq-pat`, the legacy session likewise. Also the `L()` localization helper. |
| `PopoverView.swift`, `SettingsView.swift`, `ACIllustration.swift` | SwiftUI panel and settings; controls are shown only when `Capabilities` says the unit supports them. Liquid Glass on macOS 26, flat dark theme otherwise. |
| `LoginWindow.swift` | Opens LG's sign-in page in the default browser. |
| `Screenshot.swift` | Fills an `ACStore` with sample data and snapshots the views to PNG; used for the README images. |

## State and data flow

1. **Startup** – `AppDelegate` creates the status item and starts polling every 300 s with an immediate refresh. With no token it opens the popover straight into Settings.
2. **Refresh** – `ACStore.refresh()` loads devices if needed (filtered to `DEVICE_AIR_CONDITIONER`), fetches the profile once per device to derive `Capabilities`, then fetches `state` and maps it onto the observable properties. If an LG account is linked it also reads the legacy snapshot for Jet.
3. **Commands** – UI actions call `setPower`, `setMode`, `setTarget`, etc. The store updates optimistically, sends a `control` payload, and sets a short `holdUntil` window (~4 s) during which incoming polls don't overwrite the optimistic value, avoiding UI flicker from stale state.
4. **Redraw** – `ACStore.onChange` tells `AppDelegate` to redraw the menu-bar title (`24°`, snowflake symbol). The item is hidden while the AC is off unless setup is needed, there is an error or the popover is open. Right-click toggles power directly.

## Polling

`ACStore.startPolling(every:refreshNow:)` cancels the previous task and runs one `Task` loop:

| Situation | Interval |
|---|---|
| Popover closed | 300 s |
| Popover open | 60 s (switched in `popoverDidShow` / `popoverDidClose`) |
| Jet held | `min(interval, 60 s)` |

## Jet hold

The unit turns Jet off by itself after roughly 30 minutes. When the user enables Jet, `jetHeld` is persisted in `UserDefaults`; on each refresh, if Jet is held, the unit is cooling and the snapshot says Jet is off, Brisa sets `airState.wMode.jet = 1` again and logs the re-activation. Turning Jet off or enabling Eco clears the hold.

## Authentication

- **Official API** – the user pastes a PAT from connect-pat.lgthinq.com; it is saved in the Keychain. A random `brisa-<uuid>` client ID is generated once and kept in `UserDefaults`.
- **Private API (optional)** – Brisa opens LG's sign-in page in the default browser. LG redirects to `lgaccount.lgsmartthinq:/?code=…`, a scheme registered in `Resources/Info.plist`; `application(_:open:)` hands the URL to `ACStore.linkLegacy`, which exchanges the code for tokens. Brisa never sees the password. Redirects are logged with secrets masked.

## Build and release

`make app` runs `scripts/package.sh`, which builds a universal (`arm64` + `x86_64`) release binary with SwiftPM, assembles `build/Brisa.app` with `Info.plist`, localizations and icon, and ad-hoc signs it. `make dmg` additionally needs `create-dmg`. `.github/workflows/release.yml` does this on `v*` tags and attaches the DMG to a GitHub release.
