# إصلاح البناء — Sidra Fox

## التعديل
- إضافة تعريف AiSettings للتوافق مع AiClient.kt القديم الذي ظهر في سجل Klencod IDE.
- هذا التعريف وحده لا يفعّل الاتصال السحابي؛ مسار Qwen المحلي الحالي يستخدم LocalQwenEngine.
- SidraRepository.kt يتضمن بالفعل استيراد android.util.Base64 في هذه الحزمة.

## خطوات البناء في Klencod IDE
1. افتح مجلد Sidra_Fox_Native كاملاً، وليس مجلد app وحده.
2. نفّذ Sync/Reload Gradle.
3. نفّذ Clean Project ثم Build APK.
4. إذا بقي خطأ AiClient.kt أو Base64، فبيئة البناء تستخدم ملفات قديمة أو مجلداً مختلفاً عن هذه الحزمة.

## حالة التحقق
تم تصحيح مصدر الخطأ الظاهر في السجل، لكن لم يتم إنتاج APK أو تأكيد بناء ناجح في هذه البيئة لعدم توفر Android SDK وGradle.
