<div dir="rtl">

# منح إذن النسخ المطابق عبر ADB

*لغات أخرى: [English](Grant-Mirror-Permission-via-ADB) | [繁體中文](使用-ADB-授予鏡像權限) | [Português (Brasil)](Conceder-Permissão-de-Espelhamento-via-ADB) | [Español](Conceder-Permiso-de-Duplicación-por-ADB) | [Deutsch](Spiegelungsberechtigung-per-ADB-erteilen) | [Français](Accorder-la-permission-de-duplication-via-ADB) | [Italiano](Concedere-il-permesso-di-mirroring-via-ADB) | [Türkçe](ADB-ile-Yansıtma-İzni-Verme) | [한국어](ADB로-미러링-권한-부여) | [Русский](Выдача-разрешения-на-дублирование-через-ADB) | [Tiếng Việt](Cấp-quyền-phản-chiếu-qua-ADB) | [Bahasa Indonesia](Berikan-Izin-Pencerminan-melalui-ADB) | [日本語](ADB-でミラーリング権限を付与) | [ไทย](ให้สิทธิ์สะท้อนหน้าจอผ่าน-ADB)*

*🌐 [النسخة الإلكترونية من هذا الدليل](https://screenonauto.lzn.idv.tw/docs/ar/grant-mirror-permission-via-adb/)*

يعرض Android افتراضيًا نافذة إذن في كل مرة يبدأ فيها ScreenOnAuto النسخ المطابق للشاشة.
يمكنك منح إذن **تسجيل الشاشة (MediaProjection)** مسبقًا عبر ADB فلا تظهر النافذة مجددًا.

وهذا الإذن أيضًا شرط لازم لميزة **نسخ هذا التطبيق فقط** (Android 15+)، إذ لا تعمل بدونه.

مع Shizuku أو صلاحيات الجذر، يؤدي خيار [**عدم السؤال عند بدء النسخ المطابق**](https://screenonauto.lzn.idv.tw/docs/ar/settings/#root_skip_consent) الغرض نفسه دون حاسوب.

## المتطلبات المسبقة

- [ADB (Android Debug Bridge)](https://developer.android.com/tools/releases/platform-tools) مثبَّت على حاسوبك
- تصحيح أخطاء USB مفعَّل على هاتفك (**الإعدادات ← خيارات المطوّرين ← تصحيح أخطاء USB**)
- الهاتف موصول عبر USB (أو ADB عبر Wi-Fi)

## الخطوات

1. افتح طرفية (موجّه الأوامر / PowerShell على Windows).

2. تأكد من أن ADB يرى جهازك:

   <pre dir="ltr">adb devices</pre>

   ينبغي أن يظهر جهازك بالحالة `device` (لا `unauthorized`).

3. امنح الإذن:

   <pre dir="ltr">adb shell appops set idv.lzn.screenonauto android:project_media allow</pre>

4. شغِّل ScreenOnAuto وابدأ النسخ المطابق — ينبغي ألا تظهر نافذة الإذن بعد الآن.

## إلغاء الإذن

لاستعادة السلوك الافتراضي (ظهور النافذة كل مرة):

<pre dir="ltr">adb shell appops set idv.lzn.screenonauto android:project_media default</pre>

## استكشاف الأخطاء

- **`error: device unauthorized`** — ابحث عن نافذة «السماح بتصحيح أخطاء USB؟» على هاتفك وانقر **سماح**.
- **النافذة ما زالت تظهر** — أوقف ScreenOnAuto قسريًا وأعد تشغيله. إن استمرت المشكلة فألغِ الإذن وامنحه مجددًا بالأمرين أعلاه.
- **أعدت تثبيت التطبيق (أو بدّلت بين قناتَي Play والتثبيت اليدوي)** — الحذف يمسح الإذن؛ أعد تنفيذ أمر المنح بعد إعادة التثبيت.
- **الإذن يُعاد ضبطه بعد إعادة التشغيل** — على بعض الأنظمة (مثل MIUI/HyperOS) لا تبقى أذونات `appops` بعد إعادة التشغيل. أعد تنفيذ الأمر بعد كل إعادة تشغيل؛ يوفّر عليك ADB عبر Wi-Fi (تصحيح الأخطاء اللاسلكي) توصيل الكابل في كل مرة، لكنه لا يمنع إعادة ضبط الإذن.

</div>
