# E2iPlayer Subtitle Translator

**تطوير: Al-Kawaz**

إضافة لبرنامج E2iPlayer تترجم ملفات الترجمة إلى **العربية** مباشرة من جهاز Enigma2.

## المميزات

- ترجمة ملفات `SRT` و `VTT` و `ASS` و `SSA`
- حفظ الترجمة بجانب الملف الأصلي باسم ينتهي بـ `.ar`
- شريط تقدم، مع إمكانية إخفائه أو إلغاء الترجمة
- خيار **ترجمة الى العربية** من قائمة المشغل (حسب إصدار E2iPlayer)
- تعمل بدون مفاتيح API عن طريق Google، مع دعم Groq و Gemini و Grok

## المتطلبات

- جهاز Enigma2 بصورة تعمل بـ Python 3
- برنامج E2iPlayer (IPTVPlayer) منصب مسبقاً
- اتصال بالإنترنت

## التثبيت

عن طريق التلنت:

```bash
wget -O /tmp/subtranslator.ipk "https://raw.githubusercontent.com/abdulla-ahmed/E2player-subtitle-traslater/main/enigma2-plugin-extensions-subtranslator_1.2_all_nokeys.ipk" && opkg install --force-reinstall /tmp/subtranslator.ipk && init 4 && sleep 5 && init 3
```

الأمر ينزّل الحزمة ويثبتها ثم يعيد تشغيل الواجهة (بدون ريبوت).

## طريقة الاستخدام

1. ضع ملف الترجمة في `/media/hdd/IPTVCache/Subtitles` (ويمكن تغيير المسار من إعدادات الهوست).
2. افتح E2iPlayer ثم **Subtitle Translator**.
3. اختر الملف ثم **ابدأ الترجمة الى العربية**.

أثناء الترجمة: زر `OK` أو `EXIT` يخفي النافذة، والزر **الأحمر** يلغي الترجمة.

## المترجم ومفاتيح API (اختياري)

الحزمة لا تحتوي على أي مفاتيح. لاستخدام الذكاء الاصطناعي ضع مفتاحك الخاص في:

| الملف | الخدمة |
|---|---|
| `/etc/enigma2/groq.key` | Groq |
| `/etc/enigma2/ai.key` | Gemini أو Grok |

مثال:

```bash
echo "YOUR_API_KEY" > /etc/enigma2/ai.key
```

اختر المترجم من الإعدادات: **تلقائي** أو **Google** أو **Groq** أو **AI**. في الوضع التلقائي يُستخدم Google إذا لم يوجد مفتاح، ويُكمل Google الترجمة إذا تعذر الوصول إلى خدمة الذكاء الاصطناعي.

## ملاحظات

- لإضافة خيار الترجمة إلى المشغل تستبدل الحزمة الملف `iptvextmovieplayer.py` إذا كان من إصدار مدعوم. وإذا ظهر تحذير `different E2iPlayer version` فالهوست يعمل، ولا يضاف الخيار إلى المشغل.
- تحديث E2iPlayer قد يزيل خيار المشغل.
- نص الترجمة يُرسل إلى خدمة الترجمة المختارة.

## حذف البرنامج

```bash
opkg remove enigma2-plugin-extensions-subtranslator && init 4 && sleep 5 && init 3
```

ملفات المفاتيح في `/etc/enigma2` وملفات الترجمة لا تُحذف.
