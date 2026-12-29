# إبراهيم حمدي

**مهندس ذكاء اصطناعي. أبني أنظمة ذكاء اصطناعي والبرمجيات الإنتاجية المحيطة بها.**

القاهرة، مصر · طالب سنة أخيرة علوم بيانات، جامعة حلوان الأهلية · متاح لفرص العمل

[LinkedIn](https://www.linkedin.com/in/ibrahim-al-jid) · [ihamdy1552005@gmail.com](mailto:ihamdy1552005@gmail.com) · [الموقع](https://ibrahim-al-jid.github.io) · [English](README.md)

## نبذة

أصمم أنظمة تكون فيها النماذج اللغوية مكونات برمجية وليست مجرد نافذة محادثة: وكلاء يخططون، يستدعون أدوات، يحتفظون بالحالة، وتراجعهم اختبارات وبوابات مراجعة قبل أي تسليم.

أعمل على المنتج كاملًا: تنسيق الوكلاء، والـ API، وقاعدة البيانات، وواجهة الويب أو الموبايل، وإعداد Docker الذي يشغّل كل ذلك. أهتم بمعمارية موثقة ومختبرة وصادقة بشأن ما اكتمل منها.

**ابدأ من هنا:** [الموقع](https://ibrahim-al-jid.github.io) · [بصيرة](https://github.com/Ibrahim-Al-Jid/Basira) · [TraceX](https://github.com/Ibrahim-Al-Jid/tracex) · [ملف مشاريع التعلم الآلي](https://github.com/Ibrahim-Al-Jid/Machine-Learning-Portfolio) · [ملف مشاريع نمذجة المعلومات](https://github.com/Ibrahim-Al-Jid/Information-Modeling-Portfolio)

## أعمل عليه الآن: TraceX

أداة مراجعة أمنية للكود المصدري تقوم على الأدلة، أعمل عليها مع فريق. تعطيها مشروعًا فتشغّل محللات مسجلة داخل بيئة معزولة، وكل نتيجة تشير إلى الملف والسطر والبصمة التي بُنيت عليها، وكل تشغيل ينشر سجل تغطية يقول ما قُرئ وما تُخطّي ولماذا.

- **78 قدرة فحص على 50 نوع ضعف**، تشغّل 7 أدوات بإصدارات مثبّتة: Semgrep وOSV-Scanner وGitleaks وTrivy وفحوص Dockerfile ومحللين داخليين لمسارات الطلب إلى النقطة الحساسة وتغليف npm وPyPI.
- **النتيجة تحتاج موضعًا يتحقق فعلًا** داخل اللقطة المثبتة. المرشح الذي لا يمكن الإشارة إلى دليله لا يُسجّل كنتيجة.
- **تغطية لا صمت.** الفحص الذي لم يعمل يُسجّل بسببه، فالتشغيل الجزئي يقول ذلك بدلًا من أن يبدو نظيفًا.
- **68 عملية API**، منها 31 معدّلة، و20 تقبل مفتاح تكرار، مع عميل TypeScript مولّد ومصفوفة صلاحيات تختبرها الاختبارات مسارًا بمسار.
- **ثلاث مراحل من الأربع مبنية.** منتج المراجعة، والمحرك، والأدلة خارج شجرة الكود مع تصدير SARIF، كلها موجودة. المرحلة الرابعة، دورة حياة النتيجة والإجراء، موصوفة وغير مبنية، وفصل التسليم يذكر حالة كل بند.
- **التقنيات:** Python وFastAPI وPostgreSQL وReact وSemgrep وOSV-Scanner وGitleaks وTrivy وDocker. الرخصة AGPL-3.0.

[المستودع](https://github.com/Ibrahim-Al-Jid/tracex) · [مخطط التصميم](https://github.com/Ibrahim-Al-Jid/tracex/tree/main/docs/blueprint) · [فصل التسليم والمراحل الأربع](https://github.com/Ibrahim-Al-Jid/tracex/blob/main/docs/blueprint/07-delivery.md)

## المشروع الرئيسي: بصيرة (Basira)

مشروع تخرجي. مساحة مراجعة أمنية متعددة الوكلاء لمشاريع الويب. تعطيها ملف ZIP لمستودع، أو HTML، أو HAR، أو مستند OpenAPI، أو حزمة إعدادات، أو تقرير ZAP محفوظ، وتتابع الوكلاء وهم يعملون، ثم تحصل على تقرير بالعربية أو الإنجليزية.

- **خمسة أدوار وكلاء على LangGraph.** منسّق يوجّه العمل، ثم التخطيط والتحليل والتحقق والتقرير، بفروع متوازية تندمج قبل التحقق.
- **114 فحصًا دفاعيًا** في كتالوج موثق. كل نتيجة معها دليل منقّح وسطر وخطورة وطريقة إصلاح.
- تصدير HTML (عربي أو إنجليزي) وJSON وPDF.
- **مساحة عمل لا فحص واحد:** مقارنة فحوص، وتعليقات، وحالات للنتائج، وحسابات محلية بالبريد وكلمة المرور.
- النموذج اختياري: تختار المزوّد والنموذج من الإعدادات، وإن تعطل المزوّد يكتمل الفحص بتحليل محلي.
- **مُختبر:** 617 اختبار باك إند ناجح و24 متخطّى على لينكس ببايثون 3.13، و11 اختبار واجهة، مُتحقَّق منها في 28 نوفمبر 2026 عند الكوميت `8d5319c`.

[المستودع](https://github.com/Ibrahim-Al-Jid/Basira) · [نسخة إنجليزية](https://github.com/Ibrahim-Al-Jid/Basira/blob/main/README.md)

## مشاريع مختارة

**منتجات**

- **Targo** (خاص): مساحة عمل للمبيعات الميدانية للمندوبين والمشرفين: تسجيل وجلسات، فروع وأهداف، كتالوج ومخزون بحركات قابلة للتتبع، حضور بالمواقع مع صور رفوف، تقييم أداء، وتقارير PDF وExcel بهوية الشركة. تطبيقا مندوب ومشرف للموبايل، وتطبيق ويب للمشرف، ولوحة مالك عربية على API واحد.
- [**Trendora Control Center**](https://github.com/Ibrahim-Al-Jid/Trendora-Control-Center): منصة تجارة إلكترونية متكاملة بـ 131 اختبارًا وتوثيق عربي وإنجليزي.
- نظام إدارة طلاب جامعي (خاص)، وسوق للحرف اليدوية San3a (خاص).

**موبايل وألعاب**

- [**مشوار (Mashwar)**](https://github.com/Ibrahim-Al-Jid/mashwar): لعبة توصيل أندرويد أوفلاين في القاهرة. تسوق موتوسيكل أو توك توك أو ميكروباص، وتاخد طلبات العملاء وتوصّلها بين الأحياء، والمترو كنظام، وساعة ومرور وأجرة وليل وطقس. مفيش سيرفر ولا حساب ولا نت، والـAPK لا يطلب أي صلاحيات. المراحل 1 إلى 6 مقفولة عند v0.6.0 ومجموعة الاختبارات 135 ملفًا تعمل بدون واجهة؛ والمراحل 7 إلى 10 للصوت والبداية والوصول والتليفون والإصدار. Godot 4.7.2 وGDScript.

**هندسة بيانات**

- [**nile-delta-flights**](https://github.com/Ibrahim-Al-Jid/nile-delta-flights): حركة الطائرات فوق القاهرة والدلتا. NiFi يسأل OpenSky Network كل خمس دقائق على نطاق إحداثيات ثابت، ويحتفظ بالطائرات في الجو وينشر رسالة JSON لكل طائرة إلى Kafka؛ وSpark Structured Streaming يقرأ الموضوع ويطبع كل خمس دقائق ولكل بلد منشأ عدد الطائرات ومتوسط الارتفاع والسرعة. استجابة OpenSky حقيقية محفوظة تشغّل عرضًا بلا إنترنت، و14 اختبارًا لقواعد الفلترة. NiFi وKafka وSpark.
- [**cairo-public-transport**](https://github.com/ZeinbAhmed21/cairo-public-transport): مشروع فريق: أي محطات مترو وقطار معلّق وأتوبيس في القاهرة الكبرى تستطيع السجلات المحفوظة إثباتها فعلًا، مع تدقيق كل مصدر وتسمية الفجوات، ولوحة Streamlit.

**وكلاء وذكاء اصطناعي**

- [**mcp-trace-guard**](https://github.com/Ibrahim-Al-Jid/mcp-trace-guard): كشف شذوذ في آثار استدعاء أدوات MCP، على ساندبوكس يشغّل سيرفرات MCP حقيقية، بمقارنة ثلاثة كواشف على سيرفرات لم ترها من قبل، منها حاكم يعمل بمعايير مكتوبة وبلا مفتاح API. آثار الهجمات صناعية والـREADME يقول ذلك.
- **ورشة (Warsha)** (خاص): محاكاة لشركة برمجيات موظفوها وكلاء ذكاء اصطناعي تخطط وتبني وتراجع وتختبر وتفتح Pull Request حقيقيًا، والصلاحيات والميزانيات وبوابة الدمج البشري مفروضة في الكود، والدمج قرار بشري.
- [**Data-Analysis-Agent**](https://github.com/Ibrahim-Al-Jid/Data-Analysis-Agent) و[**ReMindly-Agent**](https://github.com/Ibrahim-Al-Jid/ReMindly-Agent) و[**robot-delivery-dqn**](https://github.com/Ibrahim-Al-Jid/robot-delivery-dqn).

**بيانات وقواعد بيانات**

- [**Machine-Learning-Portfolio**](https://github.com/Ibrahim-Al-Jid/Machine-Learning-Portfolio): 10 مشاريع تعلم آلي من البداية للنهاية، كل نتيجة معها خط أساس.
- [**Information-Modeling-Portfolio**](https://github.com/Ibrahim-Al-Jid/Information-Modeling-Portfolio): 10 مشاريع تصميم قواعد بيانات، من قصة العميل إلى جداول مطبَّعة وقاعدة تعمل فعليًا.
- [**Catalog Doctor**](https://github.com/Ibrahim-Al-Jid/catalog-doctor) و[**Margin Radar**](https://github.com/Ibrahim-Al-Jid/margin-radar) و[**Bundle Builder**](https://github.com/Ibrahim-Al-Jid/bundle-builder): ثلاث أدوات تعمل على كتالوج Olist الحقيقي: تدقيق ما هو مكسور، وإيجاد بنود الطلب التي يتجاوز فيها الشحن السعر، واقتراح باكدجات اشتراها العملاء فعلًا معًا.
- [**power-bi-analytics-portfolio**](https://github.com/Ibrahim-Al-Jid/power-bi-analytics-portfolio) و[**oracle-university-database**](https://github.com/Ibrahim-Al-Jid/oracle-university-database) و[**company-database-design**](https://github.com/Ibrahim-Al-Jid/company-database-design).

**أمن وأنظمة:** [سجلات طلاب آمنة](https://github.com/Ibrahim-Al-Jid/hnu-secure-student-records-system) · [شبكة حرم جامعي](https://github.com/Ibrahim-Al-Jid/hnu-campus-network-packet-tracer) · [مسائل خوارزميات](https://github.com/Ibrahim-Al-Jid/algorithm-problems-python)

**عمل جماعي ومقررات:** [**rl-traffic-signal-control**](https://github.com/ZeinbAhmed21/rl-traffic-signal-control)، مشروع فريق في مقرر التعلم المعزز: أربعة تقاطعات في شبكة SUMO بحجم 2x2، وكيل PPO واحد لكل تقاطع بمعاملات مشتركة مع مقارنة DQN، وتفسير القرارات بأهمية التبديل والتدرجات التكاملية. والنتيجة مكتوبة بصدق: المكسب من أقصر دورة قانونية، ووحدة تحكم مكتوبة في ثلاثة أسطر تكرر الرقم نفسه، فالخلل في المتعلّم لا في البيئة. و[**newsgroups-text-classification**](https://github.com/Ibrahim-Al-Jid/newsgroups-text-classification): تصنيف نصي على 20 فئة بتقسيم زمني، بدقة 71.9% بصدق مقابل 86.2% لو سُمح للترويسات بتسريب الإجابة.

## بحث قيد التنفيذ

كل مشروع من هذه يوضّح حدوده في الـ README الخاص به، بما في ذلك ما هو محاكاة وما لم يُقس بعد.

- [**egycs-bench**](https://github.com/Ibrahim-Al-Jid/egycs-bench): معيار لتعرّف الكلام المصري المخلوط بالإنجليزية، بمقياس على مستوى المصطلح ومنصة تقييم لنماذج ASR مفتوحة. قيس على مجموعة تحكّم مصرية حقيقية حتى الآن، ومقاطع الكود-سويتشنج غير موجودة بعد.
- [**receipt-extract-ar**](https://github.com/Ibrahim-Al-Jid/receipt-extract-ar): استخراج حقول الفواتير العربية والإنجليزية بثقة معايَرة ومسار "امتنع واسأل". مسار الـCPU يعمل كاملًا على بيانات حقيقية.
- [**produce-grade-eg**](https://github.com/Ibrahim-Al-Jid/produce-grade-eg): تقييم جودة الخضار والفاكهة من صور الموبايل. اختُبرت المتانة على تدهور صناعي لصور عامة؛ صور الحقل الحقيقية وسلّم تقييم يراجعه خبير ما زالا ناقصين.
- [**factory-planner**](https://github.com/Ibrahim-Al-Jid/factory-planner): تخطيط إنتاج لمصانع صغيرة بأسلوب "توقّع ثم حسّن". محاكاة فقط حتى الآن، وأول نتيجة سلبية.

## التقنيات

Python · FastAPI · LangGraph · PostgreSQL · pgvector · Redis · Node.js · TypeScript · React · React Native / Expo · Godot · Kafka · Spark · NiFi · Docker · GitHub Actions · pytest · scikit-learn · PyTorch · Power BI

## كيف أعمل

- **المعمارية أولًا.** لكل مشروع مستند معماري حيّ وقرارات مكتوبة وخطة على مراحل.
- **القواعد في الكود لا في الـ prompt.** الصلاحيات والميزانيات وبوابات المراجعة يفرضها النظام.
- **التغطية قبل الادعاء النظيف.** الفحص الذي لم يعمل والمرحلة التي لم تُبنَ والاختبار الذي لم يُنفَّذ تُسمّى، ولا تُترك لتبدو مكتملة.
- **مُختبر ومُتحقَّق منه.** اختبارات وتشغيلات تكامل على قواعد بيانات حقيقية، والكوميت والأمر مكتوبان في الـ README.
- **صادق في النتائج.** البيانات الصناعية أو المحاكاة تُوسَم كذلك، والنتيجة الضعيفة تُذكر بجانب القوية، والقياس الناقص يُسمّى ولا يُملأ.
- **ثنائي اللغة.** توثيق وواجهات عربية وإنجليزية بدعم RTL صحيح.

## حاليًا

- أبني **TraceX**، أداة مراجعة أمنية تقوم على الأدلة، مع فريق.
- أبني **Targo**، مساحة عمل للمبيعات الميدانية للمندوبين والمشرفين.
- أبني **مشوار**، لعبة توصيل أوفلاين في القاهرة بـ Godot، مرحلة بعد مرحلة.
- أتعمق في تنسيق الوكلاء المتعددين والتقييم والذاكرة طويلة المدى للوكلاء.

---

**لنبني شيئًا ذكيًا.** [LinkedIn](https://www.linkedin.com/in/ibrahim-al-jid) · [البريد](mailto:ihamdy1552005@gmail.com) · [الموقع](https://ibrahim-al-jid.github.io)
