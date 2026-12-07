# Changelog

All notable updates to **Reclivo Studio (Android)** are documented here.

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
