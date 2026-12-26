# شجرة 4.19.259 الاستوك — Apollo / ROOT252

مستودع إعادة البناء التزايدي لنواة Xiaomi Mi 10T (`apollo`) على MIUI، بإصدار `4.19.259-IMMENSITY-X` ودمج SukiSU Nova v3.0.0.

## الإصدار الكامل

[ROOT252 — شجرة 4.19.259 الاستوك](https://github.com/Elsaidmohamed/kernel-4.19.259-IMMENSITY-X/releases/tag/root252-4.19.259-2026-12-26)

أصول الإصدار تحتوي على:

- أصل الشجرة مع التسمية العربية `شجرة 4.19.259 الاستوك — الشجرة الكاملة وملفات البناء التزايدي`. اسم التنزيل الفعلي لدى GitHub هو `4.19.259.tar.gz`؛ ويحتوي الأرشيف مجلدًا داخليًا اسمه `شجرة 4.19.259 الاستوك`، مع شجرة المصدر ومجلد `out/` المحفوظ للبناء التزايدي، و`out/.config` وملفات البناء الوسيطة ودليل إعادة البناء العربي.
- الأرشيف يتضمن أيضًا مجلد `.git` بسجل Git التاريخي للشجرة حتى commit الأساس `09f811270e07d2e25cbbbb777143c3d828d4e012`. تغييرات ROOT252 الحالية محفوظة في شجرة العمل فوق هذا الأساس، وليست commit منفصلًا داخل سجل المصدر.
- ZIP التفليش الكامل على قالب AnyKernel3 السابق: يحتوي `kernels/miui/Image` الجديدة مع ملفات MIUI `dtb` و`dtbo.img` وبقية ملفات القالب؛ واستُبدلت صورة MIUI فقط. صور AOSP/AOSPA الأخرى بقيت كما في القالب السابق.
- `SHA256SUMS_ROOT252_GITHUB.txt` للتحقق من أرشيف الشجرة وحزمة التفليش وصورة `Image` الخام داخل مجلد الشجرة.

## مصدر الشجرة وإعداد الروت

الأساس: `UtsavBalar1231/kernel_xiaomi_sm8250` عند commit `09f811270e07d2e25cbbbb777143c3d828d4e012`. مصدر SukiSU Nova داخل `drivers/kernelsu` من commit `5a3ec4145059ed2c4f22c70a16a28a616e104c33`.

إعداد ROOT252 الفعلي محفوظ كاملًا في `out/.config`، ويتضمن KernelSU وADB root وARM64 branch-link وLSM hooks. تبقى `KPM` و`SUSFS` و`Kprobes` وsyscall-table tampering غير مفعّلة. يحتوي الأرشيف كذلك `root-options.fragment` و`ROOT252_BUILD_INFO_AR.md`.

## البناء التزايدي

نزّل `4.19.259.tar.gz` من صفحة الإصدار وفكّه؛ ادخل مجلد `شجرة 4.19.259 الاستوك` وحافظ على `out/` كما هو. لا تشغّل `make clean` أو `make mrproper`:

```bash
make -j6 O=out ARCH=arm64 \
  CC=clang-14 HOSTCC=clang-14 HOSTCXX=clang++-14 \
  LD=ld.lld-14 LLVM=-14 \
  KSU_VERSION=30007 \
  KSU_VERSION_FULL=v3.0.0-sukisu-nova \
  Image
```

الناتج المسجل `out/arch/arm64/boot/Image`، وإصداره `4.19.259-IMMENSITY-X`. SHA-256: `20fe7d0da6e4da86bf30d30682204f9f0b9662a9975933ab4d434f7d83d426f9`.

## وصف حالة التجربة

تم دمج وبناء SukiSU Nova v3.0.0 بإعداد ROOT252، وانتهى البناء بنجاح. **أفاد المستخدم بأنه فلش حزمة التفليش الحالية على جهازه وأنها اشتغلت.** كما أكد سابقًا أن الجهاز أقلع وعمل الروت على مرجع ROOT252. لم تُضف إصلاحات بطارية جديدة؛ تغييرات البطارية الموجودة مسبقًا حُفظت كما هي.

تنبيه: سكربت AnyKernel3 الموروث يختار payload حسب flavor الروم ويفلش `dtbo.img` الخاص بالـpayload المحدد؛ استخدم الحزمة فقط مع Apollo والـROM المطابق.
