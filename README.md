# تطبيق Chat (Capacitor + Dify)

يغلّف هذا المشروع رابط منصة Dify في تطبيق أندرويد/iOS.

## الطريقة 1: بناء APK بدون أي تثبيت (عبر GitHub)
1. أنشئ مستودعاً جديداً على github.com وارفع محتويات هذا المجلد.
2. افتح تبويب Actions ثم "Build Android APK" ثم Run workflow.
3. بعد دقائق حمّل `app-debug-apk` من قسم Artifacts، ثم ثبّت الملف على هاتفك.

## الطريقة 2: البناء على جهازك
```bash
npm install
npx cap add android
npx cap sync
npx cap open android   # يفتح Android Studio ثم Build > Build APK
```
لـ iOS (يتطلب Mac و Xcode):
```bash
npx cap add ios
npx cap open ios
```

## التخصيص
- تغيير الاسم والمعرّف: `appName` و `appId` في capacitor.config.json
- تغيير الرابط: `server.url` (وعدّل www/index.html أيضاً)
- الأيقونة: ضع icon.png (1024x1024) في مجلد resources ثم:
  `npm i -D @capacitor/assets && npx capacitor-assets generate`

## للنشر على Google Play
يلزم بناء نسخة release موقّعة (AAB) من Android Studio: Build > Generate Signed Bundle.
