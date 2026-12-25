# كيرنل 4.19.259-IMMENSITY-X

حزمة إعادة بناء تزايدي لنواة Xiaomi Mi 10T (`apollo`) على MIUI، مبنية على Immensity-X 7.1.0 مع SukiSU Nova.

## مصدر الأساس والتعديلات

المصدر الأساسي هو [`UtsavBalar1231/kernel_xiaomi_sm8250`](https://github.com/UtsavBalar1231/kernel_xiaomi_sm8250) عند commit `09f811270e07d2e25cbbbb777143c3d828d4e012` (tag `7.1.0`). هذا المستودع يحفظ الكونفج الكامل، وتعديلات المصدر الخاصة بـSukiSU، وملفات SukiSU الجديدة، وسجلات البناء. لم تُنسخ شجرة المصدر upstream كاملة لأنّها متاحة عند commit محدد بالرابط أعلاه.

## محتويات هذا المستودع

- `config/kernel.config`: نسخة كاملة من `out/.config` عند البناء الناجح.
- `config/root-options.fragment`: خيارات KSU وADB root وKALLSYMS_ALL الأساسية.
- `patches/tracked-source.patch`: تغييرات الملفات المتتبعة، ومنها وصلات SukiSU اليدوية وإعداد IKCONFIG.
- `overlay/drivers/kernelsu/`: شجرة SukiSU Nova المضافة للمصدر.
- `overlay/build-input/`: ملفات مقارنة الإعدادات وملف stock المستخدم في بيانات IKCONFIG.
- `docs/BUILD_INFO_AR.md`: معلومات البناء وأوامره بالتفصيل.
- `docs/WARNING_FIX_AR.txt`: شرح تعديل الرسالة التي كانت تظهر عند بدء الجهاز.
- `logs/`: سجل البناء وسجل مزامنة Kconfig.

## ملفات البناء المحفوظة

افتح إصدار GitHub Release المسمى `incremental-2026-12-25`. يحتوي على `out-cache-4.19.259-IMMENSITY-X.tar.gz`، وحزمة AnyKernel الجديدة، وحزمة معلومات إعادة البناء. الـcache المضغوط يحتفظ بملفات object حتى يكمل Make البناء تزايديًا.

ملفات `boot.img` و`dtbo.img` الأصلية ونسخ ZIP القديمة غير مرفوعة. ملف config المستخرج من boot الأصلي موجود بدلًا منها ضمن `overlay/build-input/`.

## استعادة البناء التزايدي

1. استخدم المصدر عند commit الأساس المذكور أعلاه. لاستعادة المصدر من جديد، انسخه من المستودع upstream إلى المسار `/home/ubuntu/kernel_immensity_apollo`.
2. طبّق `patches/tracked-source.patch`، ثم انسخ `overlay/drivers/kernelsu/` إلى `drivers/kernelsu/` وملفات `overlay/build-input/` إلى `build-input/`.
3. نزّل `out-cache-4.19.259-IMMENSITY-X.tar.gz` من الإصدار المذكور، واستخرجه في جذر شجرة المصدر. سيُعاد إنشاء مجلد `out/`.
4. حافظ على المسار نفسه قدر الإمكان، ولا تشغّل `make clean` أو `make mrproper`.

```bash
cd /home/ubuntu/kernel_immensity_apollo
make O=out ARCH=arm64 olddefconfig
make -j6 O=out ARCH=arm64 \
  CC=clang-14 LD=ld.lld-14 LLVM=-14 \
  KSU_VERSION=30007 \
  KSU_VERSION_FULL=v3.0.0-sukisu-nova \
  Image
```

لو حُذفت الملفات الوسيطة من `out/` أو لم تُستعد، سيصبح البناء كاملًا بدلًا من تزايدي. راجع `docs/BUILD_INFO_AR.md` قبل تغيير الخيارات أو مسار المصدر.

## مواصفات الناتج

إصدار النواة `4.19.259-IMMENSITY-X`. الإعدادات الأساسية: `CONFIG_KSU=y` و`CONFIG_KSU_FEATURE_ADBROOT=y` و`CONFIG_KALLSYMS=y` و`CONFIG_KALLSYMS_ALL=y` و`CONFIG_DEBUG_KERNEL=y`. يظل KPM وSUSFS متوقفين. ملف `checksums/SHA256SUMS.txt` يتحقق من ملفات إعادة البناء والـoverlay.

نجاح البناء لا يعني أن الحزمة اختُبرت على الهاتف؛ لم يتم تفليشها أو التحقق من الروت على الجهاز.