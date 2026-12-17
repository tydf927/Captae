# Captae Android Concat Patch & GitHub Actions Build

This branch adds a standalone patch for Android video concatenation (`patches/captae-android-concat.patch`) and a manual-only GitHub Actions workflow (`docs/android-apk.yml`, ready to move to `.github/workflows/android-apk.yml`) to build an installable debug APK without signing secrets.

> **Note on workflow file location:** Pushing directly to `.github/workflows/android-apk.yml` returned `403 Forbidden` because the GitHub MCP token does not have the `workflow` OAuth scope. The validated workflow YAML is staged at `docs/android-apk.yml` on this branch; move it into place with your normal Git credentials before dispatching:
> ```bash
> git checkout gemini/captae-android-actions
> git mv docs/android-apk.yml .github/workflows/android-apk.yml
> git commit -m "Enable manual Android debug APK workflow"
> git push origin gemini/captae-android-actions
> ```

## What the patch does

`patches/captae-android-concat.patch` applies cleanly to upstream `main` and makes three focused changes:

1. **Android-safe `ffmpeg::concat` (`crates/captae-core/src/ffmpeg.rs`)**
   - Writes the FFmpeg concat demuxer list file next to the output file (`.captae-concat-<pid>-<ms>.txt`) instead of `std::env::temp_dir()`, which points to an unwritable path (`/data/local/tmp`) on Android, and guards it with `tasks::Partial` so it is cleaned up on error or cancellation.
   - Replaces the hard-coded `libx264` re-encode arguments with `ffmpeg -encoders` probing and fallback (`libx264` → `libopenh264` → `h264_mediacodec` → `mpeg4`). Desktop builds with `libx264` keep their existing behavior (including hardware encoder substitution in `Job::run`). Stream-copy concatenation (`-c copy`) runs whenever input streams match; when streams differ and the bundled LGPL FFmpeg has no video encoder enabled, it returns a clear error.
2. **UniFFI concat binding (`crates/captae-mobile/src/concat.rs`, `crates/captae-mobile/src/lib.rs`)**
   - Exposes `MobileCore::concat_videos(inputs, out_dir, progress, cancel)` and the foreign callback trait `ConcatProgress` to Kotlin/Swift.
   - Throttles progress callbacks (~200 ms / 1% delta, always emitting `1.0` on completion) and supports immediate cancellation via `CancelToken` using `pub(crate) AbortOnDrop`.
3. **Linux CI host portability (`scripts/mobile/build-rust-android.sh`, `scripts/mobile/common.sh`)**
   - Uses `.so` on Linux vs `.dylib` on macOS when invoking `uniffi-bindgen --library`, and falls back from `stat -f %z` to `stat -c %s` in `mobile_size`, allowing the repository's own Rust build script to run unmodified on `ubuntu-latest`.

## Kotlin call pattern (foreground service)

Because the Android app does not yet have a dedicated video-editing screen, the patch keeps the diff scoped to Rust/UniFFI. Long merges should be invoked from a foreground service (using `FOREGROUND_SERVICE_TYPE_DATA_SYNC`, following the existing `DownloadService` pattern):

```kotlin
val cancel = CancelToken()
val outputPath: String = core.concatVideos(
  inputs = listOf(clip1.path, clip2.path),
  outDir = null, // defaults to downloads_dir inside app sandbox
  progress = object : ConcatProgress {
    override fun onProgress(progress: Double) {
      // Update foreground notification progress (0.0..1.0)
    }
  },
  cancel = cancel,
)
// Call cancel.cancel() from the notification's Cancel action to abort ffmpeg and clean up partial files.
```

## Why both ABIs are compiled (and only `arm64-v8a` is uploaded)

The repository's build scripts and Gradle pre-build checks currently require both `arm64-v8a` and `x86_64`:
- `scripts/mobile/build-rust-android.sh` compiles both `aarch64-linux-android` and `x86_64-linux-android`.
- `scripts/mobile/android-engine/env.sh` sets `ABIS=(arm64-v8a x86_64)`.
- `apps/android/app/build.gradle.kts` (`checkCaptaeCore`) and `apps/android/engine/build.gradle.kts` (`checkEngine`) fail `preBuild` if either ABI's `.so` files are absent.

To keep the patch small and use the repo's own scripts untouched, the workflow builds the standard split debug APKs and uploads **only** `apps/android/app/build/outputs/apk/debug/app-arm64-v8a-debug.apk`.

## GitHub Actions storage constraint & manual trigger

> **Do not run this workflow before 2027-01-01.** The account's GitHub Actions artifact storage is full until **2027-01-01**.

To respect this constraint:
- The workflow is **manual-only** (`workflow_dispatch`); it never runs on `push` or `pull_request`.
- It does **not** use `actions/cache` or Gradle/Rust cache actions.
- It uploads only the single final `arm64-v8a` debug APK with `retention-days: 1` and no intermediate or log artifacts.
- It uses `permissions: { contents: read }`, `concurrency` with `cancel-in-progress: true`, and `timeout-minutes: 90`.

### Running manually (after 2027-01-01)

1. Move `docs/android-apk.yml` to `.github/workflows/android-apk.yml` on `gemini/captae-android-actions`.
2. Open **Actions → Android Debug APK** in GitHub, click **Run workflow**, select branch `gemini/captae-android-actions`, and start the run; or run via GitHub CLI:
   ```bash
   gh workflow run android-apk.yml --ref gemini/captae-android-actions
   ```
3. Download the `captae-android-arm64-v8a-debug-apk` artifact within 24 hours (`retention-days: 1`) and install `app-arm64-v8a-debug.apk` on an `arm64-v8a` Android device (API 26+).
