# Changelog

All notable changes to the React Native Appstack SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.8.1] - 2026-12-21

### Changed

- **Android:** `configure()` does less work on the main thread at app launch.
- **Android:** Updated the native Android SDK to `1.13.1`. No JavaScript API change is required.

### Fixed

- **Android:** Fixed ANRs caused by reading the Play Store install referrer on the main thread.

## [3.8.0] - 2026-12-15

### Added

- **Android:** Support for Google App campaigns.

### Changed

- **Android:** `appstack_match_status` is `matched`, not `organic`, for installs attributed without an Appstack link, such as a Google ad or a Meta install referrer.
- **Android:** Updated the native Android SDK to `1.13.0`. No JavaScript API change is required.

## [3.7.0] - 2026-12-03

### Added

- **iOS:** Support for Google App campaigns through Google's on-device conversion measurement (ODM).
- **iOS:** More accurate install attribution from web links: the attribution match uses additional device signals. No setup or code changes are needed.

### Changed

- **iOS:** `appstack_match_status` is `matched`, not `organic`, for installs attributed to a Google ad.
- **iOS:** Updated the vendored `AppstackSDK.xcframework` and the exact Swift Package Manager pin to `4.10.0`. No JavaScript API change is required.

## [3.6.1] - 2026-11-17

### Added

- `getAttributionParams()` now returns `confidence_tier` (`high`, `medium` or `low`), the confidence of the attribution match. It isn't returned for an organic install. **iOS:** it now also returns `deeplink_id`, the ID of the matched link, as Android already did.
- **Android:** `getAttributionParams()` now always includes `appstack_match_status`, as on iOS: `matched`, `matched_no_params`, `organic`, `skipped` and `not_configured` are settled answers, and `failed` is worth re-reading later.

### Changed

- **iOS:** Updated `AppstackSDK.xcframework` to `4.8.0`, which brings `deeplink_id` and `confidence_tier`. **Android:** Updated the native Android SDK to `1.12.0`, which brings `confidence_tier` and `appstack_match_status`.
- **Android:** An organic install now returns `appstack_match_status: organic` and no `deeplink_id`, and `getAttributionParams()` called before `configure()` returns `appstack_match_status: not_configured` instead of an empty object. Check the status key instead of checking the result for content.

### Fixed

- **iOS:** Swift Package Manager builds now work on React Native 0.88 and 0.89, including Expo's SwiftPM preview. CocoaPods builds are unaffected.
- **Android:** Fixed a rare crash (`IllegalArgumentException: Service not registered`) when closing the Play Store install referrer connection.

## [3.5.2] - 2026-10-13

### Fixed

- **Android:** `getAttributionParams()` now waits for the attribution match to finish, as it already does on iOS. It previously returned an empty object when called shortly after `configure()`, before the match response was cached, so `appstack_adnetwork` and `appstack_campaign` were missing on Android (and never reached integrations such as RevenueCat). No JavaScript API change.

## [3.5.1] - 2026-09-22

### Changed

- **iOS:** Updated the vendored `AppstackSDK.xcframework` and exact Swift Package Manager pin to `4.7.2`. No JavaScript API change is required.

### Fixed

- **iOS:** The automatic Apple Ads attribution event is sent only once after confirmed delivery. A failed send can be retried on a later `enableAppleAdsAttribution()` call with the same event ID.

## [3.5.0] - 2026-09-16

### Changed

- **Android:** Updated the native Appstack Android SDK dependency to `1.11.0`. No JavaScript API or integration change is required.
  - Events include the Google Play App Set ID and its scope for partner analytics integrations when available.
  - Backend requests identify the host app and version, Appstack SDK version, and Android OS/API level in their User-Agent.
  - Attribution matching sends broader best-effort device and network context. Individual signals are SDK implementation details and may change between releases; unavailable values are omitted. No new permission or runtime prompt is introduced.

### Fixed

- **Android:** A native `configure()` call made from an `Activity` no longer retains that `Activity` for the life of the process. The supplied `Context` is normalised to the application context before use.

## [3.4.0] - 2026-09-14

### Added

- Added `deleteUserData()` on iOS and Android for GDPR/privacy deletion requests. The promise resolves only after the native deletion request completes and rejects when native deletion fails.

### Changed

- **Android:** Updated the native Appstack Android SDK dependency to `1.10.0`.
- Removed the obsolete Android-only native `clearData` bridge in favor of the cross-platform `deleteUserData()` API shared with iOS.
- **iOS:** Updated `AppstackSDK.xcframework` to `4.7.1`, which fixes Swift 6 build errors when
  referencing `AppstackAttributionSdk.shared` or `AppstackASAAttribution.shared`.

## [3.3.0] - 2026-09-10

### Added

- `handleUniversalLink(url, options?)` — parses a standard link delivered by React Native `Linking`, resolving `{ deeplinkId, queryParams, url }` or `null` for a URL it does not support. Safe before `configure()` and performs no network request. Works only with standard single-segment links on a custom HTTPS domain provisioned for the app; multi-segment and resolver paths return `null`. `options.allowedHosts` filters by exact hostname, and `queryParams` values are strings, with a repeated key keeping its last value.
- Setup guidance for domain association and cold/warm-start handling. See [USAGE.md](USAGE.md#universal-links-and-android-app-links).

### Changed

- **iOS:** Updated `AppstackSDK.xcframework` to `4.7.0`, which brings the native standard-link parsing behind `handleUniversalLink`.
- **Android:** Updated the native Appstack Android SDK dependency to `1.9.0`, which brings the native standard-link parsing behind `handleUniversalLink`.

## [3.2.0] - 2026-09-04

### Added

- **iOS:** Added experimental React Native 0.87 Swift Package Manager support. The hand-written manifest splits the Swift bridge from the Objective-C++ TurboModule, wires React Native's generated code and header products, and resolves the exact native Appstack SDK version from its public Swift package. CocoaPods support is unchanged.

## [3.1.0] - 2026-09-03

### Added
- **Custom event parameters are encrypted on the device before they are sent.** Values such as an email address, phone number or name are encrypted in the app rather than on arrival. Parameter names that must stay readable — among them `currency`, `revenue` and campaign fields — are excluded, and that list is controlled by Appstack's backend. No JavaScript change is required and `sendEvent` call sites are unaffected.
  - On iOS this requires iOS 17 or later; on iOS 15 and 16 values are encrypted server-side as before. On Android it works down to the SDK's minimum API level 21.
  - Revenue is read out of the parameters before encryption, so revenue reporting is unchanged, as are purchase `transaction_details` and deeplink user data.
  - A value that cannot be encrypted is omitted from the event, and the remaining parameters are still sent.
  - On Android it adds no new dependency and grows the release AAR by roughly 36 KB. On iOS it is built into the vendored framework.
- **iOS:** Events carry a diagnostic recording whether Apple Ads attribution was enabled and whether the AdServices token fetch is pending, succeeded or failed. The SDK sends this diagnostic automatically once token resolution completes, rather than on the next `sendEvent` (native `4.5.2`). It has no JavaScript API.
- **iOS:** The vendored framework ships an Apple privacy manifest declaring its required-reason API usage (native `4.5.1`). No additions to the app's own `PrivacyInfo.xcprivacy` are required.

### Changed
- **iOS:** Updated `AppstackSDK.xcframework` to `4.6.0`, which brings the on-device parameter encryption above along with the parameter and attribution fixes below.
- **Android:** Updated the native Appstack Android SDK dependency to `1.8.0`, which brings the on-device parameter encryption above.
- A manual `sendEvent('ASA_ATTRIBUTION')` is now dropped rather than sent as a custom event. iOS `4.6.0` adds `ASA_ATTRIBUTION` to its native event enum and emits it automatically once AdServices token resolution completes, so it joins `INSTALL`, `FIRST_OPEN` and `FIRST_OPEN_GUARDED` in the set the wrapper refuses to forward. It is not part of the public `EventType` API on either platform.

### Fixed
- **iOS:** A `null` nested inside a parameter no longer drops the event. Null values are omitted from the payload and nulls inside arrays are preserved, matching Android. Top-level `null` and `undefined` have been stripped in JavaScript since 3.0.0, but that stripping is shallow, so a null inside an object or array still reached native, where the event was discarded.
- **iOS:** A parameter holding a value JSON cannot represent no longer crashes the app. This covers `NaN` and infinite numbers, a `Date`, `URL`, `Set` or class instance. Such keys are dropped individually and named in an error log, and the event is sent with its remaining parameters. `NaN` and `Infinity` are typed as `number`, so they satisfy the `JsonValue` type on `parameters`.
- **iOS:** A single `null` in the attribution match response no longer discards the response. One null query parameter could previously cost an install its attribution data, which surfaced in JavaScript as an empty `getAttributionParams()` result.

## [3.0.0] - 2026-08-21

### Changed
- **TurboModule migration.** The SDK is now a real TurboModule generated by React Native's codegen, with full backwards compatibility for the legacy architecture. Previously the package shipped no `codegenConfig` at all, so codegen never ran and the module was reached through React Native's legacy interop layer even on the New Architecture. The public JavaScript API is unchanged.
  - Added a `codegenConfig` block (`RNAppstackSdkSpec`) and a real TurboModule spec at `src/NativeAppstackReactNative.ts`; the JavaScript entry point now resolves the native module through `TurboModuleRegistry`, which works on both architectures.
  - **iOS:** `AppstackReactNative` conforms to the generated `NativeAppstackReactNativeSpec` protocol and implements `getTurboModule:` under `RCT_NEW_ARCH_ENABLED`, falling back to `RCTBridgeModule` on the legacy architecture.
  - **Android:** the module now extends the generated `NativeAppstackReactNativeSpec` on the New Architecture (with a `BaseReactPackage` that reports `isTurboModule`), and keeps the `ReactContextBaseJavaModule` implementation on the legacy architecture. Shared logic moved to `AppstackReactNativeModuleImpl`.
- **Breaking:** `configure()` now rejects a fractional `logLevel`. `logLevel: 1.5` previously passed validation and was silently truncated to `1` by the native casts (`NSInteger` on iOS, `Double.toInt()` on Android); only the documented levels `0`, `1`, `2` and `3` are accepted. The error message is now `logLevel must be one of 0, 1, 2, or 3` (was `logLevel must be a number between 0 and 3`, which read as though `1.5` were valid).
- **Breaking:** `sendEvent` resolves `void` instead of `true`. The old `true` was misleading — it only ever meant "the call reached native", and was returned even when the native SDK went on to drop the event (automatic-only type, SDK disabled, buffer full, no connectivity). Nothing about delivery is observable from JavaScript, so the return value no longer implies it. Code branching on the result should stop doing so; `await`ing still works unchanged.
- **`sendEvent` now resolves the event type in JavaScript**, sending native an explicit `(type, name)` pair: a standard type with a `null` name, or the `CUSTOM` category with a name. This fixes a cross-platform divergence in which the *same call* behaved differently per platform: `sendEvent('MY_CUSTOM_EVENT')` — an unknown type with no separate name — was sent by iOS as a custom event named `MY_CUSTOM_EVENT`, while Android collapsed it to `CUSTOM` and then rejected it with `INVALID_EVENT_NAME` because no name had been supplied. Both platforms now receive identical arguments, and the native wrappers' guessing branches are no longer reachable from JavaScript.
- **A manual `INSTALL` is dropped before reaching native**, logging an error and resolving normally rather than throwing. Installs are recorded automatically and sending them by hand inflates install counts, which is why iOS already discarded them natively. The same guard covers the SDK's internal lifecycle events, which are not part of the public `EventType` API: those exist only in iOS's enum, so sending one by hand previously became a bogus *custom* event on Android alone. Resolving rather than rejecting keeps callers who harmlessly send a manual `INSTALL` today — a silent discard since 2.5.0 — from suddenly seeing failures.
- **Parameter values of `null` or `undefined` are stripped before the call reaches native.** Android already filtered them out (`filterValues { it != null }`) while iOS forwarded `NSNull`, so identical JavaScript produced a different payload per platform. Stripping is shallow, matching Android's behaviour; an empty result is sent as no parameters at all. `0`, `false` and `''` are real values and are preserved.
- **`parameters` is typed against a JSON-safe value type** (`Record<string, JsonValue | undefined>`) instead of `Record<string, any>`. Values outside that set — a `Date`, a class instance, a function — never survived the bridge intact; this makes that a compile error instead of a runtime surprise. `AppstackEventParameters` and `JsonValue` are exported for annotating your own payloads.
- **Android:** the native wrapper now treats an unrecognised event type as a custom event named after that type, matching iOS, instead of rejecting with `INVALID_EVENT_NAME`. Defence in depth only — the JavaScript wrapper no longer sends an unrecognised type, so this path is unreachable from JS; it exists so the divergence above cannot return if that invariant is ever broken.

### Removed
- **Breaking:** the positional `configure(apiKey, isDebug?, endpointBaseUrl?, logLevel?, customerUserId?)` signature, deprecated in 2.6.0, is gone. Only `configure(apiKey, { logLevel, customerUserId })` remains. `isDebug` and `endpointBaseUrl` are removed outright — neither was ever forwarded to the native SDKs, so no behaviour is lost by dropping them. A 2.x-style call now throws an error naming the replacement instead of silently ignoring the extra arguments, which would otherwise discard the `logLevel` and `customerUserId` that follow them.
  ```js
  // 2.x
  await AppstackSDK.configure(apiKey, false, undefined, 0, 'user_123');
  // 3.0
  await AppstackSDK.configure(apiKey, { logLevel: 0, customerUserId: 'user_123' });
  ```
- **Breaking:** `sendEvent(eventType, eventName, parameters)` is now `sendEvent(event, parameters)`. The middle `eventName` argument is gone. Pass a standard `EventType` for a standard event, or your own name for a custom one — there is no separate "custom" mode:
  ```js
  // before                                          // after
  sendEvent('PURCHASE', null, { revenue: 4.99 })  →  sendEvent(EventType.PURCHASE, { revenue: 4.99 })
  sendEvent('CUSTOM', 'user_attributes', params)  →  sendEvent('user_attributes', params)
  sendEvent('CUSTOM', 'APP_OPENED')               →  sendEvent('APP_OPENED')
  ```
  A three-argument call now rejects with a message naming the replacement, rather than silently binding the event name to `parameters` and shipping an event whose payload is its own name. (`sendEvent` is `async`, so every validation failure rejects the returned promise rather than throwing synchronously.) The two-argument `sendEvent('CUSTOM', 'my_event')` form — a custom event with no parameters — is rejected on the same grounds, since its name would otherwise land in `parameters`. `EventType` itself stays, and remains the recommended form; a plain string is accepted and resolved case-insensitively.
- **Breaking:** `EventType.CUSTOM` was removed. In the two-argument API you pass a custom event's name directly, so `CUSTOM` had no caller-facing meaning and was actively a footgun: `sendEvent(EventType.CUSTOM, params)` would have resolved as "standard type CUSTOM with no name", which iOS drops outright and Android sends with a null `event_name`. Removing it turns that into a compile error; the literal string `'CUSTOM'` is also rejected at runtime, with a message pointing at the custom-name form.
- **Breaking:** `isDebug` and `endpointBaseUrl` are removed from the exported `AppstackConfig` type.
- **iOS:** The native module no longer subclasses `RCTEventEmitter`. It never emitted any events (`supportedEvents` returned an empty array), and the inherited `addListener` / `removeListeners` methods were already unavailable on the New Architecture. Any code calling `new NativeEventEmitter(NativeModules.AppstackReactNative)` on the legacy architecture should be removed.
- The two deprecation `console.warn`s that 2.6.0 added for positional `isDebug` / `endpointBaseUrl` are gone with the signature they warned about.
- Deleted a stale, unwrapped duplicate of two `AppstackSDK.framework` slices that was committed directly under `ios/` (plus its orphaned `Info.plist`). It was not referenced by the podspec but was published in every npm tarball. The vendored framework at `ios/AppstackSDK.xcframework` is unaffected.

### Added
- In development builds (`__DEV__`), `sendEvent` logs a warning when the event string is not a recognised standard type, naming the custom event it became. This is the only place a misspelled standard event is catchable: a typo like `'PURCAHSE'` otherwise becomes a custom event with no error anywhere, silently losing the standard-event semantics that enhanced app campaigns optimise against. It is a heuristic — it also fires on legitimate custom names — so it is advisory, dev-only, and never gates the send.

### Fixed
- **iOS:** The SDK now builds when the host app forces our pod below iOS 15.0, instead of failing to compile. `AppstackASAAttribution` in the vendored framework requires iOS 15.0, and the podspec asks for a 15.0 deployment target — but React Native 0.74 writes its own minimum (13.4) onto every pod target after install, and that setting wins over the podspec. The build then stopped with `'AppstackASAAttribution' is only available in iOS 15.0 or newer`. The two Apple Search Ads calls are now behind a runtime `if #available(iOS 15.0, *)` check. Nothing changes for apps: the Objective-C layer already rejects both methods with `UNSUPPORTED_IOS_VERSION` below iOS 15.0, and Apple Search Ads attribution cannot work there anyway. iOS 15.0 remains the SDK's requirement.
- **iOS:** The podspec depended on `React-Codegen`, which is an unrelated third-party pod on the public CocoaPods trunk (React Native's pod is `ReactCodegen`). Dependencies are now installed via React Native's own `install_modules_dependencies` helper, which also supplies the codegen and static-framework header search paths that cannot be reproduced by hand. As a side effect, the React-Core header search path fix from 2.1.0 now applies on both architectures instead of only the legacy one.
- **Android:** Removed `cmakeListsPath: null` from `react-native.config.js`. It never disabled codegen autolinking as its comment claimed (`null` is falsy, so autolinking always fell through to the default generated path), and it obscured the real reason codegen never ran.
- Removed three hand-written files under `android/src/main/jni/` that imitated codegen output (`AppstackReactNativeSpec.{h,cpp}` and a `CMakeLists.txt` declaring a spec target). They contained no TurboModule code, were never built, and are now replaced by genuine generated artifacts.

## [2.6.0] - 2026-08-11

### Added
- `configure(apiKey, { logLevel, customerUserId })` — an options-object form that removes the need to skip the two deprecated positional parameters. Previously, setting `logLevel` or `customerUserId` meant writing `configure(key, undefined, undefined, 0, 'user_123')`; it is now `configure(key, { logLevel: 0, customerUserId: 'user_123' })`. This matches the named-parameter shape the Flutter plugin already exposes.
- `AppstackSDK.setCustomerUserId(customerUserId)` — sets or clears the customer user ID after `configure()`, for when the ID is only known once the user logs in. Calling `configure` a second time does not work, because a repeat `configure` is a no-op and ignores its `customerUserId`. It applies to every event sent from that point on; on iOS it also reaches events already buffered but not yet delivered. Clear it on logout so the previous user's ID stops being attached to later events. `null`, `undefined` and `''` all clear the stored ID — unlike `configure`, which rejects an empty string because it never clears. Safe to call at any time; last write wins.
- **iOS:** `getAttributionParams()` now always resolves with an `appstack_match_status` key telling you whether the attribution request succeeded: `matched`, `matched_no_params`, `organic`, `skipped`, `failed` or `not_configured`. Only `failed` is worth re-reading later; the rest are settled answers. Android does not report this key yet, so check for it rather than assuming both platforms return it.
- **iOS:** Attribution match outcomes are now visible in the SDK's console output at `logLevel` `0` (debug).

### Changed
- **iOS:** Updated `AppstackSDK.xcframework` to `4.5.0`, which adds the native setter behind `setCustomerUserId` along with the attribution match status.
- **Android:** Updated the native Appstack Android SDK dependency to `1.7.0`, which adds the native setter behind `setCustomerUserId`.
- **iOS:** An empty result from `getAttributionParams()` no longer means "not attributed" — read `appstack_match_status` instead.
- Passing `isDebug: true`, or any `endpointBaseUrl`, positionally now logs a `console.warn` pointing at the options object; their no-op values (`false` and `undefined`) stay silent. Both arguments remain accepted and continue to be ignored — neither has ever been forwarded to the native SDKs.

### Fixed
- **iOS:** `deleteUserData()` now also clears the stored customer user ID.
- **iOS:** A blank customer user ID is treated as absent instead of being sent as an empty string.
- **iOS:** A `setCustomerUserId` call made immediately after `configure()` is no longer overwritten by the value passed to `configure()`.

### Compatibility
- The positional signature `configure(apiKey, isDebug?, endpointBaseUrl?, logLevel?, customerUserId?)` is unchanged and still type-checks; the two forms are TypeScript overloads and are distinguished at runtime by whether the second argument is an object. All existing validation and error messages are preserved.

## [2.5.0] - 2026-08-06

### Changed
- **iOS:** Updated `AppstackSDK.xcframework` to `4.4.1`. Attribution matching now includes additional network context to improve match diagnostics.
- **Android:** Updated the native Appstack Android SDK dependency to `1.6.0`. Attribution matching now includes additional device and network context to improve match accuracy, and install attribution resolves more reliably on first launch. No additional app permissions are required.

### Fixed
- **iOS & Android:** `sendEvent` now ignores `INSTALL`, which the SDKs already track automatically. Sending it by hand previously double-counted installs; such calls are now discarded.

## [2.4.0] - 2026-07-21

### Changed
- **iOS:** Updated `AppstackSDK.xcframework` to `4.4.0`. Adds Mac Catalyst support to the prebuilt XCFramework and improves install detection and attribution reliability.
- **Android:** Updated the native Appstack Android SDK dependency to `1.5.0`.

## [2.3.0] - 2026-06-24

### Changed
- **iOS:** Updated `AppstackSDK.xcframework` to the latest release. Adds internal lifecycle events used for more reliable first-open and install detection (handled automatically by the SDK; not exposed in the public `EventType` API).

### Fixed
- **iOS:** Corrected inverted `debug`/`info` log levels in the SDK; the configured `logLevel` now maps to the intended verbosity.

## [2.2.1] - 2026-06-11

### Fixed
- **Android (Expo/EAS):** Fixed `package com.appstack.reactnative.com.appstack.reactnative does not exist` build error on Expo SDK 56 / React Native 0.84+. The new React Native Gradle plugin expands the package class name in `PackageList.java` to its fully-qualified name itself, so the fully-qualified `packageInstance` in `react-native.config.js` resulted in a duplicated package prefix. The instance is now declared unqualified, which works on both old and new toolchains.

### Added
- Integration tests (`integration-tests/run.sh` + CI matrix) that scaffold a fresh Expo app per supported SDK major (54/55/56), install the packed SDK tarball, run `expo prebuild` and build the native projects: Android (autolinking `PackageList.java` assertion + Gradle build) and iOS (`Podfile.lock` autolinking assertion + simulator `xcodebuild`, including a static-frameworks variant). Stable npm publishes are now gated on these tests passing (`-rc` tags still publish without them).

## [2.2.0] - 2026-06-05

### Changed
- **iOS:** Updated `AppstackSDK.xcframework`; the framework is now built with Swift 6.1.2 (previously 6.0.3).
- **iOS:** Improved install detection method for more reliable attribution of new installs.

### Fixed
- **Android:** Fixed K1 compiler error on unreachable types in `AppstackReactNativeModule` attribution params conversion.

## [2.1.0] - 2026-05-20

### Added
- `wrapperVersion` is now automatically passed to the native iOS and Android SDKs on configure, identifying the React Native wrapper version (e.g. `react-native-2.1.0`). This is handled internally and not exposed to the public API.

### Fixed
- **Android:** Removed calls to `AppstackAttributionSdk.flush()` which no longer exists in the Android SDK (events are now sent immediately, batching was removed). The `flush()` method is kept as a no-op for backward compatibility.
- **iOS (Expo/EAS):** Fixed `'React/RCTBridgeModule.h' file not found` build error on Expo SDK 55 / React Native 0.83+ by explicitly adding `React-Core` public and private header search paths to the podspec. These paths are no longer inherited automatically in newer React Native / Xcode 26 build environments.

## [2.0.5] - 2026-04-08

### Changed
- **iOS:** Update `Info.plist` and framework metadata for 4.0.5.


## [2.0.4] - 2026-04-08

### Changed
- **iOS:** Version sync with Flutter.

## [2.0.3] - 2026-04-08

### Changed
- **iOS:** Update `Info.plist` and framework metadata for 4.0.4.

## [2.0.2] - 2026-04-08

### Changed
- **iOS:** Update AppstackSDK to **4.0.2** (xcframework and bundled framework slices).
- **iOS:** Adjust configuration in `Config.swift` for improved attribution handling.
- **iOS:** Swift module interfaces now import UIKit, WebKit, and Darwin where required.
- **iOS:** Update `Info.plist` and framework metadata for 4.0.2-rc2.

## [2.0.1] - 2026-02-10

### Fixed
- **Release to maintain the synchronicity between version**

## [2.0.0] - 2026-02-10

### Fixed
- **Update iOS SDK to 4.0.1 that is now compiled without NonescapableTypes**

## [1.6.2] - 2026-02-04

### Fixed
- **Update iOS SDK to 3.6.2 that is now compiled without NonescapableTypes**

## [1.6.1] - 2026-02-04

### Fixed
- **iOS build:** Fixed some build errors linked to Swift 6.
- **Update iOS SDK to 3.6.0**

## [1.6.0] - 2026-02-04

### Fixed
- **iOS build:** Require Swift 6 for the `react-native-appstack-sdk` Pod so the vendored AppstackSDK.xcframework API is visible. Fixes "value of type 'AppstackAttributionSdk' has no member 'configure'" (and sendEvent, getAppstackId, getAttributionParams) when building with EAS or Xcode; the native framework was built with Swift 6 and exposes these methods only when the compiler has `$NonescapableTypes` (Swift 6). Clients must use **Xcode 16+** for iOS builds.
- **Update iOS SDK to 3.6.0**

### Added
- **README:** iOS build requirement (Xcode 16+, Swift 6) and Troubleshooting section for the above error, including Expo + expo-apple-targets.

## [1.5.1] - 2026-01-30

### Changed
- **Update Android SDK to 1.3.1**
- **Update iOS SDK to 3.5.1**
- **add customer user ID support on the React Native SDK to pass back this info to native SDKs**

## [1.5.0] - 2026-01-28

### Changed
- **Update Android SDK to 1.3.0**
- **Update iOS SDK to 3.5.0**
- **Refresh iOS SDK framework to add customer user ID support and async attribution params callback**

## [1.4.1] - 2026-01-15

### Added
- **Fix some bugs linked to Apple Search Ads attribution (upgrade to iOS 3.3.1)**

## [1.4.0] - 2026-01-14

### Added
- **Rollback some buggy features coming from 3.2.0 (upgrade iOS to 3.3.0)**

## [1.3.0] - 2026-01-02

### Added
- **New securities on iOS (upgrade to 3.2.0)**


## [1.2.0] - 2025-12-15

### Added
- **New matching method on Android (upgrade to 1.2.2)**
- **New securities on iOS (upgrade to 3.1.1)**

## [1.1.3] - 2025-12-09

### Added
- **Automatic data flushing on Android**
  - Android SDK now automatically flushes data when the app goes to background (`onHostPause`)
  - Data is also flushed when the app is destroyed (`onHostDestroy`)
  - Implements lifecycle listeners to detect app state changes
  - Matches the behavior of the native Android SDK
  - iOS continues to send data live, so no changes needed for iOS

## [1.1.2] - 2025-12-08

### Fixed
- **fix android build setup, worked**

## [1.1.1] - 2025-12-08

### Fixed
- **Tried to fix android build setup, didn't work**

## [1.1.0] - 2025-12-08

### Added
- **New `getAttributionParams()` method** across all platforms
  - Retrieve attribution parameters from both iOS and Android SDKs
  - Returns a Promise that resolves with an object containing all available attribution data
  - Fully typed with TypeScript support
  - Complete implementation across TypeScript, Objective-C, Swift, and Kotlin layers
  
### Changed
- **Updated iOS bridge files**
  - Added method declaration in `AppstackBridge.h`
  - Added static method implementation in `AppstackBridge.swift`
  - Added Objective-C export method in `AppstackReactNative.mm`
  
- **Updated Android bridge files**
  - Added `@ReactMethod` for `getAttributionParams()` with proper type conversion from Kotlin Map to React Native WritableMap
  - Supports String, Int, Double, Boolean, Long, and null value types
  
- **Updated TypeScript/JavaScript layer**
  - Added method to `AppstackSDKInterface`
  - Added implementation to main `AppstackSDK` class with error handling
  - Added method signature to TurboModule spec

### Updated
- **Homepage app**
  - Added UI section to display attribution parameters with styled visualization
  - Added "Get Attribution Params" button (purple color, #5856D6)
  - Displays retrieved parameters in a clean, readable format with key-value pairs
  - Shows alert with JSON formatted parameters on retrieval
  - Includes error handling and user feedback

## [1.0.4] - 2025-12-04

### Fixed
- **Complete Swift compatibility fix for EAS Build and standard iOS environments**
  - Updated Appstack SDK to version without experimental Swift feature dependencies
  - Removed conditional compilation guards from `AppstackBridge.swift`
  - Cleaned up EAS Build configuration by removing experimental Swift flags
  - SDK now works in all iOS build environments without requiring `$NonescapableTypes` feature flag
- **Fixed EventType enum compatibility**
  - Replaced `EventType(rawValue:)` initializer with `allCases.first` approach
  - Ensures compatibility across different Swift compiler versions

### Changed
- **Simplified iOS bridge implementation**
  - Removed all conditional compilation directives
  - Direct method calls to SDK without feature guards
- **Cleaned up build configuration**
  - Removed experimental Swift compiler flags from `eas.json`
  - Standard iOS build compatibility restored

## [1.0.3] - 2025-12-03

### Fixed
- **Fix iOS deployment target mismatch causing compilation errors**
  - Updated podspec to specify iOS 15.0 minimum deployment target to match AppstackSDK framework requirements
  - Previous iOS 13.0 specification caused compiler to strip SDK methods on conditional compilation directives
  - This was causing "missing member 'sendEvent', 'getAppstackId'" errors during pod install

## [1.0.2] - 2025-11-26

- **Fix a compatibility bug with older Swift version on iOS for sendEvent**

## [1.0.1] - 2025-11-14

- **Fix a bug of compilation on the android bridge**


## [1.0.0] - 2025-11-14

- **Update Appstack iOS SDK to version 3.0.0**
- **Update Appstack Android SDK to version 1.0.0 (from 0.0.15)**
- **BREAKING CHANGE: `sendEvent` method now accepts `parameters` object instead of `revenue` parameter**
  - Old: `sendEvent(eventType, eventName, revenue)`
  - New: `sendEvent(eventType, eventName, parameters)` where parameters can include `{ revenue: 29.99, currency: 'USD', ... }`
- **CRITICAL FIX: Fixed iOS and Android bridges to correctly pass `null` for name parameter on non-CUSTOM event types**
  - This was preventing events from being sent to the endpoint
  - Now matches the working Flutter SDK implementation
- **CRITICAL FIX: Fixed iOS Objective-C bridge to properly handle NSNull when parameters is null**
  - React Native converts JavaScript `null` to `NSNull`, which needs to be converted to `nil` for Swift
  - This was causing "JSON value '<null>' of type NSNull cannot be converted to NSDictionary" errors
- **Android: Removed `InitListener` requirement from `configure` method (simplified initialization)**
- **iOS: Updated bridge to support new SDK parameter-based event tracking**
- **Major SDK dependency updates for improved stability and performance**

## [0.0.22] - 2025-11-06

- **Add a isSdkDisabled() method to know if the SDK is disabled in one of the bridges**
- **Appstack iOS SDK new dependency: 2.6.3**
- **Appstack Android SDK new dependency: 0.0.15**

## [0.0.21] - 2025-10-29

- **Patch the getAppstackId() method to retrieve the install ID of a user without errors**

## [0.0.20] - 2025-10-29

- **DEPRECATED**
- **Patch the getAppstackId() method to retrieve the install ID of a user without errors**

## [0.0.19] - 2025-10-29

- **DEPRECATED**
- **Add the IDFA retrieval on iOS**
- **Add a getAppstackId() method to retrieve the install ID of a user**

## [0.0.18] - 2025-10-17

- **Update the documentation to remove useless warning, no modifications of code in this release**

## [0.0.17] - 2025-10-16

- **Update iOS SDK to 2.5.0 (using the new iOS SDK automatic release publication on public repo)**

## [0.0.16] - 2025-09-26

- **Update the podspec to support newArchBuild**
- **Update Android SDK version to 0.0.12**

## [0.0.15] - 2025-09-26

- **Make the React Native SDK supports 16KB pages without needing any modifications on app's side**
- **Update iOS SDK (still flagged as 2.2.0)**

## [0.0.14] - 2025-09-26

- **Release the probabilistic matching attribution on iOS (update iOS SDK version to 2.2.0)**

## [0.0.13] - 2025-09-23

- **Update the iOS bridge configuration to ensure that every command eas build works correctly**
- **Previously testing only with "npm run ios"**
- **now eas build --platform ios works too**

## [0.0.12] - 2025-09-22

## Changed
- **Update to last version the dependecy to android SDK**

## [0.0.11] - 2025-09-19

## Changed
- **Modified the regex defined in `react-native-appstack-sdk.podspec`**

## [0.0.10] - 2025-09-18

### Changed
- **BREAKING**: Switched `sendEvent` parameter order to `(eventType, eventName, revenue)` for better developer experience
- **BREAKING**: Updated all platform implementations (iOS, Android, TypeScript) to use new parameter order
- **BREAKING**: Updated all documentation and examples to reflect new parameter order

### Added
- **Enhanced Event Handling**: Improved event name resolution logic for better consistency
  - Non-CUSTOM event types now use the eventType value as the event name automatically
  - CUSTOM event types require an explicit eventName parameter (validation added)
- **Better Error Messages**: More descriptive error messages for invalid event configurations
- **Platform Consistency**: Unified behavior across iOS and Android platforms

### Fixed
- **Null Value Elimination**: Developers can now call `sendEvent(EventType.PURCHASE)` without needing null values
- **Event Name Resolution**: Fixed inconsistent event name handling between different event types
- **Validation Logic**: Added proper validation for CUSTOM event types requiring event names

### Migration Guide
```typescript
// OLD (0.0.9 and earlier)
await AppstackSDK.sendEvent(null, EventType.PURCHASE, 29.99);
await AppstackSDK.sendEvent('user_registration');

// NEW (0.0.10+)
await AppstackSDK.sendEvent(EventType.PURCHASE, null, 29.99);
await AppstackSDK.sendEvent(EventType.CUSTOM, 'user_registration');
```

## [0.0.9] - 2025-09-18

## Changed
- Tried to fix the SDK non-null values problem

## [0.0.8] - 2025-09-18

## Changed
- Tried to fix the SDK non-null values problem

## [0.0.7] - 2025-09-18

## Changed
- Tried to fix the SDK non-null values problem

## [0.0.6] - 2025-09-18

## Changed
- Tried to fix the SDK non-null values problem

## [0.0.5] - 2025-09-18

## Changed
- Updated the infrastructure of the SDK and the bridges to match the new methods signatures.

## [0.0.4] - 2025-09-18

## Changed
- Updated the version of the iOS SDK bridge.

## [0.0.3] - 2025-09-17

## Changed
- Change the version of the appstack-android-sdk from 0.0.2 to 0.0.9

## [0.0.2] - 2025-08-27

### Changed
- Removed mavenLocal references from Android build.gradle files to improve build consistency and avoid local dependency issues
- Streamlined Android build configuration for better compatibility across different development environments

### Fixed
- Resolved Android build issues related to local Maven repository dependencies

---

## [0.0.1] - 2025-08-27

### Added

#### Core SDK Features
- **SDK Configuration**: Initialize the SDK with your Appstack API key using `configure(apiKey: string)`
- **Event Tracking**: Send custom events with `sendEvent(eventName: string)` for user actions and app interactions
- **Revenue Tracking**: Track monetary events with `sendEvent(eventName: string, revenue: number | string)` supporting both number and string formats
- **Apple Search Ads Attribution**: Enable Apple Search Ads attribution tracking with `enableAppleAdsAttribution()` for iOS apps

#### iOS Platform Support
- **iOS 13.0+ Compatibility**: Full support for iOS 13.0 and above
- **SKAdNetwork Integration**: Built-in support for Apple's SKAdNetwork framework for privacy-compliant attribution
- **Apple Search Ads Attribution**: Track app installs from Apple Search Ads (requires iOS 14.3+)
- **CocoaPods Integration**: Seamless installation via CocoaPods with `pod install`

#### React Native Integration
- **TypeScript Support**: Full TypeScript definitions included for type-safe development
- **React Native 0.60+ Support**: Compatible with React Native 0.60 and newer versions using auto-linking
- **TurboModule Architecture**: Built on React Native's TurboModule system for optimal performance
- **Cross-platform API**: Consistent JavaScript API across iOS (with Android returning warnings)

#### Error Handling & Validation
- **Input Validation**: Automatic validation of API keys, event names, and revenue values
- **Custom Error Types**: Dedicated `AppstackError` class with specific error codes for different failure scenarios
- **Error Codes**: Comprehensive error code system including:
  - `INVALID_API_KEY`: Invalid or empty API key provided
  - `INVALID_EVENT_NAME`: Invalid or empty event name
  - `INVALID_REVENUE`: Invalid revenue value (NaN, etc.)
  - `CONFIGURATION_ERROR`: SDK configuration failures
  - `EVENT_SEND_ERROR`: Event transmission failures
  - `ASA_ATTRIBUTION_ERROR`: Apple Search Ads attribution errors
  - `UNSUPPORTED_IOS_VERSION`: iOS version compatibility issues
  - `PLATFORM_NOT_SUPPORTED`: Platform-specific feature usage on unsupported platforms

#### Developer Experience
- **Singleton Pattern**: Thread-safe singleton implementation for consistent SDK state management
- **Promise-based API**: Modern async/await support with Promise-based method signatures
- **Comprehensive Documentation**: Detailed inline documentation with JSDoc comments
- **Usage Examples**: Built-in code examples in the main SDK class documentation
- **Auto-linking Support**: Automatic native module linking for React Native 0.60+

#### SDK Architecture
- **Native iOS Framework**: Integration with AppstackSDK.xcframework for iOS functionality
- **React Native Bridge**: Efficient communication between JavaScript and native code
- **Event Queue Management**: Reliable event delivery with proper error handling and retry logic
- **Revenue Processing**: Automatic conversion and validation of revenue values from strings to numbers

#### Configuration Features
- **API Key Management**: Secure API key storage and validation
- **Platform Detection**: Automatic iOS platform detection with graceful Android degradation
- **Initialization Validation**: Proper SDK lifecycle management with initialization checks
- **Attribution Endpoint Configuration**: Support for custom attribution endpoints via Info.plist

#### Build System & Distribution
- **TypeScript Build Pipeline**: Automated TypeScript compilation with source maps
- **Multiple Output Formats**: CommonJS, ES Module, and TypeScript definition outputs
- **NPM Package**: Ready for distribution via NPM registry
- **React Native Builder Bob**: Professional build tooling for consistent package generation
- **Code Generation**: TurboModule spec generation for optimal native performance

### Platform Notes
- **iOS Only**: This initial release supports iOS only. Android methods show console warnings and return `false`
- **Minimum Requirements**: iOS 13.0+, React Native 0.60+, Node.js 16+, Xcode 14.0+
- **Attribution Requirements**: Apple Search Ads Attribution requires iOS 14.3+ and proper Info.plist configuration

### Technical Implementation
- **Memory Management**: Efficient memory usage with singleton pattern and proper cleanup
- **Thread Safety**: Main thread execution for native operations with async JavaScript API
- **Performance Optimized**: Minimal overhead with TurboModule architecture
- **Privacy Compliant**: Designed to work with Apple's privacy framework and ATT requirements
