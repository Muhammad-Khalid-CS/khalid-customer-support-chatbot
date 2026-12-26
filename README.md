# Khalid Customer Support Chatbot

[English](#english) | [اردو](#urdu)

**Khalid Customer Support Services** ایک bilingual, responsive web chatbot ہے جو 24/7 Maryam Ki Dastak services کے لیے English اور Urdu میں customer support فراہم کرتا ہے۔ یہ application محفوظ locally چل سکتی ہے، PWA کے طور پر install کی جا سکتی ہے، اور Android WebView APK میں بھی wrap کی جا سکتی ہے۔

**Live repository:** https://github.com/Muhammad-Khalid-CS/khalid-customer-support-chatbot

## English

### Features

- English and Urdu interface with RTL support
- English, Urdu, and Roman Urdu chat questions
- Keyword-based FAQ matching and smart fallback responses
- Searchable list of Maryam Ki Dastak services
- Required documents shown for each service
- One-tap WhatsApp booking and direct phone, WhatsApp, and email links
- Add, edit, delete, search, import, and export FAQs
- Customer query log for unanswered questions
- Customizable business details, welcome messages, and theme colors
- Browser-based local storage for chat, FAQs, settings, and query logs
- Progressive Web App support with offline caching
- Android WebView integration files

### Supported Service Categories

- Birth, death, marriage, and divorce certificates
- Domicile, e-stamp paper, Fard, and land mutation
- Vehicle registration, ownership transfer, token tax, and property tax
- Police character certificate, police verification, tenant registration, and FIR copy
- Learner, renewed, duplicate, and international driving licences

### Project Structure

```text
.
├── index.html                 # Main responsive web application
├── manifest.json              # PWA metadata and app icons
├── sw.js                      # Service worker for offline caching
├── icon-192.png               # PWA icon
├── icon-512.png               # PWA icon
├── android_studio_files/
│   ├── mainactivity.kt        # Android WebView implementation
│   └── androidmanifest.xml    # Android manifest example
└── readme_apk_guide.txt       # Short APK build guide
```

### Run Locally

You need only a modern web browser and a local HTTP server.

```bash
git clone https://github.com/Muhammad-Khalid-CS/khalid-customer-support-chatbot.git
cd khalid-customer-support-chatbot
python3 -m http.server 8080
```

Open `http://localhost:8080` in a browser.

The service worker is registered only for HTTP/HTTPS locations. Opening `index.html` directly through `file://` may limit PWA and browser storage behavior.

### Deploy with GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Save and wait for GitHub Pages to publish the site.

You can also deploy the repository folder to Netlify, Vercel, Cloudflare Pages, or another HTTPS static host.

### Install as a PWA

1. Open the deployed HTTPS link in Chrome or Edge.
2. Open the browser menu.
3. Select **Install app** or **Add to Home screen**.

The app uses a standalone portrait layout and stores data in the browser with `localStorage`.

### Build an Android APK

#### Option 1: PWA Builder

1. Deploy the project over HTTPS.
2. Open the deployed link in PWABuilder:
   https://www.pwabuilder.com
3. Generate the Android package and follow PWABuilder's signing instructions.

#### Option 2: Android Studio

The repository includes a sample WebView wrapper:

- Package: `com.khalid.customersupport`
- Main activity: `android_studio_files/mainactivity.kt`
- Manifest: `android_studio_files/androidmanifest.xml`

Place `index.html`, `manifest.json`, `sw.js`, and icon files in `app/src/main/assets/`, add the provided Kotlin activity to the Android project, and use the provided manifest as a reference. Update the project launcher icon and application resources as required.

In Android Studio, select **Build → Build APK(s)** to generate an APK.

### Configuration

Open the **Settings** tab to update:

- Business name
- Service hours
- Phone/WhatsApp number
- Email address
- English welcome message
- Urdu welcome message
- Interface theme color

Settings and FAQs are saved in browser local storage. Use **Export JSON** in the FAQs view to download a backup, and **Import JSON** to restore one.

### Contact

- **WhatsApp/Call:** `03424215889`
- **WhatsApp:** https://wa.me/923424215889
- **Email:** muhammadkhalid65787@gmail.com
- **Official Punjab Dastak helpline:** `1202`

---

## Urdu

### خصوصیات

- English اور Urdu دونوں زبانوں کی support، Urdu کے لیے RTL layout
- English، اردو اور Roman Urdu میں سوالات پوچھنے کی صلاحیت
- Keywords کی بنیاد پر FAQ matching اور smart fallback answers
- Maryam Ki Dastak سروسز کی searchable فہرست
- ہر سروس کے لیے ضروری documents کی معلومات
- WhatsApp booking، کال اور email کے لیے direct links
- FAQs شامل، edit، delete، search، import اور export
- غیر درج questions کے لیے customer query log
- Business details، welcome messages اور theme color کو customize کرنے کا اختیار
- Chat، FAQs، settings اور logs کے لیے browser local storage
- Offline caching کے ساتھ PWA support
- Android WebView کے لیے sample integration files

### سروسز

- پیدائش، وفات، شادی اور طلاق کے سرٹیفکیٹ
- ڈومیسائل، ای اسٹامپ، فرد اور انتقالِ زمین
- گاڑی رجسٹریشن، ٹرانسفر، ٹوکن ٹیکس اور پراپرٹی ٹیکس
- پولیس کریکٹر، پولیس ویری فکیشن، کرایہ دار اندراج اور FIR copy
- لرنر، رینیول، ڈپلیکیٹ اور انٹرنیشنل ڈرائیونگ لائسنس

### انسٹال یا چلانے کا طریقہ

```bash
git clone https://github.com/Muhammad-Khalid-CS/khalid-customer-support-chatbot.git
cd khalid-customer-support-chatbot
python3 -m http.server 8080
```

براؤزر میں `http://localhost:8080` کھولیں۔

### GitHub Pages پر publish کریں

1. GitHub repository کھولیں۔
2. **Settings → Pages** پر جائیں۔
3. **Build and deployment** میں **Deploy from a branch** منتخب کریں۔
4. `main` branch اور `/ (root)` folder منتخب کریں۔
5. Save کریں اور GitHub Pages کے publish ہونے کا انتظار کریں۔

آپ اس folder کو Netlify، Vercel یا کسی اور HTTPS static hosting service پر بھی deploy کر سکتے ہیں۔

### PWA کے طور پر install کریں

1. HTTPS deployed URL Chrome یا Edge میں کھولیں۔
2. Browser menu کھولیں۔
3. **Install app** یا **Add to Home screen** منتخب کریں۔

### Android APK کیسے بنائیں

1. پہلے project کو HTTPS hosting پر deploy کریں۔
2. PWABuilder میں `https://www.pwabuilder.com` کھولیں اور deployed URL ڈالیں۔
3. Android package generate کریں۔

Android Studio کے لیے `android_studio_files/mainactivity.kt` اور `android_studio_files/androidmanifest.xml` موجود ہیں۔ ان فائلوں کا استعمال کرتے ہوئے `index.html` کو `app/src/main/assets/` میں رکھیں، پھر **Build → Build APK(s)** منتخب کریں۔

مزید مختصر ہدایات `readme_apk_guide.txt` میں موجود ہیں۔

### رابطہ

- **واٹس ایپ/کال:** `03424215889`
- **واٹس ایپ:** https://wa.me/923424215889
- **ای میل:** muhammadkhalid65787@gmail.com
- **سرکاری دستک ہیلپ لائن:** `1202`
