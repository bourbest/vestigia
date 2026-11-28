# Client-side Sprite and Preview generation

Research for [#3](https://github.com/bourbest/vestigia/issues/3), part of map [#1](https://github.com/bourbest/vestigia/issues/1).
Terms follow [GLOSSARY.md](../GLOSSARY.md): **Original** (untouched), **Sprite** (small still for browsing), **Preview** (lightweight streamable video).

## Verdict

**Feasible. The backend never has to transcode.** Both clients have hardware-accelerated decode/encode APIs:

- **Android:** Media3 Transformer for Previews, `ImageDecoder` / `MediaMetadataRetriever` (or Coil) for Sprites. HEIC and HEVC decode natively.
- **Browser (Chrome on Windows):** WebCodecs plus a WebCodecs-based container library (Mediabunny) for Previews, and `createImageBitmap` + `OffscreenCanvas` for Sprites. Both run in Web Workers.
- **ffmpeg.wasm is not viable for bulk import.** Its own benchmark puts it at 0.04x to 0.08x native speed, and it caps files at 2 GB.
- **There are two holes in the browser.** Chrome has **no native HEIC decode**, so HEIC needs a WASM decoder (libheif). Chrome decodes **HEVC in hardware only**, so a PC with no HEVC-capable GPU cannot make a Preview from an HEVC video. When that happens, upload the Original anyway and flag it so a capable client generates the derivatives later (see [Fallback](#when-the-browser-cannot-decode-an-input)).

## Recommended outputs

| Derivative | Format | Size | Rough weight | Why |
|---|---|---|---|---|
| Sprite (photo and video) | WebP, quality ≈ 0.75 | long side 512 px, EXIF orientation applied | ~30–60 KB (estimate) | Chrome encodes WebP from canvas since v50 and Android encodes it natively. AVIF has no canvas encoder in browsers and needs Android 14+ via `MediaCodec`, so it is not worth it. |
| Preview (video) | MP4 (H.264 High/Main + AAC-LC), `moov` before `mdat` (fast start) | short side 720 px, ≤ 30 fps, ~2 Mb/s video, 128 kb/s stereo audio, SDR | ~15–17 MB per minute | H.264 is the only video codec every target encodes (Android Main profile since 6.0) and plays. 720p at 2 Mb/s is Android's own recommended HD encoding profile. |

Sources: [Android media formats](https://developer.android.com/media/platform/supported-formats) (encoder table, the "HD 720p … 2 Mbps … AAC-LC" profile, and the rule that `moov` must precede `mdat` for HTTP streaming); [caniuse: canvas toBlob WebP](https://caniuse.com/mdn-api_htmlcanvaselement_toblob_type_parameter_webp).

- Safari has **no** canvas WebP encode. If a web client ever runs in Safari, fall back to JPEG. `toBlob` silently falls back to PNG for unsupported types, so check `blob.type` ([MDN toBlob](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob)).
- Storage check for the budget in #1: at ~16 MB/min, 10 hours of video makes about 10 GB of Previews. Sprites are negligible (10,000 × 50 KB ≈ 0.5 GB).
- HDR (HLG/Dolby Vision from phones) must be tone-mapped to SDR for the Preview. Android does this natively (below). In the browser it is unverified (see [Risks](#risks-to-prototype)).

## Android

| Need | API | Facts |
|---|---|---|
| Preview | [Media3 Transformer](https://developer.android.com/media/media3/transformer) | Built on `MediaCodec` (hardware) plus OpenGL, API 23+. Set `setVideoMimeType(VIDEO_H264)`, `setAudioMimeType(AUDIO_AAC)`, `Presentation.createForHeight(720)` ([transformations](https://developer.android.com/media/media3/transformer/transformations)). Outputs MP4 through `InAppMp4Muxer` ([supported formats](https://developer.android.com/media/media3/transformer/supported-formats)). |
| HDR → SDR | Transformer `setHdrMode(...)` | OpenGL tone-mapping from API 29, `MediaCodec` tone-mapping from API 31 on some devices and on all API 33+ devices that capture HDR ([supported formats](https://developer.android.com/media/media3/transformer/supported-formats)). Android's guidance for a backend without HDR is "Tone map from HLG to SDR before upload using transformer APIs" ([media formats](https://developer.android.com/media/platform/supported-formats)). |
| HEVC input | `MediaCodec` | HEVC decoder on Android 5.0+ ([media formats](https://developer.android.com/media/platform/supported-formats)). |
| Photo Sprite | `ImageDecoder` (API 28) with a target size, or Glide/Coil | HEIF decode on Android 9+ (device optional; check `ImageDecoder.isMimeTypeSupported("image/heif")`). AVIF decode on 12+. WebP encode via `Bitmap.compress` ([media formats](https://developer.android.com/media/platform/supported-formats)). |
| Video Sprite | `MediaMetadataRetriever.getScaledFrameAtTime(...)`, or Coil `coil-video` with `videoFrameMillis` | "If you don't need a full-resolution frame (for example … a thumbnail), use getScaledFrameAtTime()" ([MediaMetadataRetriever](https://developer.android.com/reference/android/media/MediaMetadataRetriever)); [Coil videos](https://coil-kt.github.io/coil/videos/). |

Speed for a 1-minute 4K phone video converted to a 720p H.264 Preview: **estimate ~10–30 s on a recent phone** (hardware decode, GPU scale, hardware encode, all faster than real time). None of the official docs give a number. Measure it on the target phone in the prototype. Run it in a foreground service or WorkManager job so a long upload batch survives the app going to the background.

## Browser (Chrome on Windows, bulk import)

### Building blocks

- **WebCodecs** (`VideoDecoder`, `VideoEncoder`, `ImageDecoder`): Chrome/Edge 94+, Firefox 130+, Safari 26+ ([caniuse](https://caniuse.com/webcodecs)). It uses the browser's codecs, "often accelerated by hardware" ([Chrome WebCodecs](https://developer.chrome.com/docs/web-platform/best-practices/webcodecs)). It **has no demuxer or muxer**, so containers need a library. Check every config first with `isConfigSupported()`.
- **Mediabunny** (MPL-2.0, pure TypeScript, zero dependencies): reads and writes MP4/MOV/WebM/MKV. Its Conversion API does transcode, resize (`width`/`height`/`fit`) and rotate on top of WebCodecs, and streams from a `File` with low memory use. After `Conversion.init` it reports `isValid` and `discardedTracks[].reason` (for example `undecodable_source_codec`). `canDecode`/`canEncode` helpers and `registerDecoder`/`registerEncoder` let you plug in custom (e.g. WASM) codecs. An `@mediabunny/aac-encoder` extension exists for browsers that lack a native AAC encoder. Sources: [repo](https://github.com/Vanilagy/mediabunny), [conversion guide](https://mediabunny.dev/guide/converting-media-files), [codecs guide](https://mediabunny.dev/guide/supported-formats-and-codecs).
- **Stills:** `createImageBitmap(blob, { resizeWidth, resizeQuality: "high", imageOrientation: "from-image" })` decodes and downscales in one step, also inside workers. Then use `OffscreenCanvas.convertToBlob({ type: "image/webp" })` ([MDN createImageBitmap](https://developer.mozilla.org/en-US/docs/Web/API/Window/createImageBitmap)). For a video Sprite, decode one frame near the start with WebCodecs (or Mediabunny) and draw it the same way.
- **Bulk source:** `showDirectoryPicker()` returns a directory handle to walk recursively. It needs a secure context and a user gesture, and it works in Chrome/Edge only ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker)). `<input type=file webkitdirectory>` is the fallback.

### HEVC (most phone videos, including iPhone)

- Chrome has shipped HEVC decode in `<video>`, MSE and WebCodecs since M107 (8-bit) and M108 (10-bit). On Windows it uses D3D11VA, so **no Microsoft "HEVC Video Extensions" are needed** (Edge and Firefox do need them). Official Chrome builds have **no software HEVC fallback**: without a capable GPU (roughly Intel HD 4400+, NVIDIA GTX 645+, AMD RX 460+), decoding fails. Detect it with `VideoDecoder.isConfigSupported({ codec: "hev1.1.6.L120.90", codedWidth: 3840, codedHeight: 2160 })` wrapped in try/catch. Source: [StaZhu/enable-chromium-hevc-hardware-decoding](https://github.com/StaZhu/enable-chromium-hevc-hardware-decoding), maintained by the Chromium contributor who landed the feature.
- H.264 **encode** in Chrome defaults to `hardwareAcceleration: "no-preference"`, which tries hardware first and then software. `"prefer-hardware"` is treated as a hard requirement in Chrome ([W3C talk by the WebCodecs spec editor](https://www.w3.org/2021/03/media-production-workshop/talks/chris-cunningham-webcodecs-videoencoderconfig.html); [MDN configure](https://developer.mozilla.org/en-US/docs/Web/API/VideoEncoder/configure)). Leave it on the default.

### HEIC (iPhone photos)

- **No browser except Safari 17+ decodes HEIC.** Chrome does not ([caniuse heif](https://caniuse.com/heif)).
- Use **libheif compiled to WASM** (LGPL, libde265 HEVC decoder) ([libheif](https://github.com/strukturag/libheif)) in a worker pool. Expect roughly 0.5–2 s per 12 MP photo (estimate, measure it). At 4 workers, 2,000 HEIC photos take about 10–15 min. That is acceptable for a background import, but it is the slowest part of the browser pipeline.
- Possible optimisation for the prototype: a HEIC file usually embeds a small `thmb` image item. Decoding only that item for the Sprite is much cheaper than decoding the full tile grid.

### Speed for a 1-minute 4K30 video (1,800 frames) converted to a 720p Preview

| Path | Estimate | Basis |
|---|---|---|
| WebCodecs (HW decode + HW/SW H.264 720p encode) through Mediabunny | **~15–40 s** | Hardware 4K decode runs well above real time, and a 720p H.264 encode is cheap. Estimate only: none of the docs give a benchmark. |
| ffmpeg.wasm (core-mt) | **many minutes (≈ 10+ min)** | Its own benchmark: `ffmpeg -i input.webm output.mp4` takes 5.2 s native, 128.8 s single-thread (0.04x) and 60.4 s multi-thread (0.08x) ([ffmpeg.wasm performance](https://ffmpegwasm.netlify.app/docs/performance)). 4K HEVC software decode is worse still. |

Photos converted to WebP Sprites through `createImageBitmap`: tens of ms per JPEG (estimate). Thousands of files are dominated by upload bandwidth, not generation.

### Memory and limits

- **ffmpeg.wasm:** "2 GB, which is a hard limit in WebAssembly". The input lives in its in-memory file system. The multi-thread build is about 2x faster but "consume[s] a lot more memory and cpu" and is "more unstable" ([FAQ](https://ffmpegwasm.netlify.app/docs/faq)). This rules out long 4K files, which are often more than 2 GB.
- **WebCodecs:** decoded `VideoFrame`s hold GPU/native memory (a 4K NV12 frame is ≈ 12 MB). Call `frame.close()` immediately ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/VideoFrame/close)). Hardware decoders have small frame pools, so unclosed frames stall the decoder. Apply backpressure on `decodeQueueSize` and the `dequeue` event ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/VideoDecoder/decodeQueueSize)). Mediabunny handles this internally.
- **Concurrency:** run **1 video conversion at a time** (the hardware decoder and encoder are shared resources) alongside **N image workers** (N ≈ cores − 2). Stream inputs from `File`/`FileSystemFileHandle`, never by reading whole files into `ArrayBuffer`s. Make the import resumable, keyed by file path, size and mtime, because a tab can close mid-import.

## When the browser cannot decode an input

Typical cases: HEVC on a GPU without HEVC decode, odd codecs (ProRes, MJPEG AVI, old 3GP), HEIC if the WASM decoder fails, and 10-bit HDR edge cases.

1. **Always upload the Original.** Deriving must never block the upload, because the Original is the backup.
2. **Detect the failure up front:** use Mediabunny `conversion.isValid` / `discardedTracks` (`undecodable_source_codec`), or `VideoDecoder.isConfigSupported` / `ImageDecoder.isTypeSupported`.
3. **Sprite fallback:** try a cheaper path first (embedded HEIC `thmb`, or the first decodable keyframe). If that fails, store none and let the UI show a type placeholder ("video", "HEIC").
4. **Flag the Media as "derivatives pending"** on the backend, which is just metadata. Any capable client signed in by the uploader (or any Contributor) picks pending items up later: the Android app always can for HEVC/HEIC, and so can another PC. The backend still never transcodes.
5. **Optional WASM decoder** registered through Mediabunny `registerDecoder` (e.g. a libde265 build for HEVC). It works but runs at software-WASM speed (minutes per minute of 4K), so treat it as a last resort and do not make it the default.
6. Until a Preview exists, a Reader can still download the Original.

## Risks to prototype

- **HDR → SDR in the browser.** iPhone and Android HLG/Dolby Vision HEVC will look washed out if 10-bit BT.2020 frames are encoded as SDR H.264 without tone-mapping. Check whether Chrome's `VideoFrame` → canvas/WebGL path tone-maps on Windows, or whether a WebGL tone-map shader is needed.
- **Rotation metadata.** Phone videos carry a rotation matrix. Confirm Mediabunny applies it (its docs say `width`/`height` apply after rotation).
- **AAC encode availability** in WebCodecs on the target Windows machines (`AudioEncoder.isConfigSupported({ codec: "mp4a.40.2" })`). Fall back to `@mediabunny/aac-encoder`.
- **Real timings.** Measure on the family's actual PC and phones: 4K60 HEVC iPhone clip, 4K30 Android clip, 2,000-photo HEIC folder.

## Unverified claims

All speed numbers above are estimates except the ffmpeg.wasm benchmark. The HEVC GPU list and Chrome's HEVC behaviour come from the Chromium contributor's repo, not from a google.com page. The Chrome WebCodecs encoder fallback order comes from a 2021 talk by the spec editor.
