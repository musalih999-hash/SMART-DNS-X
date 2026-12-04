SMART DNS X — مشروع Android WebView

هذا مشروع Android Studio يغلّف ملف HTML الحالي داخل تطبيق Android باستخدام WebView.
تم تضمين صفحة HTML كما هي في app/src/main/assets/index.html، مع تفعيل JavaScript وDOM Storage
حتى تعمل واجهة التطبيق وحفظ اختيار اللغة عبر localStorage على الجهاز.

طريقة إنشاء APK:
1) ثبّت Android Studio على الكمبيوتر.
2) فك ضغط SMART_DNS_X_Android_Project.zip.
3) افتح Android Studio ثم اختر Open وحدد مجلد SMART_DNS_X_Android_Project.
4) انتظر Gradle Sync وتنزيل Android SDK المطلوب (API 35).
5) من القائمة Build اختر Build Bundle(s) / APK(s) ثم Build APK(s).
6) ستجد الملف عادةً في app/build/outputs/apk/debug/app-debug.apk.

ملاحظات مهمة:
- هذا يحوّل واجهة HTML إلى تطبيق Android قابل للتثبيت.
- لا يضيف وحده خدمة VPN حقيقية أو تغيير DNS على مستوى النظام أو جدار حماية فعلي؛ هذه الوظائف
  تحتاج تنفيذ Android Native وخدمة VPNService وصلاحيات وتدفقات موافقة مناسبة.
- معرّف التطبيق الحالي: com.smartdnsx.app
- الحد الأدنى للنظام: Android 6.0 (API 23).
