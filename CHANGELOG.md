# Changelog

All notable updates to **Reclivo Studio (Android)** are documented here.

---

## v1.1.6 — Silero VAD Whisper Sync Fix, Remote Prompt Sync & Preview Polish
- **Silero VAD-Gated Whisper STT (Fixes Early Captions on Silent/BGM Intros)**: Added streaming Silero VAD speech gating and packed-batch timestamp remapping to on-device Whisper so captions no longer appear 10–20 seconds early across silent/thunder/rain/BGM gaps, while also making CPU Whisper transcription significantly faster with minimal RAM usage.
- **STT Audio PTS Alignment & SenseVoice Speech Bounds**: Anchored initial audio PTS with silence padding during STT decoding (matching Dubbing/Translation audio export on trimmed/CapCut/Douyin MP4s), skipped SenseVoice `<|nospeech|>` detections, and tightened segment start/end bounds to spoken words.
- **Editor Preview Silent-Gap Caption Fix**: Stopped flashing Scene #1 captions during silent gaps while playing in Editor preview, aligned preview lookups to `speechStartSec..speechEndSec`, and cleared the overlay bitmap cleanly when no caption/overlay is visible.
- **Remote Prompt Sync & Google AI Studio `AQ.` Routing**: Added automatic remote translation prompt syncing (`RemotePromptSyncManager`) and improved Google AI Studio `AQ.` API key routing with Vertex fallback plus core subtitle reconciliation refinements.
- **Delta Patch Updates (`RPATCH01`)**: Existing `v1.1.5` and `v1.1.4` users only download **~6.1–6.5 MB** (~90.0–90.7% smaller than full APK) via in-app auto-update.

---

## v1.1.5 — Text-to-Speech Studio, Caption Safe-Zone Margin, Vintage Film Filter & SRT Export
- **Dedicated Burmese Text-to-Speech Studio**: Export standalone Burmese voice-over audio files (`.m4a` / `.wav`) directly to `Music/ReclivoStudio/` with paste or `.txt`/`.srt`/`.vtt` import, file-backed Large Script Mode with background foreground-service synthesis, saved voice/speed/pitch/pause preferences, and audio history playback & sharing.
- **Caption Left/Right Margin Slider & Platform Safe-Zone Preview**: Added an adjustable `4%–28%` horizontal caption margin slider (`6%` default) in the Editor Caption tab plus toggleable **TikTok**, **YouTube Shorts**, and **Instagram Reels** safe-zone preview overlays so portrait captions never get hidden behind right-side platform buttons.
- **Vintage (Retro Film) Color Grade**: Added the new `Vintage` color grade filter with lifted warm shadows, cinematic tone curve, and film saturation across both live preview and single-pass GPU export.
- **Original & Model-Transcribed Subtitle Export (`.srt`)**: Save embedded/attached source subtitles directly from the Home project menu or Workspace header, save model-transcribed subtitles per Part (`Part X စာတန်းဖိုင် (.srt) သိမ်းမည်`) with part-relative timestamps, and (**Pro**) merge all transcribed parts into one unified full-video `.srt` right beside the Auto button (`စာတန်းပေါင်းသိမ်း`).
- **Vertex `AQ.` Gemini API Key Support & Subtitle Boundary Fix**: Added support for `AQ.` Vertex Express Gemini API keys (with automatic API key input sanitization and friendly error messages) and fixed CJK/punctuation cue boundary bleed in subtitle-only mode.
- **Delta Patch Updates (`RPATCH01`)**: Existing `v1.1.4` and `v1.1.3` users only download **~6.1–6.4 MB** (~90.8% smaller than full APK) via in-app auto-update.

---

## v1.1.4 — Direct AI App Picker (IntentResolver Fix), Native Codec Hang Recovery & FGS Hardening
- **Direct AI App Picker (Fixes `IntentResolver keeps stopping`)**: Added an in-app AI App Picker sheet when tapping "AI ဆီပို့" / "AI App ဆီ ဖိုင်ပို့မည်" that sends the prompt `.txt` file directly to installed AI apps (ChatGPT, Gemini, Claude, DeepSeek, Grok, Perplexity, Copilot, Kimi, Qwen) via explicit component launch—completely bypassing broken Android 14–16 / Xiaomi HyperOS system Share Sheets (`com.android.intentresolver`), with one-tap Copy and `IntentResolver`-safe System Share fallbacks.
- **Hardware Decoder Native-Hang Auto-Recovery**: Supervised GPU export parts with a native codec hang watchdog that detects permanent vendor HAL deadlocks (such as Qualcomm `c2.qti.avc.decoder` blocking in `native_queueInputBuffer` on Android 16), reaps the wedged codec asynchronously, and automatically jumps straight to `SW_DEC` (`c2.android.avc.decoder`) while relaxing Android 15+ decoder realtime priority and burst input queueing.
- **Android 15+ Foreground Service Hardening**: Separated network-only AI/YouTube jobs onto `DATA_SYNC` foreground service type on Android 15+ and added safe fallback handling around `startForegroundService`.

---

## v1.1.3 — Edge TTS Mobile/VPN Reset Resilience & OPPO/ColorOS Thermal Fix
- **Edge TTS WebSocket Reset Hardening (`os error 104`)**: Upgraded the shared Edge TTS worker pool for mobile data and VPN networks with disabled stale idle socket reuse, 15s TCP keepalive, bounded persistent WebSocket lifetime (10 turns / 40s max age), reduced batch concurrency (`3` with staggered startup), shared cross-worker reset cooldown, sticky working route memory (direct vs system proxy), and an 8-attempt (~39.5s) jittered retry schedule with instant pause/cancel support.
- **OPPO / ColorOS False-Positive Thermal Pause Fix**: Cross-checked Android `PowerManager.currentThermalStatus` against real battery temperature (`BatteryManager.EXTRA_TEMPERATURE`) so devices with noisy thermal sensors no longer falsely pause exports when the phone is cool, while keeping genuine overheat protection active with live 3-second temperature re-polling.
- **Clearer Burmese Edge TTS Error Messages**: Mapped Edge TTS WebSocket/TCP reset errors (`os error 104`, `tungstenite`, `broken pipe`) to friendly Burmese notices confirming that completed TTS clips are already cached on disk.

---

## v1.1.2 — GPU EOF Flush-Loop Fix, Truncated Download Guard, Source Repair & Admin Notices
- **GPU Export EOF & Stall Hardening**: Added `HOLD_EOF` handling to stop repeated decoder flush/re-decode loops when a video track ends before audio/chapter duration, fixed EOF fallback black-screen frames, and added AAC EOS stall recovery plus OS-freeze false-stall guards.
- **Truncated Download Guard & In-Place Source Repair**: Enabled strict fragment checking (`--abort-on-unavailable-fragments`) and post-download video/audio duration verification so interrupted downloads never produce silently truncated MP4s. Existing projects with a truncated video track automatically show a repair card to re-download or replace the MP4 without losing translations, chapters, or rendered parts.
- **Auto-Open Update Dialog & Clickable Admin Notices**: New version updates automatically present the in-app update dialog on launch, and a compact admin announcement banner with clickable links appears on Home and Project Workspace (`အပိုင်းများ`).
- **STT & Subtitle Cleanup**: Prevented subtitle hint bleed across adjacent cues, deduplicated Whisper overlap repeats, and cleared stale scenes on transcript replace.

---

## v1.1.1 — GPU Export Decoder Fallback, In-App Auto-Updater & Edge TTS Stability
- **GPU Export Stall Fix (4-Level Codec Fallback)**: Added progressive software decoder fallback (`PERF_HW` → `SAFE_HW` → `SW_DEC` → `SW_ALL`) so hardware decoder stalls (e.g. `c2.qti.avc.decoder` on long or low-bitrate videos) automatically recover with a software decoder while keeping fast hardware encoding, plus sticky SW decoder reuse across parts, `SurfaceTexture` pending-frame draining, mid-part resync, and safe filtering for `CODEC_CONFIG` / `DECODE_ONLY` / empty EOS buffers.
- **In-App Auto-Updater & Delta Patching (`RPATCH01`)**: Update future versions directly inside the app with streaming Rust binary delta patches (`update-manifest.json`), SHA-256 verification, and one-tap APK install.
- **System HTTP Proxy Support for Edge TTS**: Automatically detects Android system HTTP proxy settings and propagates them to Edge TTS for reliable voice synthesis on VPN/proxy networks.
- **Edge TTS Reliability & Pronunciation**: Fixed concurrent WAV temp-file write races, deduplicated repeated lines during batch TTS synthesis, and refined Burmese pronunciation lexicon rules.
- **Improved Export Crash Diagnostics**: Records Android OS `ApplicationExitInfo` process exit reasons inside `EXPORT_KILLED` diagnostics.

---

## v1.1.0 — Translation Mode, Intro/Outro/Mid-Roll Clips, Multi-Platform & Smart VBR / H.265
- **Translation Mode (ဘာသာပြန် စာတန်းထိုး)**: Keep original video audio intact while adding AI-translated Burmese captions (plus optional custom BGM), with no TTS voice generation needed.
- **Intro, Outro & Mid-Roll Clips (`ကလစ်` Tab)**: Add custom Intro, Outro (Part 1 / Last Part or Every Part), and Mid-Roll clips directly between scenes or at preview timestamps, with Fit Mode, Volume, Trim controls, cross-project Saved Clips library, and GPU clip caching.
- **Multi-Platform Video Downloader**: Paste links directly from YouTube, TikTok, Facebook, Instagram, X/Twitter, Bilibili, Douyin, Vimeo, and more with supported platform badges in the import sheet.
- **Smart VBR + H.265 (HEVC) / H.264 & Auto-Conform Merge**: Reduce exported MP4 file sizes with H.265 or H.264 and Smart VBR presets, unique project creation datetime filenames, and automatic codec/resolution conforming during Final Merge.
- **Natural Burmese TTS Pronunciation**: Added Burmese pronunciation lexicon normalization for homographs, Pali/loanwords, and acronyms before Edge TTS synthesis.
- **In-Place Speech Model Picker**: Choose, download, cancel, and switch offline speech models directly from Home and Project Workspace without leaving your project.
- **Dedicated Full-Screen Player & Stability**: Replaced the bottom-sheet player with dedicated `FullScreenVideoActivity`, added the app version pill in Home, fixed YouTube probe OOM on large metadata streams, and added export diagnostics & offline export sync.

---

## v1.0.6 — Any-Part Free Export & Cleaner Home Update Experience
- **Export Any Part with Free Quota**: Free plan users can now export any Part (`Part 1`, `Part 2`, `Part 3`, and beyond) within their remaining Free Export allowance instead of being limited to Part 1 only.
- **Compact Update Notification**: Replaced the large Home banner with a compact top-bar Update pill and a "What's New" details popup so your project list stays clean and easy to browse.
- **General Improvements**: Stability and overall smoothness improvements across video preparation and exporting.

---

## v1.0.5 — Auto Batch Translation, Live Credit Balance & Low-RAM Stability
- **Auto Batch Translation (`TRANSLATE_REMAINING`) & Inline Engine Switcher**: Added one-tap Auto Queue translation for all remaining parts with an inline Credits / Own API Key switcher directly inside the Auto sheet and quick dock.
- **Real-Time Live Credit Balance**: Credit pill updates immediately after each translated batch during active translation via server balance headers.
- **Low-RAM / 32-bit Stability Fix (`pthread_create` OOM)**: Capped Rust Tokio runtime blocking threads & stack size, bounded concurrent thumbnail `MediaMetadataRetriever` workers, staggered cold-start background initialization, capped SenseVoice ONNX threads on <=4GB/32-bit devices, and released ONNX memory before GPU video rendering in Full Auto mode.

---

## v1.0.4 — Stable Credit Translation & Smooth STT Progress
- **Reliable AI Credit Translation & Auto-Recovery**: Bounded completion tokens, adaptive retry temperature, automatic sub-batch splitting fallback on difficult batches, instant fail-fast on insufficient credits (`HTTP 402`), and a live 2-second progress heartbeat so translation progress and elapsed timers never freeze.
- **Smooth, Jitter-Free STT Progress Bar**: Added monotonic SenseVoice progress tracking to prevent producer/worker thread oscillation, aligned subtitle and progress bar percentages, and added smooth bar fill animation.

---

## v1.0.3 — TTS Punctuation, Full-Screen Player, Overlay & Duration Polish
- **Natural Burmese TTS Punctuation**: Added clear Burmese sentence-ending (`။`) and clause-pause (`၊`) punctuation rules in Free Copy-Paste AI and Auto API translation prompts for smoother, natural TTS pacing.
- **Render Banner & True Full-Screen Player**: Moved the live rendering notice banner below ExoPlayer so the preview aspect ratio stays intact, and upgraded the full-screen video player to true edge-to-edge immersive mode with auto-hiding controls and orientation toggle.
- **Logo Aspect Ratio Lock & Ticker Positioning**: Preserved original aspect ratio for Logo / Image overlays on import, corner drag resizing, and single-pass GPU export, plus added Up / Down vertical position controls for the scrolling news ticker.
- **Hour-Aware Source Durations**: Updated duration badges across the Home Project List, Workspace source card, and Editor seekbar to show `H:MM:SS` (e.g. `1:30:15` instead of `90:15`) for videos 1 hour and longer.

---

## v1.0.2 — Watermark, Editor & Project List Polish
- **Upgraded Watermark Tool**: Separated the Watermark text input (strict 1-line, full-width) and Color swatch selector onto dedicated rows, and added an unpredictable full-canvas random placement mode (`ကျပန်း (နေရာစုံ)`) with variable hop intervals (`4.5s–10.9s`) and anti-clustering 2D placement.
- **Clarity-First Render UX (No Cover Lock)**: Replaced the full-screen Editor Cover Lock during export with a persistent slim top notice banner and a one-time Save confirmation dialog per render session clarifying that new edits apply to the next render / upcoming parts.
- **Guaranteed Non-Black Still Preview**: Captures the active non-dark frame (or scans interior video timestamps) when ExoPlayer is paused during GPU export instead of showing a black intro frame or blank surface.
- **Live Free Export Counter & Flexible Quota Sync**: Top-bar pill displays live remaining Free Exports (`Free 3/3`) with period-aware (`lifetime` / `daily` / `weekly` / `monthly`) quota sync.
- **Account & Billing UI Polish**: Pro plan cards now wrap and display full descriptions without truncation, Pro licenses with under 1 day remaining tick down live in `HH:MM:SS`, and `1 / 2 / 3` step badges are centered cleanly inside their circles.
- **YouTube Original URL Copy**: Added one-tap link copy button and overflow menu option on YouTube project cards in the Home project list.

---

## v1.0.1 — Performance, Billing & Editor Polish
- **3x Faster GPU Export**: Upgraded `SinglePassGpuRenderer` frame pacing and MediaTek/Qualcomm encoder pipeline to eliminate stalls during 720p/1080p exports.
- **Editor Cover Lock During Export**: Added full-page lock overlay while rendering (with instant unlock option & automatic unlock on finish/pause/stop) while keeping ExoPlayer preview thumbnail visible.
- **Improved Live Rendering Card**: Cleaned up duplicate progress text in `StudioLiveJobCard` with dedicated Title, Subtitle, percentage, and step indicators.
- **Dynamic Pricing & Lifetime Pro**: Added live server-synced Pro Plans (`1 Month`, `12 Months`, `Lifetime`) and Credit Packs with promotion strikethrough badges directly in the Account & Billing sheet.
- **UI & Stability Improvements**: Unified Account/Billing dialog, streamlined batch queue sheet, and eliminated unnecessary UI animation overhead while rendering.

---

## v1.0.0 — Initial Release
- End-to-end Android mobile Smart Sync & Burmese Dubbing Studio.
- On-device SenseVoice + Silero VAD + Whisper speech timing, Burmese Edge/Nara/ElevenLabs TTS, hardware GPU rendering, and YouTube / local video import.
