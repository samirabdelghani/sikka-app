# سكّة.AI | تطبيق المشغل الميداني (Android)

هذا المستودع لتنزيل تطبيق سكّة الميداني فقط. كود المنصة خاص وليس هنا.

## تنزيل أحدث إصدار

**https://github.com/samirabdelghani/sikka-app/releases/latest/download/sikka-ai.apk**

الرابط ثابت ويعطي دائماً أحدث إصدار. ويعمل أيضاً الرابط القديم `https://sikka-ai.vercel.app/download/sikka-ai.apk` لأنه يحوّل إلى هنا.

## التثبيت

1. افتح الرابط من الجوال واسمح بالتثبيت من هذا المصدر عند الطلب.
2. يُثبَّت التطبيق فوق النسخة السابقة دون فقد البيانات (نفس معرّف التطبيق ومفتاح التوقيع).
3. **لا تحذف التطبيق قبل التحديث:** المسوح غير المرفوعة محفوظة على الجوال.

## نشر إصدار جديد (للمسؤول)

1. `cd mobile && npx eas build -p android --profile preview` في مستودع المنصة.
2. نزّل ملف APK من صفحة البناء في Expo وسمّه `sikka-ai.apk`.
3. هنا: **Releases ← Draft a new release**، وسم جديد مثل `app-YYYY-MM-DD`، وأرفق `sikka-ai.apk`، ثم **Publish release**.

---

# Sikka.AI field app (Android)

Downloads only: the platform source code is private and is not in this repository.

**Latest build:** https://github.com/samirabdelghani/sikka-app/releases/latest/download/sikka-ai.apk (permanent link; the old `https://sikka-ai.vercel.app/download/sikka-ai.apk` redirects here).

Installs over the previous version without losing data (same app id and signing key). Never uninstall first: surveys not yet uploaded live on the phone.

**Publishing a new build:** run `npx eas build -p android --profile preview` in the platform's `mobile/` folder, name the APK `sikka-ai.apk`, then create a new release here (tag `app-YYYY-MM-DD`) with that file attached.
