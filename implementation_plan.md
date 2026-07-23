# خطة تقسيم مناقشة مشروع التخرج (5 أجزاء بالتفصيل الممل)

هذا المستند يحدد خطة تقسيم مشروع **نظام التحكم الذكي بإشارات المرور باستخدام الذكاء الاصطناعي (AI Smart Traffic Controller)** إلى 5 أقسام، مخصصة لـ 5 طلاب لمناقشة تخرجهم في الجامعة الهاشمية (قسم هندسة الحاسوب). 
سيتم إنشاء 5 ملفات منفصلة باللغة العربية مع المصطلحات التقنية بالإنجليزية، يحتوي كل منها على شرح تفصيلي ممل للأكواد، الخوارزميات، القوانين الرياضية، المشاكل والحلول، والأسئلة المتوقعة مع إجاباتها النموذجية.

---

## 👥 تقسيم الأدوار والمسؤوليات (The 5 Roles Division)

### 🧑‍🎓 الطالب الأول (Student 1): المقدمة، البنية العامة للمشروع، والمعايير الهندسية
*   **المواضيع:** مقدمة عن المشكلة، أهداف المشروع، المعايير والقيود (IEEE 830, MUTCD, NEMA TS-2)، مراجعة الحلول الحالية ومقارنتها بنظامنا (SCATS, SCOOT)، المخطط الهيكلي العام للمشروع (Overall Architecture)، وتحليل التكاليف والجدوى التجارية في الأردن.
*   **الملف المستهدف:** [Student_1_Introduction_Architecture.md](file:///c:/Users/JOJO/Downloads/p_2.2/Discussion_Preparation/Student_1_Introduction_Architecture.md)

### 🧑‍🎓 الطالب الثاني (Student 2): نظام الرؤية الحاسوبية ومعالجة الصور (Perception & Vision Engine)
*   **المواضيع:** تفاصيل الكشف عن المركبات باستخدام YOLOv8m ونموذج الطوارئ المخصص (`ambulance_best.pt`)، كود تحديد المسارات ورسم المضلعات يدويًا عبر OpenCV (`lane_config.py`)، كود الكشف وتصنيف المركبات وتحديد الإحداثيات (`detector.py`)، معالجة مشكلة وميض القراءات (YOLO flickering) عبر مصد التنعيم الزمني (10-Frame Temporal Smoothing Buffer).
*   **الملف المستهدف:** [Student_2_Perception_Vision.md](file:///c:/Users/JOJO/Downloads/p_2.2/Discussion_Preparation/Student_2_Perception_Vision.md)

### 🧑‍🎓 الطالب الثالث (Student 3): محرك القرارات وقوانين الأمان (Decision Engine & Heuristics)
*   **المواضيع:** تفاصيل كود محرك القرارات الآمنة (`brain_engine.py`)، هيكلية القواعد الهجينة (Hybrid Rules):
    1. نظام تخطي الطوارئ السيادي (Emergency Override).
    2. الوقت الأخضر المقفل ديناميكيًا (Dynamic Locked Green Time) بناءً على طول الطابور لضمان وقت حركة المركبات.
    3. آلية الاحتفاظ الذكي (Smart Hold) لمنع الانتقال للأصفر إذا كانت المسارات الأخرى فارغة.
    4. تخطي المسار الفارغ (Empty Lane Skip).
    5. آلية تخطي عدم التوازن (Imbalance Override) والحد الأقصى للزمن (Max Phase Timer - 60s).
*   **الملف المستهدف:** [Student_3_Decision_Engine_Rules.md](file:///c:/Users/JOJO/Downloads/p_2.2/Discussion_Preparation/Student_3_Decision_Engine_Rules.md)

### 🧑‍🎓 الطالب الرابع (Student 4): التعلم المعزز العميق (Deep Reinforcement Learning - DRL)
*   **المواضيع:** صياغة بيئة Gymnasium المخصصة (`traffic_env.py`)، فضاء المراقبة الموسع ذو الـ 14 بُعدًا (Observation Space)، فضاء الإجراءات الثنائي (Action Space: HOLD/SWITCH)، الدالة الرياضية المتقدمة لتشكيل المكافآت (Advanced Reward Shaping Equation - 8 مكونات)، خوارزمية PPO (Proximal Policy Optimization) والرياضيات خلفها (Clipped Objective Function)، عملية التدريب والتقارب (200,000 steps).
*   **الملف المستهدف:** [Student_4_Reinforcement_Learning.md](file:///c:/Users/JOJO/Downloads/p_2.2/Discussion_Preparation/Student_4_Reinforcement_Learning.md)

### 🧑‍🎓 الطالب الخامس (Student 5): المحاكاة المجهرية، سيناريوهات الفحص، لوحة التحكم، والنتائج
*   **المواضيع:** نظام المحاكاة SUMO وواجهة TraCI API، سيناريوهات الفحص الخمسة المصممة في (`master_scenario.rou.xml`) بما فيها الصدمات المرورية والاختناقات وسيارات الطوارئ، كود لوحة العرض OpenCV HUD (`hud.py`)، نتائج مقارنة النظام الذكي بالتقليدي (`compare_models.py`) بالأرقام الدقيقة (Waiting time: -28.97%, Time loss: -12.99%, Travel time: -10.17%)، التوصيات المستقبلية والـ MARL.
*   **الملف المستهدف:** [Student_5_Simulation_HUD_Results.md](file:///c:/Users/JOJO/Downloads/p_2.2/Discussion_Preparation/Student_5_Simulation_HUD_Results.md)

---

## 🛠️ خطة التحقق والإنشاء (Verification & Creation Plan)

1.  **إنشاء مجلد المخرجات:** سنقوم بإنشاء المجلد `Discussion_Preparation` في بيئة عمل المستخدم لتنظيم الملفات.
2.  **كتابة الملفات بالتفصيل:** سيحتوي كل ملف على:
    *   شرح القسم ونظريته العلمية.
    *   الأكواد البرمجية المرتبطة وموقعها وسطر بسطر (Line-by-line explanation للوظائف الأساسية).
    *   القوانين الرياضية والخوارزميات بصيغة LaTeX.
    *   المشاكل التي واجهت هذا القسم أثناء التطوير وكيف تم حلها.
    *   أبرز الأسئلة المتوقعة في المناقشة (من الدكاترة المناقشين) مع الإجابات العلمية النموذجية المقنعة.
3.  **المصطلحات الثنائية:** استخدام اللغة العربية للشرح لتسهيل الفهم والاستيعاب التام، مع كتابة المصطلحات التقنية بالإنجليزية لكي يستخدمها الطلاب أثناء الحديث الفعلي في المناقشة.

---

## 📅 خطة العمل الزمنية المقترحة
*   **المرحلة الأولى:** الموافقة على الخطة.
*   **المرحلة الثانية:** توليد الملفات الخمسة بالتتابع لضمان أعلى جودة وتجنب أي اختصار.
*   **المرحلة الثالثة:** التحقق من اكتمال وجودة جميع الملفات وتقديم دليل التشغيل النهائي.
