<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>بنك أسئلة INF-112 | Principles of Information Systems</title>
  <style>
    :root {
      --navy: #14223d;
      --navy-light: #1e3358;
      --teal: #0b7a7d;
      --teal-soft: #e6f3f4;
      --amber: #ee9b38;
      --amber-soft: #fdf2e3;
      --green: #169859;
      --green-soft: #e7f8ef;
      --red: #d94343;
      --red-soft: #fdeaea;
      --bg: #f4f7f9;
      --card: #ffffff;
      --text: #162238;
      --muted: #5a6a85;
      --border: #dce5ec;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, var(--navy) 0%, #10324a 100%);
      color: #fff;
      padding: 22px 16px;
      text-align: center;
      border-bottom: 4px solid var(--amber);
      box-shadow: 0 4px 14px rgba(20, 34, 61, 0.15);
    }

    header h1 {
      font-size: 1.55rem;
      margin-bottom: 6px;
    }

    header p {
      font-size: 0.95rem;
      color: #ffd399;
    }

    .container {
      max-width: 820px;
      margin: 24px auto;
      padding: 0 16px 40px;
    }

    .card {
      background: var(--card);
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 6px 20px rgba(20, 34, 61, 0.07);
      border: 1px solid var(--border);
      margin-bottom: 20px;
    }

    .setup-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
      margin: 18px 0 22px;
    }

    .field label {
      display: block;
      font-weight: 700;
      font-size: 0.9rem;
      margin-bottom: 6px;
      color: var(--navy);
    }

    .field select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1.5px solid var(--border);
      font-size: 0.95rem;
      background: #fff;
      color: var(--text);
      font-family: inherit;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      border: none;
      border-radius: 12px;
      padding: 12px 22px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.12s ease, opacity 0.15s ease, background 0.15s ease;
      font-family: inherit;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: var(--teal);
      color: #fff;
      width: 100%;
    }

    .btn-primary:hover {
      background: #096568;
    }

    .btn-amber {
      background: var(--amber);
      color: #14223d;
    }

    .btn-amber:hover {
      background: #e18d28;
    }

    .btn-outline {
      background: transparent;
      border: 1.5px solid var(--navy);
      color: var(--navy);
    }

    .btn-outline:hover {
      background: #edf2f7;
    }

    /* Quiz Top Bar */
    .quiz-topbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .badge {
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
    }

    .badge-lecture {
      background: var(--amber-soft);
      color: #9e5a08;
      border: 1px solid #f4cfa0;
    }

    .badge-type {
      background: var(--teal-soft);
      color: var(--teal);
    }

    .score-pill {
      display: flex;
      gap: 10px;
      font-weight: 700;
      font-size: 0.92rem;
    }

    .score-right {
      color: var(--green);
      background: var(--green-soft);
      padding: 4px 10px;
      border-radius: 8px;
    }

    .score-wrong {
      color: var(--red);
      background: var(--red-soft);
      padding: 4px 10px;
      border-radius: 8px;
    }

    .progress-wrap {
      width: 100%;
      height: 10px;
      background: #e4ebf1;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 20px;
    }

    .progress-bar {
      height: 100%;
      background: linear-gradient(90deg, var(--teal), var(--amber));
      width: 0%;
      transition: width 0.3s ease;
    }

    .question-box {
      direction: ltr;
      text-align: left;
      background: #f9fbfc;
      border-left: 5px solid var(--navy);
      padding: 18px;
      border-radius: 12px;
      margin-bottom: 18px;
    }

    .question-num {
      direction: rtl;
      text-align: right;
      font-size: 0.88rem;
      color: var(--muted);
      font-weight: 700;
      margin-bottom: 6px;
    }

    .question-text {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--navy);
    }

    /* T / F Buttons */
    .tf-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      direction: ltr;
    }

    .tf-btn {
      padding: 16px 12px;
      border-radius: 14px;
      border: 2px solid var(--border);
      background: #fff;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
      font-family: inherit;
      transition: all 0.15s ease;
    }

    .tf-btn:hover:not(:disabled) {
      border-color: var(--teal);
      background: var(--teal-soft);
    }

    .tf-circle {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.3rem;
      font-weight: 800;
      background: #eef3f7;
      color: var(--navy);
      border: 2px solid #cbd7e2;
    }

    .tf-label {
      font-weight: 700;
      font-size: 0.98rem;
      color: var(--text);
    }

    /* MCQ Options */
    .mcq-list {
      display: flex;
      flex-direction: column;
      gap: 11px;
      direction: ltr;
    }

    .mcq-btn {
      width: 100%;
      text-align: left;
      padding: 13px 15px;
      border-radius: 12px;
      border: 2px solid var(--border);
      background: #fff;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 13px;
      font-size: 1rem;
      color: var(--text);
      font-family: inherit;
      transition: all 0.15s ease;
    }

    .mcq-btn:hover:not(:disabled) {
      border-color: var(--teal);
      background: var(--teal-soft);
    }

    .opt-circle {
      min-width: 34px;
      height: 34px;
      border-radius: 50%;
      border: 2px solid #b8c6d4;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 0.92rem;
      color: var(--navy);
      background: #f5f8fa;
      transition: all 0.15s ease;
    }

    /* Correct / Wrong states */
    .is-correct {
      border-color: var(--green) !important;
      background: var(--green-soft) !important;
    }

    .is-correct .opt-circle,
    .is-correct .tf-circle {
      background: var(--green) !important;
      border-color: var(--green) !important;
      color: #fff !important;
      box-shadow: 0 0 0 4px rgba(22, 152, 89, 0.2);
    }

    .is-wrong {
      border-color: var(--red) !important;
      background: var(--red-soft) !important;
    }

    .is-wrong .opt-circle,
    .is-wrong .tf-circle {
      background: var(--red) !important;
      border-color: var(--red) !important;
      color: #fff !important;
    }

    .feedback {
      margin-top: 18px;
      padding: 15px 18px;
      border-radius: 12px;
      display: none;
      animation: fadeIn 0.2s ease;
    }

    .feedback.right {
      display: block;
      background: var(--green-soft);
      border: 1.5px solid var(--green);
      color: #0e6038;
    }

    .feedback.wrong {
      display: block;
      background: var(--red-soft);
      border: 1.5px solid var(--red);
      color: #8f2222;
    }

    .feedback-title {
      font-size: 1.1rem;
      font-weight: 800;
      margin-bottom: 5px;
    }

    .feedback-exp {
      font-size: 0.94rem;
      color: var(--text);
    }

    .quiz-actions {
      margin-top: 18px;
      display: flex;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    /* Results screen */
    .result-header {
      text-align: center;
      padding: 14px 0 20px;
    }

    .result-score {
      font-size: 2.6rem;
      font-weight: 900;
      color: var(--teal);
      margin: 8px 0;
    }

    .review-item {
      padding: 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      margin-bottom: 12px;
      background: #fafcfd;
    }

    .review-item.rev-wrong {
      border-right: 5px solid var(--red);
    }

    .review-item.rev-right {
      border-right: 5px solid var(--green);
    }

    .hidden {
      display: none !important;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @media (max-width: 540px) {
      .tf-grid { grid-template-columns: 1fr; }
      header h1 { font-size: 1.3rem; }
    }
  </style>
</head>
<body>

<header>
  <h1>اختبار مادة نظم المعلومات (INF-112)</h1>
  <p>بنك أسئلة شامل لجميع المحاضرات (CL 1 – CL 12) • صاح وخطأ (T / F) + ضع دائرة</p>
</header>

<div class="container">

  <!-- شاشة البداية والإعدادات -->
  <section id="setup-screen" class="card">
    <h2 style="color: var(--navy); margin-bottom: 6px;">إعداد جولة أسئلة جديدة</h2>
    <p style="color: var(--muted); font-size: 0.94rem;">
      في كل مرة بتبدأ فيها جولة، الموقع بختار ليك أسئلة مختلفة وعشوائية. جاوب وبوريك طوالي لو جوابك <strong>صاح</strong> أو <strong>غلط</strong>.
    </p>

    <div class="setup-grid">
      <div class="field">
        <label for="lecture-filter">المحاضرة:</label>
        <select id="lecture-filter">
          <option value="ALL">جميع المحاضرات (CL 1 – CL 12)</option>
          <option value="CL 1">CL 1: Introduction to the Course</option>
          <option value="CL 2">CL 2: Basic Concepts of IS</option>
          <option value="CL 3">CL 3: Components of IS</option>
          <option value="CL 4">CL 4: People, Technology & Processes</option>
          <option value="CL 5">CL 5: Types of Information Systems</option>
          <option value="CL 6">CL 6: DSS & Executive Support Systems</option>
          <option value="CL 7">CL 7: ERP and CRM Systems</option>
          <option value="CL 8">CL 8: IS Supporting Business Processes</option>
          <option value="CL 9">CL 9: IS Supporting Management & Decisions</option>
          <option value="CL 10">CL 10: Strategic Use of IS</option>
          <option value="CL 11">CL 11: Management Information System</option>
          <option value="CL 12">CL 12: IT, Data & Performance</option>
        </select>
      </div>

      <div class="field">
        <label for="type-filter">نوع الأسئلة:</label>
        <select id="type-filter">
          <option value="ALL">مختلط (صاح وخطأ + ضع دائرة)</option>
          <option value="TF">صاح وخطأ فقط (T / F)</option>
          <option value="MCQ">ضع دائرة حول الإجابة الصحيحة فقط</option>
        </select>
      </div>

      <div class="field">
        <label for="count-filter">عدد الأسئلة:</label>
        <select id="count-filter">
          <option value="10">10 أسئلة</option>
          <option value="15" selected>15 سؤالاً</option>
          <option value="20">20 سؤالاً</option>
          <option value="30">30 سؤالاً</option>
          <option value="999">كل الأسئلة المتاحة</option>
        </select>
      </div>
    </div>

    <button class="btn btn-primary" onclick="startQuiz()">ابدأ الاختبار الآن</button>
  </section>

  <!-- شاشة الأسئلة -->
  <section id="quiz-screen" class="card hidden">
    <div class="quiz-topbar">
      <div class="badges">
        <span id="q-lecture-badge" class="badge badge-lecture">CL 1</span>
        <span id="q-type-badge" class="badge badge-type">T / F</span>
      </div>
      <div class="score-pill">
        <span class="score-right">صاح: <span id="live-right">0</span></span>
        <span class="score-wrong">غلط: <span id="live-wrong">0</span></span>
      </div>
    </div>

    <div class="progress-wrap">
      <div id="progress-bar" class="progress-bar"></div>
    </div>

    <div id="q-counter" class="question-num">سؤال 1 من 15</div>
    <div class="question-box">
      <div id="q-text" class="question-text">Question text goes here</div>
    </div>

    <div id="answer-area"></div>

    <div id="feedback-box" class="feedback">
      <div id="feedback-title" class="feedback-title"></div>
      <div id="feedback-exp" class="feedback-exp"></div>
    </div>

    <div class="quiz-actions">
      <button class="btn btn-outline" onclick="backToSetup()">تغيير الإعدادات</button>
      <button id="next-btn" class="btn btn-amber hidden" onclick="nextQuestion()">السؤال التالي</button>
    </div>
  </section>

  <!-- شاشة النتيجة النهائية -->
  <section id="result-screen" class="card hidden">
    <div class="result-header">
      <h2 style="color: var(--navy);">نتيجتك النهائية</h2>
      <div id="final-score" class="result-score">0 / 15</div>
      <p id="final-msg" style="font-weight: 700; color: var(--muted);"></p>
      <div style="display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; margin-top: 18px;">
        <button class="btn btn-amber" onclick="startQuiz()">أسئلة جديدة مختلفة 🔄</button>
        <button class="btn btn-outline" onclick="backToSetup()">العودة للإعدادات</button>
      </div>
    </div>

    <hr style="border: none; border-top: 1px solid var(--border); margin: 18px 0;" />
    <h3 style="margin-bottom: 12px; color: var(--navy);">مراجعة إجاباتك:</h3>
    <div id="review-list"></div>
  </section>

</div>

<script>
  // بنك الأسئلة الشامل المستخرج بدقة من شرائح CL 1 إلى CL 12
  const QUESTION_BANK = [
    // ================= CL 1 =================
    {
      lecture: "CL 1",
      type: "TF",
      q: "In INF-112, SDL stands for Self-Directed Learning.",
      answer: true,
      exp: "صحيح: SDL تعني التعلم الذاتي (Self-Directed Learning) للقراءة والمراجعة الفردية."
    },
    {
      lecture: "CL 1",
      type: "MCQ",
      q: "How many main topics are covered in the INF-112 course roadmap?",
      options: ["6 main topics", "4 main topics", "8 main topics", "12 main topics"],
      answer: "6 main topics",
      exp: "المادة مقسمة لـ 6 مواضيع رئيسية: Basic IS، Business & management، IT/data/performance، Analysis & design، Security & ethics، Emerging trends."
    },
    {
      lecture: "CL 1",
      type: "TF",
      q: "The 2-week block for INF-112 consists of 24 class lectures, 9 assignments, 5 e-lectures, and 2 online revision sessions.",
      answer: true,
      exp: "صحيح: هذا هو توزيع الكورس في السلايد رقم 7 من CL 1."
    },

    // ================= CL 2 =================
    {
      lecture: "CL 2",
      type: "TF",
      q: "Data are raw facts without context, such as the numbers 85, 62, 71, 90.",
      answer: true,
      exp: "صحيح: البيانات (Data) هي حقائق خام بدون سياق أو معنى واضح لوحدها."
    },
    {
      lecture: "CL 2",
      type: "TF",
      q: "Information Technology (IT) and Information System (IS) mean exactly the same thing.",
      answer: false,
      exp: "خطأ: الـ IT هي الأدوات (الأجهزة والبرمجيات والشبكات)، أما الـ IS فيشمل الـ IT بالإضافة للأشخاص والإجراءات لخدمة أهداف المنظمة."
    },
    {
      lecture: "CL 2",
      type: "MCQ",
      q: "Which of the following is an example of KNOWLEDGE?",
      options: [
        "Students who attend all lectures score higher, so I will attend.",
        "The class average mark is 77.",
        "85, 62, 71, 90",
        "Total sales this week: 3,500,000 SDG"
      ],
      answer: "Students who attend all lectures score higher, so I will attend.",
      exp: "المعرفة (Knowledge) هي الفهم المكتسب من المعلومات والخبرة والذي يوجّه القرار والفعل."
    },
    {
      lecture: "CL 2",
      type: "MCQ",
      q: "What are the four parts of a system?",
      options: [
        "Input, Process, Output, Feedback",
        "Hardware, Software, Data, Networks",
        "Planning, Organising, Leading, Controlling",
        "TPS, MIS, DSS, ESS"
      ],
      answer: "Input, Process, Output, Feedback",
      exp: "أي نظام يتكون من 4 أجزاء: مدخلات (Input)، معالجة (Process)، مخرجات (Output)، وتغذية راجعة (Feedback)."
    },
    {
      lecture: "CL 2",
      type: "MCQ",
      q: "Which quality of good information means 'available when the decision must be made'?",
      options: ["Timely", "Relevant", "Complete", "Accessible"],
      answer: "Timely",
      exp: "Timely تعني أن المعلومة متوفرة في الوقت المناسب لاتخاذ القرار."
    },
    {
      lecture: "CL 2",
      type: "TF",
      q: "In a university registration system, 'course is full, so the student changes the choice' is an example of Feedback.",
      answer: true,
      exp: "صحيح: التغذية الراجعة (Feedback) هي فحص النتيجة واستخدامها لتعديل المدخلات أو العملية."
    },

    // ================= CL 3 =================
    {
      lecture: "CL 3",
      type: "TF",
      q: "An information system has six components: hardware, software, data, networks, people, and processes.",
      answer: true,
      exp: "صحيح: هذه هي المكونات الستة لنظام المعلومات."
    },
    {
      lecture: "CL 3",
      type: "TF",
      q: "Windows and Android are examples of application software.",
      answer: false,
      exp: "خطأ: Windows و Android أمثلة على برمجيات النظام (System software)، وليست برمجيات تطبيقية."
    },
    {
      lecture: "CL 3",
      type: "MCQ",
      q: "Which of the following is an example of UNSTRUCTURED data?",
      options: [
        "Emails, documents, photos, and videos",
        "Student records organised in tables",
        "Monthly salary tables",
        "Sales records in rows and columns"
      ],
      answer: "Emails, documents, photos, and videos",
      exp: "البيانات غير المهيكلة (Unstructured data) تشمل الإيميلات والمستندات والصور والفيديو."
    },
    {
      lecture: "CL 3",
      type: "MCQ",
      q: "Which hardware category includes the CPU and memory?",
      options: ["Processing", "Input", "Storage", "Output"],
      answer: "Processing",
      exp: "وحدة المعالجة المركزية (CPU) والذاكرة تقع ضمن أجهزة المعالجة (Processing)."
    },
    {
      lecture: "CL 3",
      type: "TF",
      q: "In an information system, if one component fails, the whole system can fail.",
      answer: true,
      exp: "صحيح: كل المكونات الستة يجب أن تعمل معاً وإلا سيفشل النظام."
    },

    // ================= CL 4 =================
    {
      lecture: "CL 4",
      type: "MCQ",
      q: "What are the three pillars of an information system?",
      options: [
        "People, Technology, and Processes",
        "Data, Information, and Knowledge",
        "Speed, Accuracy, and Cost",
        "ERP, CRM, and BI"
      ],
      answer: "People, Technology, and Processes",
      exp: "الركائز الثلاث لأي نظام معلومات هي: الأشخاص (People)، التقنية (Technology)، والعمليات (Processes)."
    },
    {
      lecture: "CL 4",
      type: "TF",
      q: "Technology alone can replace clear procedures and trained people in a business process.",
      answer: false,
      exp: "خطأ: التقنية تجعل العملية أسرع وأكثر دقة، لكنها لا تغني أبداً عن الإجراءات الواضحة والأشخاص المدربين."
    },
    {
      lecture: "CL 4",
      type: "MCQ",
      q: "Which components belong to the 'Technology' pillar?",
      options: [
        "Hardware, software, data, and networks",
        "End users and managers",
        "Steps and business rules",
        "Only computers and printers"
      ],
      answer: "Hardware, software, data, and networks",
      exp: "ركيزة التقنية تجمع 4 مكونات: الأجهزة والبرمجيات والبيانات والشبكات."
    },
    {
      lecture: "CL 4",
      type: "TF",
      q: "Customers and suppliers who use parts of an organisation's system are called External users.",
      answer: true,
      exp: "صحيح: المستخدمون الخارجيون (External users) هم العملاء والموردون الذين يتعاملون مع أجزاء من النظام."
    },
    {
      lecture: "CL 4",
      type: "TF",
      q: "A business process has a clear start and end, involves people and rules, and turns inputs into a result of value.",
      answer: true,
      exp: "صحيح: هذا هو تعريف وخصائص العملية التجارية (Business process)."
    },

    // ================= CL 5 =================
    {
      lecture: "CL 5",
      type: "TF",
      q: "Transaction Processing Systems (TPS) are mainly used by senior executives for long-term strategic planning.",
      answer: false,
      exp: "خطأ: نظام معالجة المعاملات (TPS) يستخدمه موظفو المستوى التشغيلي لتسجيل المعاملات اليومية."
    },
    {
      lecture: "CL 5",
      type: "MCQ",
      q: "A cashier scans items at a point of sale and prints a receipt. Which system is this?",
      options: ["TPS", "MIS", "DSS", "ESS"],
      answer: "TPS",
      exp: "نقطة البيع والصراف الآلي وتسجيل المقررات كلها أمثلة على نظام معالجة المعاملات (TPS)."
    },
    {
      lecture: "CL 5",
      type: "MCQ",
      q: "Which system summarises data from TPS into regular reports for middle managers?",
      options: ["MIS", "TPS", "DSS", "CRM"],
      answer: "MIS",
      exp: "نظام المعلومات الإدارية (MIS) يلخص بيانات الـ TPS في تقارير دورية للإدارة الوسطى."
    },
    {
      lecture: "CL 5",
      type: "TF",
      q: "Without TPS data, an MIS has no transaction data to build its summary reports.",
      answer: true,
      exp: "صحيح: الـ TPS يغذي بقية الأنظمة (مثل الـ MIS) بالبيانات اليومية."
    },
    {
      lecture: "CL 5",
      type: "MCQ",
      q: "What are the three levels of an organisation?",
      options: [
        "Operational, Management, and Strategic levels",
        "Input, Process, and Output levels",
        "Hardware, Software, and Network levels",
        "Sales, Finance, and HR levels"
      ],
      answer: "Operational, Management, and Strategic levels",
      exp: "تنقسم المنظمة إلى 3 مستويات: التشغيلي (Operational)، الإداري (Management)، والاستراتيجي (Strategic)."
    },

    // ================= CL 6 =================
    {
      lecture: "CL 6",
      type: "TF",
      q: "A Decision Support System (DSS) replaces the manager and makes the final decision automatically.",
      answer: false,
      exp: "خطأ: الـ DSS يدعم المدير ويساعده بتحليل الخيارات، لكن الحكم والقرار النهائي يبقى للإنسان."
    },
    {
      lecture: "CL 6",
      type: "MCQ",
      q: "What are the three parts of a Decision Support System (DSS)?",
      options: [
        "Database, Model base, and User interface",
        "Input, Output, and Feedback",
        "TPS, MIS, and ESS",
        "Planning, Leading, and Controlling"
      ],
      answer: "Database, Model base, and User interface",
      exp: "يتكون الـ DSS من 3 أجزاء: قاعدة بيانات، قاعدة نماذج (للحسابات وسيناريوهات ماذا لو)، وواجهة مستخدم."
    },
    {
      lecture: "CL 6",
      type: "MCQ",
      q: "A manager tests: 'What happens to profit if we raise prices by 10%?' Which system supports this?",
      options: ["DSS", "TPS", "MIS", "ERP"],
      answer: "DSS",
      exp: "تحليل أسئلة 'ماذا لو' (What-if) للمشكلات غير الروتينية هو دور نظام دعم القرار (DSS)."
    },
    {
      lecture: "CL 6",
      type: "TF",
      q: "An Executive Support System (ESS) gives senior executives a high-level view of the whole organisation through dashboards and trends.",
      answer: true,
      exp: "صحيح: نظام دعم الإدارة العليا (ESS) يوفر لوحات معلومات (Dashboards) ومؤشرات استراتيجية للإدارة العليا."
    },
    {
      lecture: "CL 6",
      type: "MCQ",
      q: "The university rector checks a dashboard of overall university indicators. Which system is this?",
      options: ["ESS", "TPS", "MIS", "DSS"],
      answer: "ESS",
      exp: "مدير الجامعة (Senior executive) يتابع مؤشرات استراتيجية شاملة عبر لوحة معلومات باستخدام الـ ESS."
    },
    {
      lecture: "CL 6",
      type: "TF",
      q: "An ESS uses both internal and external data and allows senior managers to drill down to the details when needed.",
      answer: true,
      exp: "صحيح: يجمع الـ ESS بين البيانات الداخلية والخارجية مع إمكانية التعمق في التفاصيل (Drill down)."
    },

    // ================= CL 7 =================
    {
      lecture: "CL 7",
      type: "TF",
      q: "An ERP system connects the main functions of an organisation using one shared database.",
      answer: true,
      exp: "صحيح: نظام تخطيط موارد المؤسسة (ERP) يربط الإدارات بقاعدة بيانات واحدة مشتركة فيرى الجميع نفس البيانات."
    },
    {
      lecture: "CL 7",
      type: "MCQ",
      q: "Which problem occurs when Sales, Stores, and Finance each keep their own separate files?",
      options: [
        "Duplicate data, conflicting data, and slow decisions",
        "Too much real-time integration",
        "Automatic customer loyalty",
        "Lower implementation cost"
      ],
      answer: "Duplicate data, conflicting data, and slow decisions",
      exp: "الأنظمة المنفصلة تسبب تكرار البيانات (Duplicate)، وتعارضها (Conflicting)، وبطء القرارات."
    },
    {
      lecture: "CL 7",
      type: "MCQ",
      q: "Which system keeps one profile for each customer and tracks all calls, orders, and complaints?",
      options: ["CRM", "ERP", "TPS", "MIS"],
      answer: "CRM",
      exp: "نظام إدارة علاقات العملاء (CRM) يحتفظ بملف واحد لكل عميل لمتابعة طلباته ومكالماته وشكاواه وتحسين ولائه."
    },
    {
      lecture: "CL 7",
      type: "TF",
      q: "The main focus of ERP is internal operations and efficiency, whereas CRM focuses on the customer and loyalty.",
      answer: true,
      exp: "صحيح: ERP يركز على كفاءة العمليات الداخلية، بينما CRM يركز على العميل والعلاقة معه."
    },
    {
      lecture: "CL 7",
      type: "MCQ",
      q: "Which of the following is a CHALLENGE of implementing ERP and CRM systems?",
      options: [
        "High cost, staff training needed, and resistance to change",
        "Duplicate data across departments",
        "Manual combining of reports",
        "Conflicting stock numbers"
      ],
      answer: "High cost, staff training needed, and resistance to change",
      exp: "التحديات تشمل: التكلفة العالية، الحاجة لتدريب الموظفين، مقاومة التغيير، وطول مدة التطبيق."
    },

    // ================= CL 8 =================
    {
      lecture: "CL 8",
      type: "MCQ",
      q: "What is the correct sequence of the 'order-to-cash' business process?",
      options: [
        "Customer orders → Stock checked → Goods shipped → Invoice sent → Payment received",
        "Invoice sent → Stock checked → Customer orders → Goods shipped → Payment received",
        "Stock checked → Payment received → Customer orders → Goods shipped → Invoice sent",
        "Goods shipped → Customer orders → Invoice sent → Stock checked → Payment received"
      ],
      answer: "Customer orders → Stock checked → Goods shipped → Invoice sent → Payment received",
      exp: "دورة الطلب إلى التحصيل تبدأ بطلب العميل، ثم فحص المخزون، شحن البضاعة، إرسال الفاتورة، وأخيراً استلام الدفع."
    },
    {
      lecture: "CL 8",
      type: "TF",
      q: "Process 'Integration' means software performs repeated steps by itself, while 'Automation' means systems share data.",
      answer: false,
      exp: "خطأ (العكس): الأتمتة (Automation) هي تنفيذ البرنامج للخطوات المتكررة آلياً، والتكامل (Integration) هو تشارك النظم للبيانات دون إعادة إدخال."
    },
    {
      lecture: "CL 8",
      type: "MCQ",
      q: "When old process steps no longer fit and we rethink the process from scratch, this is called:",
      options: ["Redesign", "Automation", "Integration", "Replication"],
      answer: "Redesign",
      exp: "إعادة التصميم (Redesign) تعني إعادة التفكير في العملية من الأساس عندما تصبح الخطوات القديمة غير مناسبة."
    },
    {
      lecture: "CL 8",
      type: "MCQ",
      q: "How does an IS improve a business process?",
      options: [
        "Speed, Accuracy, Cost, and Control",
        "Paperwork, Manual copying, and Delays",
        "Duplicate entry and Higher error rates",
        "Replacing all managers"
      ],
      answer: "Speed, Accuracy, Cost, and Control",
      exp: "تحسّن نظم المعلومات العمليات من 4 جهات: السرعة، الدقة، خفض التكلفة، والرقابة (Control)."
    },
    {
      lecture: "CL 8",
      type: "TF",
      q: "Core business processes of an organisation include Sales & marketing, Purchasing, Operations, Finance, HR, and Customer service.",
      answer: true,
      exp: "صحيح: هذه هي العمليات الأساسية الست المذكورة في المحاضرة الثامنة."
    },

    // ================= CL 9 =================
    {
      lecture: "CL 9",
      type: "MCQ",
      q: "What are the four functions of management?",
      options: [
        "Planning, Organising, Leading, and Controlling",
        "Intelligence, Design, Choice, and Implementation",
        "Input, Process, Output, and Feedback",
        "Cost, Differentiation, Focus, and Value"
      ],
      answer: "Planning, Organising, Leading, and Controlling",
      exp: "وظائف الإدارة الأربع هي: التخطيط، التنظيم، القيادة، والرقابة."
    },
    {
      lecture: "CL 9",
      type: "TF",
      q: "Giving everyone in the organisation (operational, middle, and senior managers) the exact same report is the best practice.",
      answer: false,
      exp: "خطأ: كل مستوى إداري يحتاج نوعاً مختلفاً من المعلومات (التشغيلي يحتاج تفاصيل آنية، الأوسط ملخصات، والأعلى توقعات وبيانات خارجية)."
    },
    {
      lecture: "CL 9",
      type: "MCQ",
      q: "According to Henry Mintzberg, which group of managerial roles includes 'allocate resources, solve problems, and negotiate'?",
      options: ["Decisional roles", "Interpersonal roles", "Informational roles", "Operational roles"],
      answer: "Decisional roles",
      exp: "الأدوار القرارية (Decisional roles) تشمل تخصيص الموارد وحل المشكلات والتفاوض."
    },
    {
      lecture: "CL 9",
      type: "MCQ",
      q: "In the 4-stage decision cycle, what is the role of an IS in the 'Choice' stage?",
      options: [
        "What-if tests help compare options",
        "Dashboards and alerts show the problem",
        "Models and analysis generate options",
        "Workflow and tracking follow the action"
      ],
      answer: "What-if tests help compare options",
      exp: "في مرحلة الاختيار (Choice) تساعد اختبارات 'ماذا لو' في مقارنة الخيارات، بينما Intelligence تظهر المشكلة، وDesign تولّد الخيارات، وImplementation تتابع التنفيذ."
    },
    {
      lecture: "CL 9",
      type: "TF",
      q: "In data-driven decision-making, data shows what happened, while human experience explains why and judges the risks.",
      answer: true,
      exp: "صحيح: الخبرة والبيانات يكملان بعضهما البعض."
    },
    {
      lecture: "CL 9",
      type: "MCQ",
      q: "Which tools collect, analyse, and present business data in dashboards and reports to show patterns and trends quickly?",
      options: ["Business Intelligence (BI)", "Transaction Processing (TPS)", "System Software", "Inbound Logistics"],
      answer: "Business Intelligence (BI)",
      exp: "ذكاء الأعمال (BI) يجمع البيانات ويحللها ويعرضها في لوحات معلومات وتقارير لاكتشاف الأنماط والاتجاهات بسرعة."
    },

    // ================= CL 10 =================
    {
      lecture: "CL 10",
      type: "TF",
      q: "Buying the same software as rivals is a lasting competitive advantage because competitors cannot copy it.",
      answer: false,
      exp: "خطأ: شراء نفس البرمجيات سهل التقليد، أما الميزة الدائمة فتأتي من البيانات الفريدة والموظفين المهرة وثقة العملاء والعمليات المصممة جيداً."
    },
    {
      lecture: "CL 10",
      type: "TF",
      q: "The IS plan must come from the business plan, not the other way round.",
      answer: true,
      exp: "صحيح: خطة نظم المعلومات يجب أن تخدم خطة العمل والاستراتيجية وليس العكس."
    },
    {
      lecture: "CL 10",
      type: "MCQ",
      q: "Which of the following is NOT one of Porter's five competitive forces?",
      options: [
        "Cost leadership",
        "Threat of new entrants",
        "Bargaining power of buyers",
        "Threat of substitutes"
      ],
      answer: "Cost leadership",
      exp: "قيادة التكلفة (Cost leadership) هي إحدى الاستراتيجيات العامة الثلاث (Generic strategies)، وليست من القوى الخمس لبورتر."
    },
    {
      lecture: "CL 10",
      type: "MCQ",
      q: "How does an IS support a 'Cost leadership' strategy?",
      options: [
        "Automated processes, ERP inventory control, and fewer errors",
        "Personalised service with CRM and unique mobile apps",
        "Analytics of a narrow niche market only",
        "Increasing product prices"
      ],
      answer: "Automated processes, ERP inventory control, and fewer errors",
      exp: "استراتيجية قيادة التكلفة يدعمها نظام المعلومات بالأتمتة وضبط المخزون وتقليل الأخطاء لخفض التكاليف."
    },
    {
      lecture: "CL 10",
      type: "MCQ",
      q: "Which of the following is a PRIMARY activity in Porter's value chain?",
      options: ["Inbound logistics", "Human resources", "Technology", "Procurement"],
      answer: "Inbound logistics",
      exp: "الأنشطة الأساسية في سلسلة القيمة هي: Inbound logistics, Operations, Outbound logistics, Marketing & sales, Service. أما الموارد البشرية والتقنية والمشتريات فهي أنشطة مساندة."
    },
    {
      lecture: "CL 10",
      type: "TF",
      q: "Saved customer profiles and reward points are examples of how an IS creates 'switching costs' so customers stay.",
      answer: true,
      exp: "صحيح: تكاليف التحول (Switching costs) تجعل تغيير العميل للشركة غير مريح فيبقى معها."
    },

    // ================= CL 11 =================
    {
      lecture: "CL 11",
      type: "MCQ",
      q: "Which MIS report shows ONLY results that fall outside the expected range?",
      options: ["Exception report", "Scheduled report", "On-demand report", "Drill-down report"],
      answer: "Exception report",
      exp: "تقرير الاستثناءات (Exception report) يعرض فقط النتائج الخارجة عن الحد المتوقع (Management by exception)."
    },
    {
      lecture: "CL 11",
      type: "MCQ",
      q: "Which MIS report opens the detailed breakdown behind a summary figure?",
      options: ["Drill-down report", "Scheduled report", "Exception report", "On-demand report"],
      answer: "Drill-down report",
      exp: "تقرير التعمق (Drill-down report) يفتح التفاصيل الكامنة وراء الرقم الإجمالي."
    },
    {
      lecture: "CL 11",
      type: "TF",
      q: "Scheduled reports are produced only when a manager suddenly asks for them.",
      answer: false,
      exp: "خطأ: التقارير المجدولة (Scheduled) تصدر بانتظام (يومياً أو أسبوعياً أو شهرياً)، أما التي تُنشأ عند طلب المدير فهي On-demand reports."
    },
    {
      lecture: "CL 11",
      type: "TF",
      q: "A limitation of an MIS is that it mainly handles structured internal data and cannot replace managers' judgement.",
      answer: true,
      exp: "صحيح: الـ MIS يعتمد غالباً على بيانات داخلية مهيكلة ولا يحل محل حكم وخبرة المدير."
    },
    {
      lecture: "CL 11",
      type: "MCQ",
      q: "In a university MIS, who typically uses the 'Exam results by course' report to monitor quality?",
      options: ["Dean", "Head of department", "Finance office", "Rector"],
      answer: "Dean",
      exp: "حسب جدول CL 11: رئيس القسم يستخدم ملخص الغياب، والعميد (Dean) يستخدم نتائج الامتحانات، والمالية تحصيل الرسوم، والمدير (Rector) أعداد القبول."
    },
    {
      lecture: "CL 11",
      type: "TF",
      q: "Having too many MIS reports can cause information overload so managers cannot find what really matters.",
      answer: true,
      exp: "صحيح: كثرة التقارير تسبب إغراقاً معلوماتياً (Information overload)، لذلك يجب مراجعة التقارير وحذف غير المستخدم منها."
    },

    // ================= CL 12 =================
    {
      lecture: "CL 12",
      type: "TF",
      q: "IT investment automatically improves organisational results by itself without changing processes or training staff.",
      answer: false,
      exp: "خطأ: تكنولوجيا المعلومات لا تحسن النتائج بمفردها؛ بل يجب أن تحسن العمليات والبيانات وتدعمها القيادة والتدريب."
    },
    {
      lecture: "CL 12",
      type: "MCQ",
      q: "What is the correct order of the performance chain?",
      options: [
        "IT investment → Better processes → Better decisions → Better results",
        "Better results → Better decisions → IT investment → Better processes",
        "Better processes → IT investment → Better results → Better decisions",
        "IT investment → Better results → Better processes → Better decisions"
      ],
      answer: "IT investment → Better processes → Better decisions → Better results",
      exp: "سلسلة الأداء: استثمار تقني ← عمليات أفضل ← قرارات أفضل ← نتائج أفضل."
    },
    {
      lecture: "CL 12",
      type: "MCQ",
      q: "Which data quality dimension means 'the same fact has the same value everywhere'?",
      options: ["Consistency", "Accuracy", "Timeliness", "Uniqueness"],
      answer: "Consistency",
      exp: "التناسق/الاتساق (Consistency) يعني أن نفس الحقيقة لها نفس القيمة في كل الأنظمة والتقارير."
    },
    {
      lecture: "CL 12",
      type: "MCQ",
      q: "A student has two separate files, resulting in two invoices. Which data problem is this?",
      options: ["Duplicate records", "Missing values", "Outdated values", "Wrong values"],
      answer: "Duplicate records",
      exp: "وجود ملفين لنفس الطالب يخل بالـ Uniqueness ويسمى تكرار السجلات (Duplicate records)."
    },
    {
      lecture: "CL 12",
      type: "TF",
      q: "The computing saying 'garbage in, garbage out' means a good software system can automatically repair poor data.",
      answer: false,
      exp: "خطأ: 'garbage in, garbage out' تعني أن البيانات الرديئة تنتج مخرجات رديئة حتى مع أفضل نظام."
    },
    {
      lecture: "CL 12",
      type: "MCQ",
      q: "A system costs 2,000,000 SDG and produces 3,600,000 SDG in savings over 3 years. What is the ROI?",
      options: ["80%", "180%", "60%", "45%"],
      answer: "80%",
      exp: "ROI = (benefit − cost) ÷ cost × 100% = (3,600,000 − 2,000,000) ÷ 2,000,000 × 100% = 80%."
    },
    {
      lecture: "CL 12",
      type: "MCQ",
      q: "Which of the following is a reason why IT benefits fail to appear automatically?",
      options: [
        "Poor alignment, poor data quality, and weak training/change management",
        "High data accuracy and user adoption",
        "Clear KPIs reviewed regularly",
        "Named owner for each data set"
      ],
      answer: "Poor alignment, poor data quality, and weak training/change management",
      exp: "تفشل فوائد التقنية عند ضعف المواءمة مع الأهداف، رداءة البيانات، أو ضعف التدريب وإدارة التغيير."
    },
    {
      lecture: "CL 12",
      type: "TF",
      q: "A Key Performance Indicator (KPI) should be clear, measurable, linked to a goal, and reviewed regularly.",
      answer: true,
      exp: "صحيح: مؤشر الأداء الرئيسي (KPI) قيمة قابلة للقياس مرتبطة بهدف مهم، وما لا يُقاس لا يمكن تحسينه."
    },
    {
      lecture: "CL 12",
      type: "MCQ",
      q: "Which data quality dimension checks that values follow the allowed format and rules?",
      options: ["Validity", "Completeness", "Timeliness", "Accuracy"],
      answer: "Validity",
      exp: "الصلاحية (Validity) تعني التزام البيانات بالصيغة والقواعد المسموح بها."
    }
  ];

  let quizQuestions = [];
  let currentIndex = 0;
  let rightCount = 0;
  let wrongCount = 0;
  let history = [];
  let answeredCurrent = false;

  function shuffle(array) {
    const arr = [...array];
    for (let i = arr.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [arr[i], arr[j]] = [arr[j], arr[i]];
    }
    return arr;
  }

  function startQuiz() {
    const lec = document.getElementById("lecture-filter").value;
    const type = document.getElementById("type-filter").value;
    const countVal = parseInt(document.getElementById("count-filter").value, 10);

    let pool = QUESTION_BANK.filter(item => {
      const matchLec = (lec === "ALL" || item.lecture === lec);
      const matchType = (type === "ALL" || item.type === type);
      return matchLec && matchType;
    });

    if (pool.length === 0) {
      alert("لا توجد أسئلة مطابقة لهذا الاختيار، جرب اختيار نوع 'مختلط'.");
      return;
    }

    pool = shuffle(pool);
    quizQuestions = pool.slice(0, Math.min(countVal, pool.length)).map(item => {
      if (item.type === "MCQ") {
        return { ...item, shuffledOptions: shuffle(item.options) };
      }
      return { ...item };
    });

    currentIndex = 0;
    rightCount = 0;
    wrongCount = 0;
    history = [];

    document.getElementById("live-right").textContent = "0";
    document.getElementById("live-wrong").textContent = "0";
    document.getElementById("setup-screen").classList.add("hidden");
    document.getElementById("result-screen").classList.add("hidden");
    document.getElementById("quiz-screen").classList.remove("hidden");

    renderQuestion();
  }

  function renderQuestion() {
    answeredCurrent = false;
    const qObj = quizQuestions[currentIndex];
    const total = quizQuestions.length;

    document.getElementById("q-lecture-badge").textContent = qObj.lecture;
    document.getElementById("q-type-badge").textContent =
      qObj.type === "TF" ? "صاح وخطأ (T / F)" : "ضع دائرة حول الإجابة الصحيحة";

    document.getElementById("q-counter").textContent = `السؤال ${currentIndex + 1} من ${total}`;
    document.getElementById("progress-bar").style.width = `${((currentIndex) / total) * 100}%`;
    document.getElementById("q-text").textContent = qObj.q;

    const fb = document.getElementById("feedback-box");
    fb.className = "feedback";
    document.getElementById("next-btn").classList.add("hidden");

    const area = document.getElementById("answer-area");
    area.innerHTML = "";

    if (qObj.type === "TF") {
      const grid = document.createElement("div");
      grid.className = "tf-grid";

      const trueBtn = document.createElement("button");
      trueBtn.className = "tf-btn";
      trueBtn.innerHTML = `<span class="tf-circle">T</span><span class="tf-label">True (صاح)</span>`;
      trueBtn.onclick = () => checkTF(true, trueBtn, falseBtn);

      const falseBtn = document.createElement("button");
      falseBtn.className = "tf-btn";
      falseBtn.innerHTML = `<span class="tf-circle">F</span><span class="tf-label">False (خطأ)</span>`;
      falseBtn.onclick = () => checkTF(false, falseBtn, trueBtn);

      grid.appendChild(trueBtn);
      grid.appendChild(falseBtn);
      area.appendChild(grid);
    } else {
      const list = document.createElement("div");
      list.className = "mcq-list";
      const letters = ["A", "B", "C", "D"];

      qObj.shuffledOptions.forEach((optText, idx) => {
        const btn = document.createElement("button");
        btn.className = "mcq-btn";
        btn.dataset.val = optText;
        btn.innerHTML = `<span class="opt-circle">${letters[idx]}</span><span>${optText}</span>`;
        btn.onclick = () => checkMCQ(optText, btn, list);
        list.appendChild(btn);
      });
      area.appendChild(list);
    }
  }

  function checkTF(chosenBool, clickedBtn, otherBtn) {
    if (answeredCurrent) return;
    answeredCurrent = true;

    const qObj = quizQuestions[currentIndex];
    const isCorrect = (chosenBool === qObj.answer);

    clickedBtn.disabled = true;
    otherBtn.disabled = true;

    if (isCorrect) {
      clickedBtn.classList.add("is-correct");
    } else {
      clickedBtn.classList.add("is-wrong");
      otherBtn.classList.add("is-correct");
    }

    recordAndShowFeedback(
      isCorrect,
      chosenBool ? "True (T)" : "False (F)",
      qObj.answer ? "True (T)" : "False (F)",
      qObj
    );
  }

  function checkMCQ(chosenOpt, clickedBtn, listEl) {
    if (answeredCurrent) return;
    answeredCurrent = true;

    const qObj = quizQuestions[currentIndex];
    const isCorrect = (chosenOpt === qObj.answer);

    const allBtns = listEl.querySelectorAll(".mcq-btn");
    allBtns.forEach(b => {
      b.disabled = true;
      if (b.dataset.val === qObj.answer) {
        b.classList.add("is-correct");
      }
    });

    if (!isCorrect) {
      clickedBtn.classList.add("is-wrong");
    }

    recordAndShowFeedback(isCorrect, chosenOpt, qObj.answer, qObj);
  }

  function recordAndShowFeedback(isCorrect, userAnsText, correctAnsText, qObj) {
    if (isCorrect) {
      rightCount++;
      document.getElementById("live-right").textContent = rightCount;
    } else {
      wrongCount++;
      document.getElementById("live-wrong").textContent = wrongCount;
    }

    history.push({
      q: qObj.q,
      lecture: qObj.lecture,
      isCorrect,
      userAnsText,
      correctAnsText,
      exp: qObj.exp
    });

    const fb = document.getElementById("feedback-box");
    const fbTitle = document.getElementById("feedback-title");
    const fbExp = document.getElementById("feedback-exp");

    if (isCorrect) {
      fb.className = "feedback right";
      fbTitle.textContent = "صاح! ✓ إجابة موفقة";
    } else {
      fb.className = "feedback wrong";
      fbTitle.textContent = `غلط! ✗ الإجابة الصحيحة هي: ${correctAnsText}`;
    }
    fbExp.textContent = qObj.exp;

    const nextBtn = document.getElementById("next-btn");
    nextBtn.textContent = (currentIndex + 1 === quizQuestions.length) ? "عرض النتيجة النهائية" : "السؤال التالي";
    nextBtn.classList.remove("hidden");

    document.getElementById("progress-bar").style.width =
      `${((currentIndex + 1) / quizQuestions.length) * 100}%`;
  }

  function nextQuestion() {
    currentIndex++;
    if (currentIndex < quizQuestions.length) {
      renderQuestion();
    } else {
      showResults();
    }
  }

  function showResults() {
    document.getElementById("quiz-screen").classList.add("hidden");
    document.getElementById("result-screen").classList.remove("hidden");

    const total = quizQuestions.length;
    const pct = Math.round((rightCount / total) * 100);
    document.getElementById("final-score").textContent = `${rightCount} / ${total} (${pct}%)`;

    let msg = "";
    if (pct >= 85) msg = "ممتاز جداً! مستعد تماماً للامتحان 💪";
    else if (pct >= 65) msg = "أداء جيد! راجع الأخطاء وجرب جولة بأسئلة جديدة 👍";
    else msg = "تحتاج شوية مراجعة للسلايدات، جرب جولة تانية 🔥";
    document.getElementById("final-msg").textContent = msg;

    const revList = document.getElementById("review-list");
    revList.innerHTML = "";
    history.forEach((h, i) => {
      const div = document.createElement("div");
      div.className = `review-item ${h.isCorrect ? "rev-right" : "rev-wrong"}`;
      div.innerHTML = `
        <div style="font-size:0.82rem; font-weight:700; color:var(--muted); margin-bottom:4px;">
          سؤال ${i + 1} • ${h.lecture} • ${h.isCorrect ? "<span style='color:var(--green)'>صاح ✓</span>" : "<span style='color:var(--red)'>غلط ✗</span>"}
        </div>
        <div dir="ltr" style="font-weight:700; margin-bottom:6px; text-align:left;">${h.q}</div>
        <div style="font-size:0.9rem;">
          إجابتك: <strong>${h.userAnsText}</strong>
          ${!h.isCorrect ? ` | الصاح: <strong style="color:var(--green)">${h.correctAnsText}</strong>` : ""}
        </div>
        <div style="font-size:0.86rem; color:var(--muted); margin-top:4px;">${h.exp}</div>
      `;
      revList.appendChild(div);
    });
  }

  function backToSetup() {
    document.getElementById("quiz-screen").classList.add("hidden");
    document.getElementById("result-screen").classList.add("hidden");
    document.getElementById("setup-screen").classList.remove("hidden");
  }
</script>
</body>
</html>
