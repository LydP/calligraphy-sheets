# Can a browser app turn scans and photos of lettering into clean exemplars?

Research for issue #3. Researched 2026-12-11.

**Question.** Can a browser-only app with no server run the whole image pipeline that turns a scan or phone photo of broad-edge lettering into clean, scalable **exemplars** for the **hand library**? How does that compare with a desktop app? Storage is part of the question because it depends on the platform.

**Short answer.** Yes. Every step of the pipeline is possible in a modern browser with libraries that already exist, have permissive licences, and run on WebAssembly. A 300 dpi A4 page takes well under a second per step. A 600 dpi page takes about 1–1.5 s per step. In my benchmark, native OpenCV was about 10–100× faster, but browser speed is already fast enough to use interactively. The browser's real weak points are elsewhere:

1. Canvas size on iOS is limited to 16.7 MP. That is smaller than a 600 dpi A4 page.
2. Safari may delete stored data.
3. Chrome and Edge are the only browsers that let the app read and write a real folder.
4. Chrome, Firefox and Edge can't decode iPhone HEIC photos.

The tracer that gives the best calligraphic quality, Potrace, is GPL-2.0-or-later. A permissive alternative, VTracer (MIT/Apache-2.0), is available.

---

## 1. Verdict per pipeline step

| # | Step | Browser (static, no server) | Desktop (Python + OpenCV, or Tauri/Electron) | Notes |
|---|------|------------------------------|----------------------------------------------|-------|
| 1 | Decode the input (JPEG/PNG/TIFF/HEIC) | **Feasible, with gaps.** JPEG, PNG and WebP decode natively. HEIC decodes only in Safari 17+ [C1]. TIFF needs a JS/wasm decoder (not investigated). | **Feasible.** OpenCV/Pillow read everything. | HEIC is the usual iPhone format. Workarounds: a libheif wasm build (LGPL) [S16, S17], or ask users to export JPEG. |
| 2 | Perspective/skew correction, including finding page corners | **Feasible.** OpenCV.js includes `Canny`, `findContours`, `approxPolyDP`, `minAreaRect`, `getPerspectiveTransform`, `warpPerspective` and `findHomography` [S1]. jscanify (MIT) wraps this pipeline [S6]. | **Feasible.** Same API, natively. | Automatic detection needs a plain, contrasting background [S6], so always offer a 4-corner drag fallback. A homography doesn't fix page curl or lens distortion. |
| 3 | Uneven lighting and thresholding | **Feasible.** OpenCV.js has `adaptiveThreshold` (mean/Gaussian), Otsu, `morphologyEx`, `createCLAHE` and `divide` [S1]. VTracer has built-in Bradley–Roth adaptive thresholding [S4]. | **Feasible, with more choice.** scikit-image (BSD) adds Sauvola and Niblack [S12]. Potrace's `mkbitmap` adds a high-pass filter and pre-scaling [S10]. | Background normalisation (divide by an estimated background) and then a global or adaptive threshold works in both. Sauvola isn't in the default OpenCV.js build, but it is about 30 lines of JS on an integral image. |
| 4 | Noise and paper-texture cleanup | **Feasible.** OpenCV.js has `medianBlur`, `GaussianBlur`, `bilateralFilter`, morphology, `inpaint`, and small-component removal with `connectedComponentsWithStats` [S1]. Tracers also have speckle filters (`turdsize`, `filterSpeckle`, `pathomit`) [S2, S4, S5]. | **Feasible, with more choice.** `fastNlMeansDenoising` is available natively but **not** in OpenCV.js [S1]. | Removing speckles by component area is the method that matters for ink on paper. Non-local-means is a nice extra, not a requirement. |
| 5 | Segmenting letters and words | **Feasible.** OpenCV.js has `connectedComponents(WithStats)` and `findContours` [S1]. An assisted manual crop is ordinary canvas UI. | **Feasible.** | Fully automatic segmentation is unreliable for calligraphy in either environment. Letters touch, joins link them, and *i*/*j* dots come apart. Plan on suggested boxes that the user adjusts. |
| 6 | Vectorising to outlines | **Feasible, good quality.** esm-potrace-wasm (GPL-2.0) [S2], @visioncortex/vtracer (MIT/Apache-2.0) [S4], imagetracerjs (Unlicense) [S5]. | **Feasible.** potrace CLI, pypotrace/potracer (GPL) [S13], vtracer for Python (MIT/Apache) [S13]. | Tracing one letter takes about 10–30 ms in every tracer I measured (§4). Outline tracing is the right model for broad-edge work because strokes are filled shapes. Centreline tracing would lose the thick–thin contrast. |
| 7 | Store exemplars and the hand library | **Feasible, with caveats.** IndexedDB and OPFS work everywhere. Real-folder access works only in Chromium. Safari evicts data after 7 days without use, except for home-screen web apps (§6). | **Feasible, no caveats.** Plain files on disk. | Storage is the strongest argument for desktop or an installed PWA. |
| 8 | Scale onto **practice sheets** at any **nib width** and opacity | **Feasible.** SVG paths scale without loss, and opacity is a single attribute. | **Feasible.** | This is the reason to vectorise rather than keep bitmaps. The **fade sequence** is just repeated paths at lower opacity. |

---

## 2. Step-by-step detail

### 2.1 Perspective and skew (photos)

- **OpenCV.js includes the functions we need.** The official OpenCV.js export whitelist includes `findContours`, `approxPolyDP`, `contourArea`, `arcLength`, `minAreaRect`, `Canny`, `HoughLines`, `getPerspectiveTransform`, `warpPerspective` and (from calib3d) `findHomography` [S1].
- **jscanify** (MIT, 1.4.3) already detects paper and warps it. It runs Canny, Gaussian blur, an Otsu threshold and `findContours`, takes the largest contour, finds its corners, then calls `getPerspectiveTransform` and `warpPerspective`. I confirmed this by reading its source [S6]. The README warns that detection works best "on a flat surface with a solid background color" [S6]. The library is about 7.5 KB, but it needs OpenCV.js.
- **jsfeat** (MIT) is a much lighter alternative. It has `canny`, `warp_perspective`, `warp_affine`, `compute_integral_image` and Homography2D with RANSAC [S7], but no contour finding or connected components. Its last commit was in March 2018 [S7], so treat it as unmaintained.
- **Limitation (both platforms).** A perspective transform maps one flat plane to another. It doesn't remove page curl, bound-book gutters or barrel distortion, so a flat page should be part of the capture guidance.

### 2.2 Uneven lighting and thresholding

- OpenCV.js has `adaptiveThreshold`, `threshold` (including Otsu), `equalizeHist`, `createCLAHE` and `morphologyEx` [S1].
- **VTracer** has a black-and-white mode with an option for "Bradley–Roth adaptive thresholding for uneven lighting" (`adaptiveWindow`, `adaptiveT`, default 15) [S4]. For simple inputs, it could do thresholding and tracing in a single wasm call.
- Potrace's own man page warns that its built-in greymap-to-bitmap conversion is "very crude" and recommends `mkbitmap` instead [S9]. `mkbitmap` removes background shading with a high-pass filter and scales up with interpolation *before* thresholding, which preserves detail [S10]. Both techniques are easy to reproduce with OpenCV.js primitives (`resize` with `INTER_CUBIC`, then blur/divide).
- The desktop gets extra options from scikit-image: `threshold_sauvola` (the Sauvola & Pietikäinen document-binarisation method), `threshold_niblack` and `threshold_local` [S12]. None of them is required.
- **A performance trap I measured (§4).** Background estimation with a large elliptical structuring element at full 600 dpi resolution took **142 s** in OpenCV.js, against 0.6 s natively. Downsampling 8×, estimating the background, then upsampling took **0.46 s** and gives an equivalent flat-field result. In browser code, design every large-kernel operation around a downsampled image.

### 2.3 Noise and paper texture

- Available in OpenCV.js: `medianBlur`, `GaussianBlur`, `bilateralFilter`, `morphologyEx`, `inpaint`, `connectedComponentsWithStats` [S1].
- **Not in OpenCV.js:** `fastNlMeansDenoising` (it's absent from the photo-module whitelist) [S1]. It is available natively in opencv-python [S11].
- Every tracer has its own speckle suppression: Potrace `turdsize` ("suppress speckles of up to this many pixels", default 2) [S9], VTracer `filterSpeckle` [S4], imagetracerjs `pathomit` (default 8) [S5].

### 2.4 Segmentation into letters and words

- `connectedComponents` and `connectedComponentsWithStats` are whitelisted in OpenCV.js [S1]. In my synthetic benchmark, labelling a 600 dpi A4 page took 0.16 s (§4).
- My assessment, not taken from a source: calligraphy breaks the rule "one component = one letter". Joined hands link letters, letters can touch at the baseline, and *i*, *j* and punctuation have separate parts. The right design in either environment is to suggest boxes from component bounding boxes and let the user merge, split or drag them. This is UI work, not image processing, so it doesn't favour either platform.

### 2.5 Vectorisation: quality for calligraphic strokes

**Why outline tracing fits.** A broad-edge stroke is a filled region whose width changes with direction. Tracing its outline keeps the thick–thin contrast, the sharp entry and exit cuts, and the hairlines, as long as they survived thresholding.

**Potrace** (C, v1.16, 2019) [S8]:
- `alphamax` controls corners: "The smaller this value, the more sharp corners will be produced. … If this parameter is 0 … the output is a polygon. If … greater than 4/3, then all corners are suppressed" (default 1) [S9]. Broad-edge entry and exit cuts are true corners, so expect to tune it below 1.
- `opttolerance` (default 0.2) trades fewer Bézier segments against accuracy. `-u` quantises output coordinates (default 1/10 px) [S9].
- The result is smooth curves and "not 'jaggy' like a bitmap" [S8]. Potrace is the reference tracer, used widely, for example in Inkscape.

**Browser builds of Potrace:**

| Package | Licence | Notes |
|---|---|---|
| `esm-potrace-wasm` 0.5.1 (tomayac) | **GPL-2.0** [S2, S14] | An Emscripten wasm build with options `turdsize`, `turnpolicy`, `alphamax`, `opticurve`, `opttolerance` and `pathonly`. Accepts canvas, ImageData, ImageBitmap and Blob. Used by SVGcode [S2]. Its `dist/index.js` is 76 KB raw, 30 KB gzipped (I measured this). Last publish August 2026 [S14]. |
| `potrace-wasm` 1.0.4 (IguteChung) | GPL-2.0 [S14] | The upstream of the above. |
| `potrace` 2.1.8 (tooolbox, a pure-JS port) | GPL-2.0 [S14] | Built for Node with Jimp. Last publish July 2020 [S14]. |
| `kilobtye/potrace` (a pure-JS port) | GPL-2.0 [S15] | The README says "No longer maintained". |
| `potrace-js` 0.0.6 (casperlamboo) | npm says **ISC**, but the repository has no licence file and calls itself a fork "based on" kilobtye/potrace [S14, S15] | **Licence red flag.** A derivative of GPL code can't be relicensed as ISC. Avoid it. |

**VTracer** (Rust, MIT; npm and PyPI packages `MIT OR Apache-2.0`) [S4, S13]:
- `spline`, `polygon` and `pixel` modes, `cornerThreshold` (default 60°), `spliceThreshold`, `filterSpeckle`, a `simplify` tolerance, and a black-and-white mode with adaptive thresholding [S4].
- Its README says it "skips Potrace's expensive optimal-polygon search in favor of a fast, linear pipeline" and that it was built for gigapixel scans [S4].
- **Packaging caveat.** The npm package `@visioncortex/vtracer` 1.0.0 is built with `wasm-pack build --target nodejs` [S4]. A browser needs a `--target web` build. The repository's `webapp/` folder contains a wasm-pack browser app [S4], so a browser build is a known path, but it means building from source with Rust. The wasm file is 705 KB raw (from unpkg metadata).
- The repository is very active (pushed on 2026-12-11, about 7.7k stars) [S15].

**imagetracerjs** (Unlicense, 1.2.6) [S5]:
- Pure JS, 47 KB raw / 12 KB gzipped (I measured this). It fits only straight lines and **quadratic** splines, and lists "cubic splines" as an unimplemented idea. Its docs warn "Out of memory can happen easily with big images" [S5]. Last push November 2023 [S15].
- I'd expect lower curve fidelity than Potrace for calligraphic curves. Use it as a fallback only.

**Hairlines are a capture-resolution problem, not a tracer problem.** This is my arithmetic plus an assumption: I assume a hairline is roughly 0.1–0.2 mm wide. One pixel is 0.085 mm at 300 dpi and 0.042 mm at 600 dpi. A 0.1–0.2 mm hairline is therefore only about 1–2.5 px wide at 300 dpi, and about 2.5–5 px at 600 dpi. A 12 MP phone photo (4032 px across a 297 mm page) gives about 13.6 px/mm, roughly 345 dpi, but only if the page fills the frame. A hairline 1–2 px wide can be broken by thresholding or removed by speckle filters. **Recommend 600 dpi scans, or photos taken close up of only the lettering area.** In my synthetic test, 2 px hairlines survived at 300 dpi. That test had sharp ink and no scanner blur, so it is optimistic.

### 2.6 OpenCV.js and alternatives

| Option | Licence | Size (measured) | Coverage for this pipeline |
|---|---|---|---|
| OpenCV.js 4.13 (docs.opencv.org prebuilt) | Apache-2.0 [S3] | **10.96 MB raw / 3.54 MB gzipped** | Everything except `fastNlMeansDenoising` and Sauvola [S1] |
| `@techstark/opencv-js` 5.0.0-release.1 (npm, TypeScript types) | Apache-2.0 [S3a] | 13.30 MB raw / 3.75 MB gzipped | Same. Types "may not be up to date" [S3a] |
| Custom OpenCV.js build | Apache-2.0 | Smaller (not measured) | `build_js.py --config` takes your own export whitelist [S1a], so you can cut it down to about 20 functions |
| jsfeat | MIT [S7] | Small | Warp, Canny, integral image. No contours or components. Unmaintained since 2018 |
| Pure canvas / hand-written JS | — | Tiny | Thresholds, integral-image adaptive threshold, a homography warp and component labelling are all simple algorithms. More code to write and test |
| WebGL / WebGPU shaders | — | Tiny | Fast per-pixel filters. Not needed at these speeds. Adds complexity |

OpenCV.js build facts, from the official build script [S1a]:
- Default output is a single file (wasm embedded in the JS, `SINGLE_FILE=1`).
- Threads and SIMD are optional, separate builds (`--threads`, `--simd`).
- Link flags set `TOTAL_MEMORY=128MB`, `WASM_MEM_MAX=1GB` and `ALLOW_MEMORY_GROWTH=1`. **So a stock OpenCV.js heap tops out at 1 GB.**
- A threaded build needs `SharedArrayBuffer`, which requires cross-origin isolation (COOP and COEP headers) [C2]. The static host must be able to send those headers.

---

## 3. Recommended libraries

| Purpose | Browser pick | Licence | Desktop equivalent | Licence |
|---|---|---|---|---|
| Geometry, threshold, morphology, components | OpenCV.js (ideally a custom whitelist build), loaded lazily in a Web Worker | Apache-2.0 [S3] | opencv-python(-headless) | MIT wrapper + Apache-2.0. Wheels also bundle FFmpeg under LGPL-2.1 [S11] |
| Page detection | jscanify, or the same few OpenCV calls written by hand | MIT [S6] | Same calls in Python | — |
| Extra binarisation | Hand-written Sauvola, or VTracer adaptive mode | — / MIT | scikit-image | BSD [S13] |
| Vectorise (permissive) | VTracer (browser wasm build from source) | MIT / Apache-2.0 [S4] | `vtracer` (PyPI) or the Rust crate | MIT / Apache-2.0 [S13] |
| Vectorise (highest quality, copyleft) | esm-potrace-wasm | GPL-2.0 [S2] | potrace CLI, pypotrace, potracer | GPL-2.0+ [S8, S13] |
| HEIC input | libheif wasm (or heic2any, MIT, which wraps it) | LGPL [S16] / MIT [S17] | pillow-heif / libheif | LGPL |

**Licence implications of Potrace.** Potrace is "GPL … either version 2, or (at your option) any later version", and a commercial licence (Potrace Professional) is available from Icosasoft [S8]. The GNU FAQ says that when a website distributes GPL-covered JavaScript programs to visitors, "the source code for the programs being distributed must be released to the user under the terms of the GPL" [S18, #UnreleasedMods]. Shipping esm-potrace-wasm in the app bundle therefore counts as distribution, in a browser app just as in a desktop installer. In practice:
- If the app is open source under a GPL-compatible licence (GPL-2.0+ or GPL-3.0), there is no conflict.
- If the app needs to stay permissive (MIT) or proprietary, use VTracer (MIT/Apache) or buy Potrace Professional.
- Exemplars produced by the program are not GPL-encumbered. The GNU FAQ says the copyright status of a program's output "inherits that of the input it was generated from" [S18, #GPLOutput].

---

## 4. Indicative benchmark (measured for this note)

**Setup.** Node 24 (V8 + wasm, the same engine family as Chrome) on a 16-thread AMD desktop. I generated a synthetic greyscale "scan" with a lighting gradient, paper noise, and broad-edge strokes stamped by a 30° nib, with a hairline 2–3 px wide. The libraries were `@techstark/opencv-js` 5.0.0-release.1, `@visioncortex/vtracer` 1.0.0 (Node build), imagetracerjs 1.2.6 and the `potrace` 2.1.8 JS port. For comparison I ran native `opencv-python-headless` 5.1.0 with the same operations. Treat these as order-of-magnitude figures. Phones will be several times slower.

| Operation (OpenCV.js unless noted) | A4 300 dpi (8.7 MP) | 12 MP photo (4032×3024) | A4 600 dpi (34.8 MP) | Native OpenCV, 600 dpi (16 threads) |
|---|---|---|---|---|
| OpenCV.js init | 157 ms | 145 ms | 144 ms | — |
| `warpPerspective` | 167 ms | 231 ms | 657 ms | 7 ms |
| Background, full-res elliptical close | — | — | **142,000 ms** | 602 ms (2,877 ms single-threaded) |
| Background, full-res rectangular close | 497 ms | 876 ms | 3,951 ms | 24 ms |
| Background, 1/8 downsample + close + blur + upsample + divide | 90 ms | 96 ms | **457 ms** | — |
| `adaptiveThreshold` (Gaussian, block 2·nw+1) | 186 ms | 306 ms | 1,447 ms | 119 ms (376 ms single-threaded) |
| `medianBlur` 3 | 110 ms | 157 ms | 438 ms | 6 ms |
| `connectedComponentsWithStats` | 41 ms | 58 ms | 159 ms | 44 ms |
| Letters recovered as single components | 72/72 | 66/66 | 90/90 | — |
| Trace one letter: VTracer / Potrace-JS / imagetracerjs | 7 / 20 / 17 ms | 8 / 23 / 20 ms | 13 / 29 / 29 ms | — |
| VTracer, whole page | 301 ms | 398 ms | 1,213 ms | — |
| Peak process memory (RSS) | 345 MB | 434 MB | 1,000 MB | — |

What the benchmark shows:
1. Browser speed is enough for an interactive workflow if large-kernel operations run on a downsampled image.
2. Tracing per exemplar costs almost nothing.
3. At 600 dpi, memory use approaches the 1 GB OpenCV.js heap ceiling. Crop to the region of interest early, and free Mats promptly (OpenCV.js needs manual `delete()`).

---

## 5. Browser limits that matter

- **Canvas size** [S19, S20]:
  - MDN says most browsers allow more than 10,000 × 10,000 px, but "iOS devices limit the canvas size to only 4,096 × 4,096 pixels", and exceeding the limit "renders the canvas unusable".
  - Measured limits: Chrome/Edge desktop and Android allow 268 MP of area; Firefox 122+ 537 MP; Safari macOS 268 MP; **Mobile Safari 16.7 MP** [S20].
  - So on iPhone and iPad, a 300 dpi A4 page (8.7 MP) and a 12 MP photo fit, but a **600 dpi A4 page (34.8 MP) and a 48 MP photo do not**.
  - Workaround: decode into wasm memory or tiles rather than one canvas, or downscale on iOS.
- **WebAssembly memory.** wasm32 memory is limited to 65,536 pages × 64 KiB = **4 GiB**, and allocation can fail with `RangeError` when the device is out of memory [S21]. The stock OpenCV.js build caps itself at 1 GB [S1a]. One 600 dpi A4 page is 35 MB as 8-bit greyscale and 139 MB as RGBA, so keep the pipeline greyscale and single-channel.
- **Off-main-thread work.** OffscreenCanvas works fully in Chrome 69+, Firefox 105+ and Safari 17+ [C3]. `createImageBitmap` works fully in Safari 17+ and Firefox 98+ [C4]. Run the pipeline in a Worker so the UI stays responsive.
- **Download size.** OpenCV.js costs about 3.5 MB gzipped. That is acceptable if loaded lazily only when the user opens the scan-import screen, and a service worker can cache it for offline use.

---

## 6. Local storage in a browser app (tied to the platform decision)

| Mechanism | Support | Fit for the hand library |
|---|---|---|
| **IndexedDB** | IndexedDB 2.0 in every current browser [C5] | Primary store. Hands as JSON, exemplars as SVG strings, original scans as Blobs. |
| **OPFS** (`navigator.storage.getDirectory()`) | Baseline, widely available since March 2023 [S22] | A good place for large source images. Fast sync access handles in Workers. Private to the origin and invisible to the user. Same quota and eviction as IndexedDB, and "clearing site data deletes the OPFS" [S22]. |
| **File System Access API** (`showDirectoryPicker`, real user folders) | **Chrome/Edge 105+ only. Not in Firefox, Safari, iOS or Chrome Android** [C6]. MDN marks it experimental with limited availability [S23]. | Lets the hand library live in a real folder the user can back up or sync. Chrome 122+ offers "Allow on every visit" persistent permission, and handles can be stored in IndexedDB [S24]. A progressive enhancement only. |
| Download/upload of a library file | Universal | Required as the backup and portability path in every browser. |

**Quota and eviction** [S25, S26]:
- Chromium allows up to 60% of disk. Firefox best-effort storage gets the smaller of 10% of disk or 10 GiB. Safari 17+ gives about 60% to browser apps. Quota isn't the problem.
- `navigator.storage.persist()` asks for exemption from eviction under storage pressure. Firefox prompts the user; Safari and Chromium decide automatically [S25].
- **Safari risk.** With tracking prevention on, Safari deletes **all** script-writable storage (IndexedDB, LocalStorage, service worker caches) for an origin that has had no user interaction in the last seven days of browser use [S25, S26]. WebKit says home-screen web apps "have their own counter of days of use" and that it does not expect their first-party data to be deleted [S26].
- **Implication.** A browser-only hand library on Safari needs (a) installation to the home screen or Dock, and (b) easy export and import. Otherwise users could lose their hand library.

---

## 7. Desktop route compared

| Capability | Python + OpenCV (+ potrace/vtracer) | Tauri (web UI + Rust) | Electron |
|---|---|---|---|
| Pipeline speed | Native, SIMD and multithreaded. About 10–100× faster than OpenCV.js (§4) | The web pipeline runs unchanged in the webview. Heavy steps can move to Rust commands or a bundled sidecar binary [S27] | Same as browser. Node native modules are possible |
| Algorithm breadth | The widest: Sauvola/Niblack [S12], `fastNlMeansDenoising` [S11], mkbitmap and potrace CLI | Rust: vtracer crate (MIT) [S13] and OpenCV bindings | Same as browser plus native modules |
| Image size limits | RAM only | Webview limits apply in the UI. WebView2 is Chromium on Windows; WKWebView is WebKit on macOS [S28], where the macOS Safari canvas area limit is 268 MP [S20]. Native code has no limit | Chromium limits, no iOS issue |
| Storage | Plain files, no eviction | Native file system, no eviction | Native file system |
| Distribution size | opencv-python wheel is 26–79 MB depending on platform [S11], plus a Python runtime and a GUI toolkit | "A minimal Tauri app can be less than 600KB" because it uses the system webview [S29] | Embeds Chromium and Node.js in the binary [S30], so large installers |
| Mobile/tablet capture | None | Tauri v2 targets iOS and Android webviews [S28] | None |
| Licences | Apache-2.0/MIT/BSD stack. Potrace is GPL the same way it is in the browser | MIT/Apache | MIT |
| Cost | A separate UI stack and no web reuse | Rust toolchain, signing, per-OS builds | Signing, per-OS builds, large updates |

The desktop route doesn't unlock any capability the pipeline *needs*. Its gains are speed, `fastNlMeansDenoising` and Sauvola (both easy to replace), no canvas cap at 600 dpi on Apple mobile devices (where it can't run anyway, except Tauri mobile), and **robust storage**.

---

## 8. Overall recommendation

1. **The image pipeline doesn't force a desktop app.** Every step is feasible in the browser with OpenCV.js (Apache-2.0) plus a tracer. Make the platform decision on storage, distribution and target devices rather than on image processing.
2. **If browser-first:**
   - Use a static PWA with the pipeline in a Worker and OpenCV.js loaded lazily (a custom whitelist build if bundle size matters).
   - Downsample for any large-kernel operation, and crop to the lettering before full-resolution work.
   - Keep IndexedDB/OPFS as the store, call `navigator.storage.persist()`, and make export/import of the hand library a core feature rather than an extra.
   - Treat File System Access folder sync as a Chromium-only enhancement.
   - On iOS, cap working resolution at 16.7 MP.
3. **A Tauri wrapper stays possible later.** The same web code runs inside Tauri, which adds real files and room for native helpers, so starting in the browser doesn't close off desktop.
4. **Tracer choice depends on the project licence:**
   - If the project will be GPL-compatible open source, use **esm-potrace-wasm**: the best-known corner and curve control, and a small download.
   - Otherwise use **VTracer** (MIT/Apache), compiled for the web from its repository.
   - In both cases, run a quality spike on real broad-edge scans before committing.
   - Avoid `potrace-js` because its licence is doubtful.
5. **Capture guidance for users:** a flat page on a contrasting background, 600 dpi scans (or close-up photos), and JPEG rather than HEIC unless libheif is added.

### Open questions and things not verified
- Real-world tracing quality on actual broad-edge samples (hairlines with scanner blur, ink bleed, textured paper). The benchmark used synthetic strokes. A prototype spike with 5–10 real scans comparing Potrace and VTracer settings would settle this.
- Performance on a mid-range phone or tablet. I measured on a desktop in Node only.
- Size of a custom-whitelist OpenCV.js build, which needs an Emscripten build to measure.
- TIFF decoding in the browser (scanners often output TIFF). Not investigated.
- Whether the chosen static host can send COOP/COEP headers, which a threaded OpenCV.js build would need.

---

## Sources

- [S1] OpenCV, `platforms/js/opencv_js.config.py` (4.x), the OpenCV.js export whitelist: https://raw.githubusercontent.com/opencv/opencv/4.x/platforms/js/opencv_js.config.py
- [S1a] OpenCV, `platforms/js/build_js.py` and `modules/js/CMakeLists.txt` (4.x), build options and memory flags: https://github.com/opencv/opencv/blob/4.x/platforms/js/build_js.py, https://github.com/opencv/opencv/blob/4.x/modules/js/CMakeLists.txt
- [S2] tomayac/esm-potrace-wasm README and licence: https://github.com/tomayac/esm-potrace-wasm
- [S3] OpenCV LICENSE (Apache 2.0): https://github.com/opencv/opencv/blob/4.x/LICENSE. Prebuilt opencv.js: https://docs.opencv.org/4.13.0/opencv.js
- [S3a] TechStark/opencv-js README: https://github.com/TechStark/opencv-js
- [S4] visioncortex/vtracer README, npm README and package.json, `webapp/`: https://github.com/visioncortex/vtracer, https://unpkg.com/@visioncortex/vtracer@1.0.0/package.json
- [S5] jankovicsandras/imagetracerjs README, `process_overview.md`, `options.md`: https://github.com/jankovicsandras/imagetracerjs
- [S6] puffinsoft/jscanify README and `src/jscanify.js` 1.4.3: https://github.com/puffinsoft/jscanify
- [S7] inspirit/jsfeat README and `src/jsfeat_imgproc.js`, last commit 2018-03-03: https://github.com/inspirit/jsfeat
- [S8] Potrace home page (licence, version 1.16, Potrace Professional): https://potrace.sourceforge.net/
- [S9] potrace(1) man page: https://potrace.sourceforge.net/potrace.1.html
- [S10] mkbitmap page: https://potrace.sourceforge.net/mkbitmap.html
- [S11] opencv-python on PyPI (licensing, variants, wheel sizes; `fastNlMeansDenoising` is part of the native photo module): https://pypi.org/project/opencv-python/
- [S12] scikit-image `skimage.filters` API (Sauvola, Niblack, local, Otsu): https://scikit-image.org/docs/stable/api/skimage.filters.html
- [S13] PyPI JSON metadata for pypotrace (GPL), potracer (GPLv2+), vtracer (MIT OR Apache-2.0), scikit-image (BSD), opencv-python-headless (Apache 2.0): https://pypi.org/pypi/<name>/json
- [S14] npm registry metadata (version, licence, publish date) for potrace, potrace-wasm, potrace-js, esm-potrace-wasm, imagetracerjs, jscanify, @techstark/opencv-js, @visioncortex/vtracer: https://registry.npmjs.org/<name>
- [S15] GitHub repo pages and API metadata (licence, last push): https://github.com/kilobtye/potrace, https://github.com/casperlamboo/potrace, and the repos above
- [S16] strukturag/libheif README (LGPL, emscripten/wasm build): https://github.com/strukturag/libheif
- [S17] alexcorvi/heic2any (MIT): https://github.com/alexcorvi/heic2any
- [S18] GNU GPL FAQ, entries #UnreleasedMods and #GPLOutput: https://www.gnu.org/licenses/gpl-faq.en.html
- [S19] MDN, `<canvas>` "Maximum canvas size": https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/canvas
- [S20] jhildenbiddle/canvas-size test results: https://github.com/jhildenbiddle/canvas-size/blob/master/docs/index.md#test-results
- [S21] MDN, `WebAssembly.Memory()` constructor: https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/JavaScript_interface/Memory/Memory
- [S22] MDN, Origin private file system: https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system
- [S23] MDN, `Window.showDirectoryPicker()`: https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker
- [S24] Chrome for Developers, "Persistent permissions for the File System Access API": https://developer.chrome.com/blog/persistent-permissions-for-the-file-system-access-api
- [S25] MDN, Storage quotas and eviction criteria: https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
- [S26] WebKit blog, "Full Third-Party Cookie Blocking and More" (7-day cap on script-writable storage, home-screen exemption): https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/
- [S27] Tauri v2, Embedding external binaries (sidecar): https://v2.tauri.app/develop/sidecar/
- [S28] Tauri v2, Webview versions: https://v2.tauri.app/reference/webview-versions/
- [S29] Tauri v2, What is Tauri: https://v2.tauri.app/start/
- [S30] Electron docs introduction: https://www.electronjs.org/docs/latest/
- [C1] caniuse, HEIF/HEIC (Fyrd/caniuse `heif.json`): https://caniuse.com/heif
- [C2] caniuse, SharedArrayBuffer (COOP/COEP note): https://caniuse.com/sharedarraybuffer
- [C3] caniuse, OffscreenCanvas: https://caniuse.com/offscreencanvas
- [C4] caniuse, createImageBitmap: https://caniuse.com/createimagebitmap
- [C5] caniuse, IndexedDB 2.0: https://caniuse.com/indexeddb2
- [C6] caniuse, File System Access API: https://caniuse.com/native-filesystem-api

Sizes marked "measured" were measured on 2026-12-11 by downloading the published files from docs.opencv.org and unpkg and gzipping them with `gzip -9`. The benchmark script was a throwaway in a scratch directory and was not added to the repo.
