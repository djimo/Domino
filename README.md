# دومينو - حاسبة النقاط

## تحويل إلى APK باستخدام Capacitor

### المتطلبات
1. تثبيت [Node.js](https://nodejs.org/)
2. تثبيت [Android Studio](https://developer.android.com/studio)
3. تثبيت JDK (Java Development Kit)

### الخطوات

#### 1. تثبيت الحزم
افتح Terminal/CMD داخل هذا المجلد ونفّذ:
```bash
npm install
```

#### 2. إضافة منصة Android
```bash
npx cap add android
```

#### 3. مزامنة الملفات
```bash
npx cap sync
```

#### 4. فتح المشروع في Android Studio
```bash
npx cap open android
```

#### 5. بناء APK
داخل Android Studio:
- اذهب إلى: `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
- أو: `Build` → `Generate Signed Bundle / APK` (للنشر)

ملف APK سيتم إنشاؤه في:
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### ملفات المشروع

| الملف | الوظيفة |
|-------|---------|
| `index.html` | التطبيق الرئيسي |
| `manifest.json` | بيانات PWA |
| `sw.js` | Service Worker |
| `icon-*.png` | أيقونات بجميع المقاسات |
| `capacitor.config.json` | إعدادات Capacitor |
| `package.json` | الحزم |

### مقاسات الأيقونات المضمنة
- 72×72, 96×96, 128×128, 144×144
- 152×152, 192×192, 384×384, 512×512
