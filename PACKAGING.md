# تغليف التطبيق: أندرويد وويندوز

التطبيق صفحة واحدة على GitHub Pages ومسجَّل كـPWA (manifest + service worker).
من هنا يُنتَج ملف أندرويد أو حزمة ويندوز دون تغيير في الكود.

## أندرويد (APK / AAB)
الطريقة المعتمدة: Trusted Web Activity حول نفس الرابط.

1. المتطلبات: Node 18+، JDK 17، Android SDK (build-tools 34)، ومفتاح توقيع (`key.jks`).
2. `npm i -g @bubblewrap/cli`
3. `bubblewrap init --manifest https://ametube02-beep.github.io/rehana-foundation/manifest.webmanifest`
   - packageId: `org.rehana.foundation`
   - استخدم `twa-manifest.json` المرفق كمرجع للقيم.
4. `bubblewrap build` ينتج `app-release-signed.apk` و`app-release-bundle.aab`.
5. للربط الرقمي: انشر `assetlinks.json` على المسار
   `https://ametube02-beep.github.io/.well-known/assetlinks.json` (يولّده bubblewrap من بصمة مفتاح التوقيع).

## ويندوز (Desktop)
- الأسرع: تثبيت الموقع كتطبيق من Edge أو Chrome («تثبيت هذا الموقع كتطبيق») — يعمل بلا إنترنت لهيكل الواجهة.
- حزمة MSIX: استخدم PWABuilder (pwabuilder.com) على نفس الرابط وأنتج حزمة `.msix` موقَّعة بشهادة.
- بديل كامل التحكم: غلاف Tauri يفتح الرابط نفسه؛ لا يحتاج تعديلًا في الواجهة.

## ملاحظة صدق
لم يُبنَ APK ولا MSIX داخل بيئة العمل الحالية: لا يوجد Android SDK ولا شهادة توقيع ولا حساب متجر.
الملفات أعلاه تجعل البناء خطوة أوامر واحدة على جهاز فيه الأدوات، والواجهة نفسها مختبرة على المتصفح.
