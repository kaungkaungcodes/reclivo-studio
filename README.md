<div align="center">
  <img src="docs/logo.svg" alt="Reclivo Studio Logo" width="96" height="96" />
  <h1>Reclivo Studio (Android)</h1>
  <p>
    <strong>AI Video Recap &amp; Smart Burmese Dubbing Studio — On Your Android Phone</strong><br/>
    ဖုန်းတစ်လုံးတည်းနဲ့ ဗီဒီယို Recap &amp; မြန်မာ Dubbing များကို GPU Speed ဖြင့် ဖန်တီးနိုင်မယ့် Mobile Studio
  </p>

  <p>
    <a href="https://github.com/kaungkaungcodes/reclivo-studio/releases/latest">
      <img src="https://img.shields.io/badge/Download-v1.1.6%20APK-22D3EE?style=for-the-badge&logo=android&logoColor=white" alt="Download v1.1.6 APK" />
    </a>
    <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-34D399?style=for-the-badge" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/Render-GPU%20Hardware-6366F1?style=for-the-badge" alt="GPU Hardware Render" />
  </p>
</div>

> **Note / မှတ်ချက်:** This is the official **public releases & documentation repository** for Reclivo Studio. Compiled APK installers are hosted under [Releases](https://github.com/kaungkaungcodes/reclivo-studio/releases). Application source code is private and not hosted in this repository.

---

## 📥 Download APK (Latest: `v1.1.6`)

| Architecture | Size | Best For | Direct Download |
| :--- | :--- | :--- | :--- |
| **ARM64 (64-bit)** ⭐ | `70 MB` | 2018+ ဖုန်းအများစု (Recommended) | [**Download `Reclivo-Studio-v1.1.6-arm64.apk`**](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/v1.1.6/Reclivo-Studio-v1.1.6-arm64.apk) |
| **ARMv7 (32-bit)** | `61 MB` | ဖုန်းအဟောင်း / 32-bit Android များ | [**Download `Reclivo-Studio-v1.1.6-armv7.apk`**](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/v1.1.6/Reclivo-Studio-v1.1.6-armv7.apk) |

🌐 **Mobile-friendly Download Page:** <https://kaungkaungcodes.github.io/reclivo-studio/>

---

## 💻 Desktop Studio (Windows · macOS · Linux)

Desktop installers bundle static LGPL `ffmpeg` / `ffprobe`, `yt-dlp`, and Myanmar typography support (`Padauk` + 7 display fonts) with automatic GPU hardware encoder probing (`NVENC`, `VAAPI`, `QuickSync`, `AMF`, `VideoToolbox`).

| Platform | Package Formats | Install Notes | Download |
| :--- | :--- | :--- | :--- |
| **Windows (x64)** | `.exe` Setup (`v1.1.0` · `139 MB`) / Portable `.zip` (`193 MB`) | SmartScreen ပေါ်ပါက *More info → Run anyway* | [**Download `.exe` Installer**](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/desktop-v1.1.0/Reclivo-Studio-v1.1.0-windows-x64-setup.exe) · [Portable `.zip`](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/desktop-v1.1.0/Reclivo-Studio-v1.1.0-windows-x64.zip) |
| **macOS** | `.dmg` Disk Image (`v1.1.1` · `273 MB`) | Gatekeeper အတွက် *Right-click → Open* (သို့) `xattr -cr "Reclivo Studio.app"` | [**Download `Reclivo-Studio-v1.1.1-macos.dmg`**](https://github.com/kaungkaungcodes/reclivo-studio/releases/download/desktop-v1.1.1/Reclivo-Studio-v1.1.1-macos.dmg) |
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

## 🔐 SHA-256 Checksum Verification (`v1.1.6`)

Download ဆွဲထားသော APK ဖိုင် မှန်ကန်ကြောင်း စစ်ဆေးလိုပါက:

| File | SHA-256 |
| :--- | :--- |
| `Reclivo-Studio-v1.1.6-arm64.apk` | `03179350e6ac555bc6050152d943d8f9db19a3761e5c4cd9ecd3e36bfd019114` |
| `Reclivo-Studio-v1.1.6-armv7.apk` | `f041ec22db361b1cfde2661d7b30d34910600919bc78385dc6225944b5860db5` |
| `patch-arm64-v8a-v14-to-v15.rpatch` | `ef37491f9ce451b6a36e8f190bd1ee7f3ec844444106425d2dcbd22bd5ae0b9c` |
| `patch-armeabi-v7a-v14-to-v15.rpatch` | `883e1b21e1e663db149b2c0031c6d39bbbef5d707667b8d2a26bcaaf84357e63` |
| `patch-arm64-v8a-v13-to-v15.rpatch` | `b56aaa4feb573cbb6499225c8bd6debb0f0d1ceafd6ce9442fbc5b623a2dc098` |
| `patch-armeabi-v7a-v13-to-v15.rpatch` | `c7ccfa36a38211019f925ded8960e60a8dccbad0ed87361fa2a8c7dd9c44e62a` |
| `update-manifest.json` | `21c134847bd563526196d087727e817cc781f33fecab2eb96009582ccb508e91` |

---

## 💬 Feedback & Support

- Bug တွေ့ရှိပါက သို့မဟုတ် Feature အသစ်တောင်းဆိုလိုပါက [GitHub Issues](https://github.com/kaungkaungcodes/reclivo-studio/issues) တွင် ဖွင့်နိုင်ပါသည်။
- Release notes အပြည့်အစုံကို [CHANGELOG.md](CHANGELOG.md) နှင့် စည်းကမ်းချက်များကို [TERMS.md](TERMS.md) တွင် ဖတ်ရှုနိုင်ပါသည်။
