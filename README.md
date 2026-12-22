# Sabiha — বাংলা AI ফোন কন্ট্রোলার (Android Kotlin + Jetpack Compose)

এই জিপ ফাইলে আপনার দেওয়া সব ক্রাইটেরিয়া পূরণ করা সম্পূর্ণ **Android Studio প্রজেক্ট সোর্স কোড** রয়েছে।

## যা যা ইম্প্লিমেন্ট করা হয়েছে
- **Gemini Live ভয়েস** (`GeminiLiveClient.kt`) — 16kHz PCM ইন / 24kHz PCM আউট WebSocket স্ট্রিমিং, সাথে ব্যাকগ্রাউন্ড Google Search grounding
- **ফ্লোটিং অরব ওভারলে** (`FloatingOrbService.kt`) — যেকোনো অ্যাপের ওপর থেকে ড্র্যাগ ও ট্যাপ করে কল করা যায়
- **স্ক্রিন দেখে বুঝিয়ে দেওয়া** (`SabihaAccessibilityService.kt`) — API 30+ এ `takeScreenshot` নিয়ে Gemini Vision এ পাঠায় + ভিজিবল টেক্সট ডাম্প ফলব্যাক
- **ভয়েসে পুরো ফোন কন্ট্রোল** (`SabihaAccessibilityService.kt`, `DeviceController.kt`, `ToolDispatcher.kt`):
  - অ্যাপ খোলা, লিংক খোলা, ট্যাপ, টেক্সট ক্লিক, টাইপ, স্ক্রল, সোয়াইপ
  - Back, Home, Recents, Notifications, Quick Settings, Power menu, Screenshot, Lock Screen
  - ফ্ল্যাশলাইট, ভলিউম, ব্রাইটনেস, মিডিয়া প্লে/পজ/নেক্সট/প্রিভিয়াস
  - টাইমড স্ক্রিন লক (`lock_after` — যেমন ২০ মিনিট পর লক)
  - অ্যালার্ম (`AlarmClock.ACTION_SET_ALARM`)
  - কোড/নোট আসল ফাইল হিসেবে `Downloads/Sabiha/` ফোল্ডারে সেভ (`MediaStore.Downloads`)
- **৫টি প্ল্যাটফর্মে স্মার্ট অটো রিপ্লাই ও অ্যালার্ট** (`SabihaNotificationListener.kt`):
  - Messenger, WhatsApp, imo, Instagram, Telegram
  - প্ল্যাটফর্ম + কনট্যাক্ট অনুযায়ী আলাদা চ্যাট হিস্ট্রি ও রিপ্লাই লগ
  - আপনি / তুমি / তুই সম্বোধন সেটিং
  - প্রেরকের ভাষা (বাংলা / অভ্র / ইংরেজি) অনুযায়ী উত্তর, না বুঝলে `__UNSURE__` (চুপ থেকে অ্যালার্ট দেয়)
  - `alertOnly` রুল ("সুমাইয়া মেসেজ দিলে জানাও")
- **স্মৃতি, রিমাইন্ডার ও হিস্ট্রি** (`SabihaDatabase.kt` — Room DB)
- **নিজের API Key এনক্রিপ্টেড + অটো ফেইলওভার** (`KeyManager.kt` + `AiRouter.kt`) — Android Keystore `EncryptedSharedPreferences`, Gemini, Groq, OpenRouter, NVIDIA, Mistral সাপোর্ট
- **Google Sheet ব্যাকআপ ও রিস্টোর** (`SheetsBackupManager.kt`) — আপনার নিজের Apps Script Web App URL দিয়ে
- **Jetpack Compose UI** (`MainActivity.kt`) — ৫টি ট্যাব (ভয়েস, অটো রিপ্লাই, স্মৃতি, সেটআপ, সেটিংস)

## APK বিল্ড করার নিয়ম
1. জিপটি এক্সট্র্যাক্ট করে **Android Studio (Ladybug বা নতুন ভার্সন)** দিয়ে `SabihaApp` ফোল্ডারটি ওপেন করুন।
2. Gradle Sync শেষ হলে **Build > Build Bundle(s) / APK(s) > Build APK(s)** ক্লিক করুন (অথবা টার্মিনালে `./gradlew assembleDebug` চালান)।
3. ফোনে ইনস্টল করে **সেটআপ** ট্যাব থেকে এই ৩টি পারমিশন চালু করুন:
   - Accessibility Service (`Sabiha Phone Control`)
   - Notification Access (`Sabiha Smart Reply & Alerts`)
   - Display Over Other Apps (Floating Orb)
4. **সেটিংস** ট্যাবে নিজের Gemini / Groq / OpenRouter / NVIDIA / Mistral API Key যোগ করুন।

## Google Sheet ব্যাকআপ (ঐচ্ছিক Apps Script)
Google Sheet খুলে `Extensions > Apps Script`-এ নিচের কোডটি রেখে Web App হিসেবে Deploy করে URL-টি সেটিংসে বসান:

```javascript
function doPost(e) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const data = JSON.parse(e.postData.contents);
  const sheet = ss.getSheetByName('SabihaBackup') || ss.insertSheet('SabihaBackup');
  sheet.clear();
  sheet.getRange(1, 1).setValue(JSON.stringify(data));
  return ContentService.createTextOutput(JSON.stringify({ ok: true })).setMimeType(ContentService.MimeType.JSON);
}
function doGet(e) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sheet = ss.getSheetByName('SabihaBackup');
  const raw = sheet ? sheet.getRange(1, 1).getValue() : '{}';
  return ContentService.createTextOutput(raw).setMimeType(ContentService.MimeType.JSON);
}
```


## Android Studio ছাড়াই অটো-APK বিল্ড (GitHub Actions)
এই প্রজেক্টে `.github/workflows/build-apk.yml` যুক্ত করা আছে, যা দিয়ে পিসি বা Android Studio ছাড়াই সরাসরি GitHub থেকে `.apk` বানিয়ে ডাউনলোড করা যাবে:

1. GitHub-এ একটি নতুন (Public বা Private) রিপোজিটরি তৈরি করুন।
2. জিপটি এক্সট্র্যাক্ট করে `SabihaApp` ফোল্ডারের **ভেতরের সব ফাইল ও `.github` ফোল্ডার** রিপোজিটরিতে আপলোড/পুশ করুন।
3. রিপোজিটরির **Actions** ট্যাবে যান → **Build Sabiha APK** সিলেক্ট করুন (অটো শুরু না হলে **Run workflow** চাপুন)।
4. বিল্ড শেষ হলে (সবুজ টিক চিহ্ন) নিচে **Artifacts** সেকশন থেকে **`Sabiha-debug-apk`** ডাউনলোড করে আনজিপ করলেই `app-debug.apk` পেয়ে যাবেন—এটি সরাসরি Android ফোনে ইনস্টল করা যাবে।
