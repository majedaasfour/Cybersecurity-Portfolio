# تحليل تحدي Hack The Box – Developer Tools

**المنصة:** Hack The Box  
**التصنيف:** Web  
**الأدوات:** Microsoft Edge Developer Tools, Network, Console, Sources

## 1. مقدمة التحدي

يعتمد التحدي على لعبة نصية تفاعلية (Text-Based Adventure Game)، حيث يتعين على اللاعب إدخال أوامر محددة للانتقال بين مراحل اللعبة.

كان الهدف من التحدي تحليل تطبيق الويب وفهم طريقة معالجة الأوامر، واكتشاف كيفية الوصول إلى الوظيفة السرية من خلال تحليل JavaScript والاتصال مع Backend.

## 2. الاستطلاع الأولي (Reconnaissance)

بدأت بفتح صفحة التحدي ومراقبة سلوك التطبيق.

بعد بدء اللعبة ظهرت مجموعة من الخيارات مثل:

- HEAD NORTH
- HEAD SOUTH
- HEAD EAST
- HEAD WEST

استخدمت Developer Tools لفحص الملفات والطلبات التي يرسلها التطبيق.

لاحظت وجود ملفات JavaScript، أهمها:

- main.js
- commands.js
- game.js

كما لاحظت وجود طلب API باسم:

`/api/options`

## 3. تحليل API

قمت بفحص الطلب:

`GET /api/options`

وأعاد الخادم بيانات JSON تحتوي على الأوامر المتاحة في كل مرحلة.

من أهم الملاحظات وجود مفتاح إضافي باسم:

`secret`

وكان يحتوي على العبارة:

`Blip-blop, in a pickle with a hiccup! Shmiggity-shmack`

أصبحت هذه المعلومة نقطة مهمة في التحقيق.

## 4. تحليل JavaScript

### تحليل fetchOptions()

وجدت الدالة:

```javascript
const fetchOptions = () => {
    fetch('/api/options')
        .then((data) => data.json())
        .then((res) => {
            availableOptions = res.allPossibleCommands;
        });
};
```

تقوم هذه الدالة بجلب الأوامر من API وتخزينها داخل المتغير `availableOptions`.

### تحليل CheckMessage()

وجدت شرط التحقق التالي:

```javascript
if (
    availableOptions[currentStep].includes(currentCommand) ||
    availableOptions['secret'].includes(currentCommand)
)
```

يقوم الشرط بفحص ما إذا كان الأمر موجوداً ضمن خيارات المرحلة الحالية أو ضمن قائمة الأوامر السرية.

لاحظت أن قائمة `secret` منفصلة عن خيارات المراحل الأربع، وأن الشرط يسمح بتمرير أمر منها حتى لو لم يكن ضمن خيارات المرحلة الحالية.

كانت هذه أهم ملاحظة في تحليل الكود.

## 5. تحليل الاتصال مع Backend

بعد قبول الأمر في Frontend، يرسل التطبيق طلباً إلى:

`POST /api/monitor`

باستخدام:

```javascript
fetch('/api/monitor', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        command: currentCommand
    })
});
```

يتضمن الطلب قيمة الأمر ضمن JSON، ثم يستقبل التطبيق استجابة الخادم ويعرض الرسالة في واجهة اللعبة.

## 6. اختبار سلوك التطبيق

### الاختبار الأول: إدخال أمر غير صالح

أدخلت الأمر:

`HELLO`

ظهرت رسالة رفض داخل اللعبة:

`You do realise its not a park where you can just play around...`

بعد مراجعة الكود، اتضح أن هذه الرسالة تصدر من Frontend عندما لا يتحقق شرط قبول الأمر.

### الاختبار الثاني: إرسال طلب مباشر

استخدمت Developer Tools Console لإرسال طلب POST مباشر إلى:

`/api/monitor`

مع البيانات:

```json
{
    "command": "HELLO"
}
```

كانت الاستجابة:

**HTTP 500 – Internal Server Error**

```json
{
    "message": "What are you trying to break??"
}
```

أثبتت التجربة أن الطلب وصل إلى Backend، وأن استجابته تختلف عن رسالة الرفض المحلية في Frontend.

ولا تكفي هذه النتيجة وحدها لتحديد آلية التحقق الداخلية في الخادم.

## 7. اكتشاف الأمر السري

عدت إلى بيانات `/api/options` وراجعت قيمة `secret`.

ربطت هذه المعلومة بشرط التحقق الذي وجدته في `CheckMessage()`.

بعد ذلك اختبرت العبارة السرية كما ظهرت في استجابة API، من خلال واجهة اللعبة.

## 8. النتيجة النهائية (Flag)

أعاد Backend استجابة تحتوي على Flag الخاص بالتحدي:

```text
HTB{D3v3l0p3r_t00l5_4r3_b35t_wh4t_y0u_Th1nk??!_705f6ef891b8f38585d758c577da96ea}
```

**تم حل التحدي بنجاح.**

## 9. الدروس الأمنية المستفادة

خلال هذا التحدي تعلمت:

1. أهمية فحص ملفات JavaScript أثناء Web Reconnaissance.
2. كيفية اكتشاف API endpoints من خلال Network.
3. فهم HTTP GET وPOST.
4. تحليل JSON Requests وResponses.
5. التمييز بين Frontend Validation وBackend Validation.
6. أهمية الانتباه إلى البيانات التي يكشفها التطبيق للمتصفح.
7. تتبع تدفق البيانات من إدخال المستخدم حتى استجابة الخادم.

## 10. التوصيات الأمنية

- عدم الاعتماد على Frontend Validation كوسيلة حماية.
- تطبيق Server-Side Validation داخل Backend.
- تجنب كشف الأوامر السرية أو المعلومات غير الضرورية ضمن API responses.
- التحقق من صلاحية العمليات داخل الخادم.
- استخدام HTTP Status Codes مناسبة عند رفض الطلبات.
- تجنب كشف تفاصيل الأخطاء الداخلية للمستخدم.

## 11. الخاتمة

تم حل التحدي من خلال تحليل منطق التطبيق بدلاً من الاعتماد على التخمين.

بدأت العملية بفحص Network Requests، ثم تحليل JavaScript، واكتشاف قائمة الأوامر السرية، وفهم كيفية إرسال الأوامر إلى Backend.

كانت أهم نقطة تعلمتها هي أن واجهة المستخدم ليست حداً أمنياً موثوقاً، وأن تحليل منطق التطبيق وتدفق البيانات يساعد في فهم سلوكه واكتشاف نقاط الضعف المحتملة.

**Skills Practiced:**

Web Reconnaissance | JavaScript Analysis | API Analysis | HTTP Requests | Network Inspection | Frontend/Backend Validation | CTF Problem Solving
