# Client framework options for Android + web

Research for [#4](https://github.com/bourbest/vestigia/issues/4) (map: [#1](https://github.com/bourbest/vestigia/issues/1)). Feeds the decision in [#6](https://github.com/bourbest/vestigia/issues/6). Sources checked 2026-11-28.

## Question

Which framework(s) should build the Android app (browse Albums, upload selected Media, cache Sprites, later automatic gallery backup) and the web app (Chrome on Windows: bulk import of thousands of files from a folder, browse, write Adventures)? Solo developer, fluent in TypeScript/React and .NET.

## Gist

**Native Kotlin/Compose on Android + React/TypeScript on web.** The hard parts of both clients are platform APIs that no cross-platform framework abstracts: WorkManager/UIDT, Media3 and MediaStore on Android; folder access, IndexedDB and WebCodecs in Chrome. What the two clients could share is small (API contract, a browse grid). Generate the API client for both from one OpenAPI spec instead. Runner-up: Expo (React Native) + React web with a custom Kotlin Expo module for uploads and media. Avoid Flutter and Compose Multiplatform for the web app.

## What each client actually needs

| Need | Android | Web (Chrome, Windows) |
| --- | --- | --- |
| Resumable background upload | WorkManager / UIDT job, chunked upload | In-tab chunked upload, state in IndexedDB |
| Media processing (Sprites, Previews, see [#3](https://github.com/bourbest/vestigia/issues/3)) | Media3 Transformer, `MediaCodec` | Canvas / WebCodecs in a Worker |
| Pick input | Photo picker / MediaStore (gallery backup later) | Folder picker (`showDirectoryPicker` or `webkitdirectory`) |
| Google sign-in | Credential Manager | Google Identity Services |
| UI | Album grid, viewer, upload queue | Same, plus an import dashboard and Adventure editor |

Most of each column is platform API work, not UI. That is what decides the framework.

## Platform facts

### Android background upload

- WorkManager is the recommended API for work that must "persist across app restarts and device reboots", with network constraints (e.g. unmetered), retry with exponential backoff, and chaining. [developer.android.com/…/persistent](https://developer.android.com/develop/background-work/background-tasks/persistent)
- Long-running workers run as a foreground service with a notification via `setForeground()`; the docs name "bulk uploads or downloads (that cannot be chunked)" as a use case. Apps targeting Android 14+ must declare a foreground service type. **From Android 16, long-running workers can exhaust the app's job quota**; Google points to user-initiated data transfer (UIDT) jobs instead. [developer.android.com/…/long-running](https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/long-running)
- UIDT jobs (Android 14+, `JobScheduler`, `setUserInitiated(true)`) are exempt from standby-bucket quotas and "may be able to run for an extended period", but must be scheduled while the app is visible, and no Jetpack library wraps them. Google recommends WorkManager for "short duration and interruptible" transfers. [developer.android.com/…/uidt](https://developer.android.com/develop/background-work/background-tasks/uidt)
- What this means: upload in chunks (S3 multipart / tus style) so that each chunk is a short, interruptible unit WorkManager can retry. Use UIDT for a large manual batch on Android 14+. Automatic gallery backup is periodic WorkManager work. All of it is Kotlin-side code whichever framework draws the UI.

### Android media processing

- Media3 Transformer transcodes, trims and resizes on top of `MediaCodec` (hardware-accelerated), Android 6.0+. [developer.android.com/media/media3/transformer](https://developer.android.com/media/media3/transformer). The androidx/media repo is active (1.12.0-rc01, 2026-11-25: [github.com/androidx/media/releases](https://github.com/androidx/media/releases)).
- FFmpegKit, the usual cross-platform fallback for Flutter and React Native, is **archived** ([github.com/arthenica/ffmpeg-kit](https://github.com/arthenica/ffmpeg-kit)). In practice, a non-native framework reaches Media3 through a native module you write yourself.

### Google sign-in

- Android: Credential Manager is the current "Sign in with Google" API (Android 4.4+), with a bottom sheet and a button. Authorization (scopes) is a separate `AuthorizationClient`. [developer.android.com/identity/sign-in/credential-manager-siwg](https://developer.android.com/identity/sign-in/credential-manager-siwg)
- Web: Google Identity Services. The Flutter web plugin shows its constraints: sign-in only through the GIS-rendered button, ID token valid for 3600 s, no session management, so "consider using some user authentication system". [pub.dev/packages/google_sign_in_web](https://pub.dev/packages/google_sign_in_web)
- Every option gets a Google ID token. The backend must verify it and issue its own session. That is backend scope ([#5](https://github.com/bourbest/vestigia/issues/5), [#7](https://github.com/bourbest/vestigia/issues/7)), not a framework differentiator.

### Browser folder import

- `showDirectoryPicker()` is Chromium-only (experimental, "Limited availability"), needs HTTPS and a user gesture, and returns a directory handle. [developer.mozilla.org/…/showDirectoryPicker](https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker). The target is Chrome on Windows, so this is fine; `<input webkitdirectory>` is the cross-browser fallback.
- Surviving a closed tab: Uppy's Golden Retriever stores file state in IndexedDB so an upload can "continue uploading as if nothing happened" after a crash or tab close. [uppy.io/docs/golden-retriever](https://uppy.io/docs/golden-retriever/). With a `FileSystemDirectoryHandle` kept in IndexedDB, files can be re-read after a restart without picking again. That is the strongest reason to stay on plain web APIs.
- These are DOM/JS APIs. Plain TypeScript calls them directly. Every non-JS web framework reaches them only through interop.

## Options

### A. Native Kotlin/Compose (Android) + React/TS (web)

- Android: first-class WorkManager, UIDT, Media3, MediaStore, Credential Manager. No bridge.
- Web: direct DOM access for the folder picker, IndexedDB, Workers, WebCodecs. A mature upload ecosystem (Uppy) and a normal DOM for the Adventure editor (text, accessibility, later rich text).
- Sharing: no shared code. Share the **contract**: generate a Kotlin client and a TS client from one OpenAPI spec (natural with a .NET backend). The duplicated UI is roughly an Album grid, a viewer and a sign-in screen.
- Cost: two UI stacks, two build toolchains. Kotlin/Compose is the one new stack, and it is the officially documented one.

### B. Kotlin/Compose Multiplatform (Android + Wasm web)

- Android target is Stable. **Web (Kotlin/Wasm) is Beta** for both Kotlin and Compose Multiplatform. [kotlinlang.org/docs/multiplatform/supported-platforms.html](https://kotlinlang.org/docs/multiplatform/supported-platforms.html), [kotlinlang.org/docs/wasm-overview.html](https://kotlinlang.org/docs/wasm-overview.html). Compose for web went Beta in 1.9; its stated road to Stable includes "better accessibility" and `TextField` fixes. [whats-new-compose-190](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html). 1.13.0-rc01 (2026-11-18) stabilises some web config APIs but does not declare the web target Stable. [whats-new-compose-113](https://kotlinlang.org/docs/multiplatform/whats-new-compose-113.html), [releases](https://github.com/JetBrains/compose-multiplatform/releases)
- Renders to a canvas. HTML is embedded through `HtmlElementView` overlays; accessibility is "initial"; Wasm needs WasmGC (a JS fallback distribution exists). [whats-new-compose-190](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html)
- Browser APIs: the Kotlin/Wasm stdlib declares DOM and fetch; anything else (File System Access, WebCodecs) needs your own JS-interop declarations. [wasm-overview](https://kotlinlang.org/docs/wasm-overview.html)
- Verdict: best on paper for sharing (UI + logic), but the web app's core features (folder import, resumable state, worker-based media processing, a text editor) are exactly where the Beta, canvas-rendered target is weakest. A middle path is KMP for shared logic only, with a React web UI. It adds Kotlin/JS export complexity to save little.

### C. Flutter (Android + web)

- Android: background upload through plugins (`background_downloader` uses WorkManager/UIDT; "standard background tasks are limited to 9 minutes by WorkManager", with pause and resume across cycles; no web support). [pub.dev/packages/background_downloader](https://pub.dev/packages/background_downloader). Media3 needs a platform channel. FFmpegKit is archived.
- Web: Flutter says it suits app-centric SPAs, not text-rich content. On the web, "the file system is not accessible from the browser" and "isolates [are] not currently supported". [docs.flutter.dev/platform-integration/web/faq](https://docs.flutter.dev/platform-integration/web/faq). `file_picker` does **not** support directory picking on web. [pub.dev/packages/file_picker](https://pub.dev/packages/file_picker). Rendering is CanvasKit/Skwasm on WebGL. [renderers](https://docs.flutter.dev/platform-integration/web/renderers)
- Verdict: a new language (Dart), a weak fit for the web app's key feature, and native code still needed on Android. No.

### D. React Native / Expo + React web (or Expo web)

- Expo web: RN for Web is optional, "you can use React DOM directly", but DOM elements "won't render on native". [docs.expo.dev/workflow/web](https://docs.expo.dev/workflow/web/). Realistic setup: a monorepo sharing TS types, API client, state and validation; separate UI for each platform.
- Background upload: `expo-background-task` is periodic WorkManager work, minimum 15 min, stopped if the user kills the app. Not an upload engine. [docs.expo.dev/…/background-task](https://docs.expo.dev/versions/latest/sdk/background-task/). `expo-file-system` uploads: `sessionType` background is iOS-only; "Android … ignores it". [docs.expo.dev/…/filesystem](https://docs.expo.dev/versions/latest/sdk/filesystem/). `react-native-background-upload`: last release v6.6.0 in 2022-10, last push 2024-04 ([repo](https://github.com/Vydia/react-native-background-upload)). Effectively unmaintained.
- So the upload and Media3 work becomes **a custom Expo module written in Kotlin** ([docs.expo.dev/modules/overview](https://docs.expo.dev/modules/overview/)). You write the same Kotlin as in option A, plus a bridge.
- Verdict: plausible because of TS/React fluency and shared non-UI TS. But the native work does not go away, and RN adds an upgrade treadmill (Expo SDK, New Architecture) on top of Android's own.

## Comparison

| Criterion | A. Native + React | B. Compose MP | C. Flutter | D. Expo + React |
| --- | --- | --- | --- | --- |
| Code sharing | Contract only (OpenAPI) | High (UI + logic), web Beta | High (UI + logic) | TS logic/types; UI mostly split |
| Android resumable/background upload | Native WorkManager/UIDT | Native (same Kotlin) | Plugin, or channel to native | Custom Kotlin module |
| Media3 / native media | Direct | Direct (androidMain) | Platform channel | Custom Kotlin module |
| Google sign-in | Credential Manager + GIS | Same, via expect/actual + interop | Plugin, web button-only | Library + GIS |
| Browser folder import + resume | Direct DOM APIs, Uppy | JS interop, canvas UI | No directory picker in `file_picker`; interop | Direct (React DOM) |
| Web maturity | Mature | Beta | Stable but canvas, not for text-rich content | Mature (React DOM) |
| Maintenance (solo) | 2 stacks, both official and stable | 1 stack, Beta web churn | 1 stack + new language + native bits | 2.5 stacks (RN + Kotlin module + web) |

## Recommendation

Option **A**. The deciding facts:

1. Android uploads, gallery backup and Media3 must be Kotlin in every option. Only A avoids a bridge.
2. The web app's defining feature (thousands of files from a folder, resumable across tab restarts, processed in Workers) is plain Chromium DOM API work. Only React/TS (A, D) calls it without interop.
3. Little UI is shared, so the cross-platform UI gain is small compared to the Beta (B) or new-language (C) cost.

Choose D instead only if writing Compose UI is the bigger pain. Even then, budget for the Kotlin upload/Media3 module.

## Open points for [#6](https://github.com/bourbest/vestigia/issues/6)

- Is skipping a separate React Native layer acceptable, given that Compose UI is new to the developer?
- Upload protocol (S3 multipart vs tus) is set by [#8](https://github.com/bourbest/vestigia/issues/8) and [#5](https://github.com/bourbest/vestigia/issues/5). Both clients need chunked, resumable uploads.
- Browser Preview transcoding (WebCodecs vs ffmpeg.wasm) is [#3](https://github.com/bourbest/vestigia/issues/3). It does not change the web framework choice.
