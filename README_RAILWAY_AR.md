# نشر BEXO Music Bot على Railway

## 1) رفع المشروع
- فك ضغط `music_Bexo_Railway.zip`.
- ارفع محتويات المجلد إلى مستودع GitHub جديد.
- لا ترفع ملف `.env` أو أي توكن أو قاعدة بيانات شخصية.

## 2) إنشاء الخدمة
- من Railway اختر **New Project → Deploy from GitHub Repo**.
- اختر المستودع. سيكتشف Railway ملف `Dockerfile` ويبني الصورة تلقائياً.

## 3) متغيرات البيئة (Variables)
أضف:
- `BOT_TOKEN`: توكن البوت من BotFather.
- `OWNER_ID`: رقم Telegram ID لحساب المدير.
- `CHANNEL_USERNAME`: أسماء القنوات مفصولة بفاصلة، مثل `BEXO50,xppx56`.
- `MAX_FILE_SIZE_MB`: الحد الداخلي للملف، الافتراضي `100`.
- `LOG_LEVEL`: القيمة `INFO`.
- `DATA_DIR`: القيمة `/app/storage`.
- `LOCAL_BOT_API`: القيمة `false`.

## 4) التخزين الدائم
- افتح الخدمة في Railway ثم **Volumes → Add Volume**.
- اجعل Mount Path هو `/app/storage`.
- هذا المسار يحفظ قاعدة البيانات وإعدادات الاشتراك الإجباري وصورة الغلاف بين عمليات النشر.

## 5) النشر
احفظ المتغيرات ثم نفّذ Deploy، وافتح Deploy Logs. يجب أن يظهر سجل يشير إلى استخدام Official Telegram Bot API وأن البوت بدأ بنجاح.

## حدود Telegram المهمة
هذه الإعدادات تستخدم Telegram Bot API الرسمي. لذلك لا توفر حد الملفات الكبير الذي كان يوفره Local Bot API؛ حدود التنزيل والرفع القياسية تختلف حسب العملية ونوع الملف وقد تتغير من Telegram. قيمة `MAX_FILE_SIZE_MB` حد داخلي فقط ولا تتجاوز حدود Telegram. لدعم ملفات كبيرة جداً يلزم تشغيل Local Bot API Server منفصل وإعداده وربطه عبر `LOCAL_BOT_API=true` و`LOCAL_API_URL` و`LOCAL_FILE_API_URL`.

## ملاحظات
- لا تضف `PORT` ولا تحتاج إلى دومين؛ هذا البوت يعمل كـ Worker عبر polling وليس كخادم ويب.
- لا تشغّل أكثر من نسخة Worker للبوت نفسه في الوقت ذاته، لتجنب تعارض polling.
- لا ترفع `.env` إلى GitHub. إذا سبق نشر التوكن علناً، ألغِه من BotFather وأنشئ توكناً جديداً.
