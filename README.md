<div align="center">
  <img src="docs/logo.svg" alt="Reclivo Studio Logo" width="96" height="96" />
  <h1>Reclivo Studio (Android)</h1>
  <p>
    <strong>AI Video Recap &amp; Smart Burmese Dubbing Studio — On Your Android Phone</strong><br/>
    ဖုန်းတစ်လုံးတည်းနဲ့ ဗီဒီယို Recap &amp; မြန်မာ Dubbing များကို GPU Speed ဖြင့် ဖန်တီးနိုင်မယ့် Mobile Studio
  </p>

  <p>
    <a href="https://github.com/kaungkaungcodes/reclivo-studio/releases/latest">
      <img src="https://img.shields.io/badge/Download-v1.1.5%20APK-22D3EE?style=for-the-badge&logo=android&logoColor=white" alt="Download v1.1.5 APK" />
    </a>
    <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-34D399?style=for-the-badge" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/Render-GPU%20Hardware-6366F1?style=for-the-badge" alt="GPU Hardware Render" />
  </p>
</div>

> **Note / မှတ်ချက်:** This is the official **public releases & documentation repository** for Reclivo Studio. Compiled APK installers are hosted under [Releases](https://github.com/kaungkaungcodes/reclivo-studio/releases). Application source code is private and not hosted in this repository.

---

## 📥 Download APK (Latest: `v1.1.5`)

| Architecture | Size | Best For | Direct Download |
| :--- | :--- | :--- | :--- |
| **ARM64 (64-bit)** ⭐ | `70 MB` | 2018+ ဖုန်းအများစု (Recommended) | [**Download `Reclivo-Studio-v1.1.5-arm64.apk`**](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/v1.1.5/Reclivo-Studio-v1.1.5-arm64.apk) |
| **ARMv7 (32-bit)** | `61 MB` | ဖုန်းအဟောင်း / 32-bit Android များ | [**Download `Reclivo-Studio-v1.1.5-armv7.apk`**](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/v1.1.5/Reclivo-Studio-v1.1.5-armv7.apk) |

🌐 **Mobile-friendly Download Page:** <https://kaungkaungcodes.github.io/reclivo-studio/>

---

## 💻 Desktop Studio (Windows · macOS · Linux)

Desktop installers bundle static LGPL `ffmpeg` / `ffprobe`, `yt-dlp`, and Myanmar typography support (`Padauk` + 7 display fonts) with automatic GPU hardware encoder probing (`NVENC`, `VAAPI`, `QuickSync`, `AMF`, `VideoToolbox`).

| Platform | Package Formats | Install Notes | Download |
| :--- | :--- | :--- | :--- |
| **Windows (x64)** | `.exe` Setup (`v1.1.0` · `139 MB`) / Portable `.zip` (`193 MB`) | SmartScreen ပေါ်ပါက *More info → Run anyway* | [**Download `.exe` Installer**](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/desktop-v1.1.0/Reclivo-Studio-v1.1.0-windows-x64-setup.exe) · [Portable `.zip`](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/desktop-v1.1.0/Reclivo-Studio-v1.1.0-windows-x64.zip) |
| **macOS** | `.dmg` Disk Image (`v1.1.0` · `270 MB`) | Gatekeeper အတွက် *Right-click → Open* (သို့) `xattr -cr "Reclivo Studio.app"` | [**Download `Reclivo-Studio-v1.1.0-macos.dmg`**](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/desktop-v1.1.0/Reclivo-Studio-v1.1.0-macos.dmg) |
| **Linux (x86_64)** | `.AppImage` / `.tar.gz` | `chmod +x Reclivo-Studio-*.AppImage` | [Desktop Releases](https://github.com/kaungkaungcodes/reclivo-studio/releases) |

---

## ✨ Key Features (အဓိက ပါဝင်သော စွမ်းဆောင်ရည်များ)

- **⚡ Smart Sync & Burmese Dubbing** — ဗီဒီယိုထဲက စကားပြောချိန် (Speech Timing) နဲ့ မြန်မာအသံကို အလိုအလျောက် ချိန်ကိုက်ပြီး Lip-safe pacing ဖြင့် ထုတ်ပေးခြင်း
- **🎙️ On-Device Speech Recognition** — SenseVoice + Silero VAD + Whisper support တို့ဖြင့် Offline စကားလုံးချိန်ကိုက်နိုင်ခြင်း
- **🎮 Single-Pass GPU Hardware Rendering** — MediaCodec Zero-Copy GPU Pipeline ဖြင့် 720p / 1080p ဗီဒီယိုများကို အမြန်ဆုံး Render ထုတ်နိုင်ခြင်း
- **🎨 Visual Editor & Live Preview** — Watermark, Logo, Text/Marquee, Blur Box, Captions, Color Grade နဲ့ Background Canvas များကို အချိန်နှင့်တစ်ပြေးညီ ကြည့်ရှုပြင်ဆင်နိုင်ခြင်း
- **🤖 Flexible AI Translation** — 1-Tap Managed AI Credits (API Key မလို) သို့မဟုတ် ကိုယ်ပိုင် API Key (Gemini / OpenAI / DeepSeek) / Free Copy-Paste AI ကြိုက်ရာ ရွေးချယ်အသုံးပြုနိုင်ခြင်း
- **📦 Auto Batch Queue + Part Merge** — ဇာတ်လမ်းရှည်များကို Part ခွဲပြီး Background မှာ အလိုအလျောက် တန်းစီထုတ် / ပြန်ပေါင်းသိမ်းနိုင်ခြင်း

---

## 📲 Installation Guide (ထည့်သွင်းနည်း)

1. အပေါ်ဇယားမှ **ARM64 (Recommended)** APK ဖိုင်ကို Download ဆွဲပါ။
2. ဖုန်းတွင် *"Install from Unknown Sources"* ခွင့်ပြုချက်တောင်းပါက Allow နှိပ်ပြီး Install လုပ်ပါ။
3. App ဖွင့်ပြီး **Welcome Free Credits** ဖြင့် ချက်ချင်း စမ်းသပ်အသုံးပြုနိုင်ပါသည်။

---

## 👑 Free vs Pro Plans

| Feature | Free Plan | Reclivo PRO |
| :--- | :---: | :---: |
| Standard Projects & Editor | ✅ | ✅ |
| 1-Tap AI Translation | ✅ (Credits ဖြင့်) | ✅ (Credits / Own Key) |
| Free Trial Exports | ✅ (မည်သည့် Part မဆို) | ♾️ Unlimited |
| Watermark-Free Clean Export | ❌ | ✅ |
| **1080p Full HD** Export | ❌ (720p max) | ✅ |
| **Final Merge** (အပိုင်းအားလုံး ပေါင်းသိမ်း) | ❌ | ✅ |
| Auto Batch Queue | ❌ | ✅ |

> Pro License (1 Month / 12 Months / Lifetime) နှင့် AI Credits စျေးနှုန်းများကို App ထဲရှိ **Account & Billing** တွင် Live ကြည့်ရှုနိုင်ပြီး Telegram Admin ထံမှ တိုက်ရိုက် ဝယ်ယူနိုင်ပါသည်။

---

## 🔐 SHA-256 Checksum Verification (`v1.1.5`)

Download ဆွဲထားသော APK ဖိုင် မှန်ကန်ကြောင်း စစ်ဆေးလိုပါက:

| File | SHA-256 |
| :--- | :--- |
| `Reclivo-Studio-v1.1.5-arm64.apk` | `7de1e73915721935bf676eac8bdeefd3e2b9b3a585d49ad764f72c44f5fedbf0` |
| `Reclivo-Studio-v1.1.5-armv7.apk` | `638dc0f1a987af7cf3c3fc752e720affe9c98bc88d9aed4bea0858f0621e1728` |
| `patch-arm64-v8a-v13-to-v14.rpatch` | `46a214ac1ec51e4a05b4aab7f96310b5561d8f3cb069d580781a417abb0957c4` |
| `patch-armeabi-v7a-v13-to-v14.rpatch` | `f2e000fefc3ad394f1a2f9005f9e7edde6cf347ce4de305278818a06e772c470` |
| `patch-arm64-v8a-v12-to-v14.rpatch` | `e13e53e4eb2d307411d71dbd39d89b8ae5cbec6d2a7f5b02f5d893276d4e5803` |
| `patch-armeabi-v7a-v12-to-v14.rpatch` | `7a12b119fb99d1ed20fbe11ee819917983b878ad983816a6126dca61bac59b1a` |
| `update-manifest.json` | `6820e82815c447c77d37f53428c2ab15b63d83c59bb0a52e6fb98e5403a06df9` |

---

## 💬 Feedback & Support

- Bug တွေ့ရှိပါက သို့မဟုတ် Feature အသစ်တောင်းဆိုလိုပါက [GitHub Issues](https://github.com/kaungkaungcodes/reclivo-studio/issues) တွင် ဖွင့်နိုင်ပါသည်။
- Release notes အပြည့်အစုံကို [CHANGELOG.md](CHANGELOG.md) နှင့် စည်းကမ်းချက်များကို [TERMS.md](TERMS.md) တွင် ဖတ်ရှုနိုင်ပါသည်။
