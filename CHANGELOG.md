# Changelog

All notable updates to **Reclivo Studio (Android)** are documented here.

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
