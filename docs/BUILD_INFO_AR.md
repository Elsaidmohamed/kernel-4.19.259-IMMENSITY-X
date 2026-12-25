# معلومات إعادة بناء Immensity-X مع SukiSU Nova

## أهم شرط للبناء التزايدي

لا تحذف مجلد `/home/ubuntu/kernel_immensity_apollo/out` ولا تشغّل `make clean` أو `make mrproper`. هذا المجلد، حجمه نحو 725 MB، يحتوي ملفات object اللازمة ليعيد `make` ترجمة ما تغيّر فقط. مجلد `out` غير مرفق داخل ملف المعلومات؛ بقي في مساحة البناء الحالية.

ملف `kernel.config` هو نسخة كاملة من `out/.config` وقت نجاح البناء. لو استخدمت ملف الكونفج وحده مع مجلد `out` جديد، سيبدأ بناء كامل لأن ملفات object لن تكون موجودة.

## هوية المصدر والهدف

- المستودع: `https://github.com/UtsavBalar1231/kernel_xiaomi_sm8250.git`
- الإصدار الأساسي: Immensity-X `7.1.0`
- Commit الأساس: `09f811270e07d2e25cbbbb777143c3d828d4e012`
- حالة الشجرة وقت البناء: تعديلات محلية فوق tag `7.1.0`
- الجهاز: Xiaomi Mi 10T، codename `apollo`، فرع MIUI
- معمارية البناء: ARM64
- إصدار النواة الناتج: `4.19.259-IMMENSITY-X`
- مدير SukiSU المستخدم: `v3.0.0 (35000-6)` بحسب صورة المستخدم
- قيمة تعريف SukiSU وقت البناء: `KSU_VERSION=30007` و`KSU_VERSION_FULL=v3.0.0-sukisu-nova`

## المترجم ومخرجات البناء

- Clang: `Ubuntu clang version 14.0.6`
- LLD: `Ubuntu LLD 14.0.6`
- عدد عمال البناء في البيئة: 6
- هدف Make: `Image`
- نتيجة الأمر: `BUILD_EXIT=0`
- SHA-256 لملف `Image`: `3c0cf400fe76021fd9bf5ff064e7577e547cf6450be5bc180bbd958318e11c6b`
- `out/vmlinux` و`out/drivers/kernelsu/preinit/runner.elf` موجودان في مجلد البناء الحالي.
- سجل الترجمة الكامل موجود في `logs/build.log`، وسجل مزامنة الإعدادات في `logs/config.log`.

ظهرت رسالتا `find` عن عدم وجود `arch/arm64/boot/dts/` في نهاية سجل البناء، لكن بناء `Image` اكتمل وخرج الأمر صفرًا. لم تظهر أخطاء ترجمة أو ربط في فحص السجل.

## خيارات النواة

الملف `kernel.config` هو الكونفج الكامل المستخدم. أهم الخيارات التي تم التحقق منها:

```text
CONFIG_KSU=y
CONFIG_KSU_FEATURE_ADBROOT=y
CONFIG_KALLSYMS=y
CONFIG_KALLSYMS_ALL=y
CONFIG_DEBUG_KERNEL=y
# CONFIG_KPM is not set
# CONFIG_KSU_SUSFS is not set
CONFIG_IKCONFIG=y
CONFIG_IKCONFIG_PROC=y
```

الملف `root-options.fragment` يسجل خيارات SukiSU وADB root وKALLSYMS_ALL الأساسية. خيار `CONFIG_KALLSYMS=y` موجود في الكونفج الكامل، ويعتمد تفعيل `KALLSYMS_ALL` على `DEBUG_KERNEL` في هذه الشجرة.

## تعديلات المصدر اللازمة

- `tracked-source.patch` يحتوي تعديلات الملفات المتتبعة، ومنها ربط hooks اليدوية في `fs/exec.c` و`fs/open.c` و`fs/read_write.c` و`fs/stat.c` و`kernel/reboot.c`.
- `source-overlay/drivers-kernelsu/` يحتوي شجرة SukiSU Nova التي أضيفت للمصدر.
- `source-overlay/build-input/` يحتوي إعداد stock المستخرج المستخدم لإنتاج `/proc/config.gz`، ونسخة config Immensity المرجعية.
- `root-options.fragment` يحتوي إعدادات الخيارات الإضافية.

تعديل `kernel/Makefile` الذي يستخدم `build-input/apollo_stock_boot.config` هو تعديل رسالة Android System الموضح في الملف النصي المستقل المرفق.

## إعادة البناء التزايدي في شجرة البناء الحالية

نفّذ الخطوات التالية من `/home/ubuntu/kernel_immensity_apollo`. اترك مجلد `out` الحالي كما هو، ولا تبدأ بـ `clean` أو `mrproper`.

```bash
cd /home/ubuntu/kernel_immensity_apollo

scripts/config --file out/.config --enable DEBUG_KERNEL
scripts/config --file out/.config --enable KALLSYMS
scripts/config --file out/.config --enable KALLSYMS_ALL
scripts/config --file out/.config --enable KSU
scripts/config --file out/.config --enable KSU_FEATURE_ADBROOT
scripts/config --file out/.config --disable KPM
scripts/config --file out/.config --disable KSU_SUSFS
make O=out ARCH=arm64 olddefconfig

# إذا كان runner.elf أو headers اللازمة غير موجودة فقط:
make O=out ARCH=arm64 headers_install

make -j6 O=out ARCH=arm64 \
  CC=clang-14 LD=ld.lld-14 LLVM=-14 \
  KSU_VERSION=30007 \
  KSU_VERSION_FULL=v3.0.0-sukisu-nova \
  Image
```

أمر البناء الفعلي استخدم `-j$(nproc)` وكانت قيمة `nproc` تساوي 6. إعادة تشغيله على مجلد `out` نفسه بعد تعديل صغير تجعل Make يعيد بناء الملفات المتأثرة فقط.

## تطبيق التعديلات على نسخة مصدر جديدة

ابدأ من commit الأساس المذكور أعلاه. طبّق `tracked-source.patch`، ثم انسخ محتويات `source-overlay/drivers-kernelsu/` إلى `drivers/kernelsu/` ومحتويات `source-overlay/build-input/` إلى `build-input/`. انسخ `kernel.config` إلى `out/.config` قبل `olddefconfig`.

هذه الخطوات تجهّز المصدر والإعداد، لكنها لا تنقل object files؛ لذلك بناء نسخة جديدة بهذه الطريقة ليس تزايديًا. للبناء التزايدي الحقيقي احتفظ بمجلد `out` الحالي.

## ملفات الحزمة

- `kernel.config`: الكونفج الكامل المستخدم.
- `root-options.fragment`: الخيارات الإضافية المختصرة.
- `tracked-source.patch`: تعديلات المصدر المتتبعة.
- `source-overlay/`: ملفات SukiSU وملفات build-input غير المتتبعة.
- `logs/`: سجل البناء وسجل إعداد Kconfig.
- `IMMENSITY-X-APOLLO-SukiSU-Nova-v3.0.0-4.19.259-hooks-KALLSYMS.zip`: حزمة التفليش المسطّحة التي أُنتجت من هذا البناء.

لم يتم تفليش النواة أو اختبار الروت على الهاتف بعد هذا البناء.