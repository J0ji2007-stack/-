<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نفخر بيها | ثانوية القاعدة الملك فهد الجوية</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Aref+Ruqaa:wght@400;700&family=Cairo:wght@400;600;700;800&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --navy-dark: #0A192F;
            --navy-card: #112240;
            --navy-light: #1D3557;
            --gold: #D4AF37;
            --gold-light: #F3E5AB;
            --gold-hover: #E5C158;
            --teal: #2A9D8F;
            --cream: #FAF8F5;
            --text-light: #F8FAFC;
            --text-muted: #CBD5E1;
            --transition: all 0.35s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Tajawal', 'Cairo', sans-serif;
            background-color: var(--navy-dark);
            color: var(--text-light);
            line-height: 1.7;
            overflow-x: hidden;
        }

        /* الزخارف الهندسية الإسلامية */
        .islamic-pattern {
            background-image: radial-gradient(rgba(212, 175, 55, 0.12) 1px, transparent 1px),
                              radial-gradient(rgba(212, 175, 55, 0.08) 1px, var(--navy-dark) 1px);
            background-size: 40px 40px;
            background-position: 0 0, 20px 20px;
        }

        /* شريط التنقل */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10, 25, 47, 0.92);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(212, 175, 55, 0.25);
            z-index: 1000;
            padding: 0.9rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo-brand {
            font-family: 'Aref Ruqaa', serif;
            font-size: 1.8rem;
            color: var(--gold);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .nav-links {
            display: flex;
            gap: 1.5rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
            transition: var(--transition);
            padding: 0.4rem 0.8rem;
            border-radius: 8px;
        }

        .nav-links a:hover {
            color: var(--gold);
            background: rgba(212, 175, 55, 0.1);
        }

        /* الواجهة الرئيسية */
        header.hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 7rem 5% 4rem;
            position: relative;
            background: linear-gradient(135deg, rgba(10, 25, 47, 0.95), rgba(17, 34, 64, 0.9)),
                        url('https://images.unsplash.com/photo-1584551246679-0daf3d275d0f?auto=format&fit=crop&w=1600&q=80') center/cover;
        }

        .school-badge {
            background: rgba(212, 175, 55, 0.15);
            border: 1px solid var(--gold);
            color: var(--gold-light);
            padding: 0.6rem 1.5rem;
            border-radius: 50px;
            font-size: 0.95rem;
            margin-bottom: 1.5rem;
            display: inline-block;
            animation: fadeInDown 0.8s ease;
        }

        .hero-title {
            font-family: 'Aref Ruqaa', serif;
            font-size: clamp(3.5rem, 8vw, 6rem);
            color: var(--gold);
            text-shadow: 0 4px 25px rgba(212, 175, 55, 0.35);
            margin-bottom: 1rem;
            line-height: 1.2;
        }

        .hero-subtitle {
            font-family: 'Amiri', serif;
            font-size: clamp(1.3rem, 2.8vw, 1.8rem);
            max-width: 780px;
            color: var(--text-light);
            margin-bottom: 1.5rem;
        }

        .supervision-banner {
            background: rgba(17, 34, 64, 0.85);
            border-right: 4px solid var(--gold);
            border-left: 4px solid var(--gold);
            padding: 0.9rem 2rem;
            border-radius: 12px;
            margin-bottom: 2.5rem;
            font-size: 1.05rem;
            color: var(--gold-light);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--gold), #B8860B);
            color: var(--navy-dark);
            padding: 1rem 2.5rem;
            border-radius: 50px;
            font-family: 'Cairo', sans-serif;
            font-weight: 800;
            font-size: 1.15rem;
            text-decoration: none;
            border: none;
            cursor: pointer;
            transition: var(--transition);
            box-shadow: 0 8px 25px rgba(212, 175, 55, 0.35);
            display: inline-flex;
            align-items: center;
            gap: 10px;
        }

        .btn-primary:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 30px rgba(212, 175, 55, 0.55);
            background: linear-gradient(135deg, var(--gold-hover), var(--gold));
        }

        /* الأقسام العامة */
        section {
            padding: 5.5rem 6%;
            max-width: 1300px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 3.5rem;
        }

        .section-header h2 {
            font-family: 'Cairo', sans-serif;
            font-size: 2.4rem;
            color: var(--gold);
            margin-bottom: 0.8rem;
            position: relative;
            display: inline-block;
        }

        .section-header h2::after {
            content: '';
            display: block;
            width: 60%;
            height: 3px;
            background: linear-gradient(90deg, transparent, var(--gold), transparent);
            margin: 0.5rem auto 0;
        }

        .section-header p {
            color: var(--text-muted);
            max-width: 700px;
            margin: 0 auto;
            font-size: 1.1rem;
        }

        /* أهداف البرنامج */
        .goals-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 1.8rem;
        }

        .goal-card {
            background: var(--navy-card);
            border: 1px solid rgba(212, 175, 55, 0.25);
            border-radius: 18px;
            padding: 2rem;
            text-align: center;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .goal-card:hover {
            transform: translateY(-8px);
            border-color: var(--gold);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4);
        }

        .goal-icon {
            width: 68px;
            height: 68px;
            background: rgba(212, 175, 55, 0.12);
            color: var(--gold);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            margin: 0 auto 1.2rem;
            border: 1px solid rgba(212, 175, 55, 0.4);
        }

        .goal-card h3 {
            font-family: 'Cairo', sans-serif;
            color: var(--gold-light);
            font-size: 1.3rem;
            margin-bottom: 0.7rem;
        }

        /* محطات رحلة الضاد (قصص تفاعلية) */
        .stories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .story-card {
            background: var(--navy-card);
            border-radius: 18px;
            overflow: hidden;
            border: 1px solid rgba(255, 255, 255, 0.1);
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            flex-direction: column;
        }

        .story-card:hover {
            transform: translateY(-8px);
            border-color: var(--gold);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.45);
        }

        .story-img {
            height: 200px;
            width: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .story-card:hover .story-img {
            transform: scale(1.06);
        }

        .story-body {
            padding: 1.5rem;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .story-tag {
            background: rgba(42, 157, 143, 0.2);
            color: #4FD1C5;
            padding: 0.25rem 0.8rem;
            border-radius: 20px;
            font-size: 0.85rem;
            width: fit-content;
            margin-bottom: 0.8rem;
        }

        .story-body h3 {
            font-family: 'Cairo', sans-serif;
            color: var(--gold);
            margin-bottom: 0.6rem;
            font-size: 1.35rem;
        }

        .read-more-btn {
            margin-top: 1.2rem;
            color: var(--gold-light);
            font-weight: 700;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        /* النافذة المنبثقة (Modal) */
        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(5, 12, 24, 0.85);
            backdrop-filter: blur(8px);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 2000;
            padding: 1.5rem;
        }

        .modal-overlay.active {
            display: flex;
            animation: fadeIn 0.3s ease;
        }

        .modal-box {
            background: var(--navy-card);
            border: 2px solid var(--gold);
            border-radius: 22px;
            max-width: 680px;
            width: 100%;
            max-height: 88vh;
            overflow-y: auto;
            padding: 2.2rem;
            position: relative;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.7);
        }

        .modal-close {
            position: absolute;
            top: 1.2rem;
            left: 1.2rem;
            background: rgba(212, 175, 55, 0.15);
            color: var(--gold);
            border: 1px solid var(--gold);
            width: 38px;
            height: 38px;
            border-radius: 50%;
            font-size: 1.3rem;
            cursor: pointer;
            transition: var(--transition);
        }

        .modal-close:hover {
            background: var(--gold);
            color: var(--navy-dark);
        }

        .modal-box h3 {
            font-family: 'Cairo', sans-serif;
            color: var(--gold);
            font-size: 1.8rem;
            margin-bottom: 1rem;
        }

        .modal-quote {
            background: rgba(212, 175, 55, 0.1);
            border-right: 4px solid var(--gold);
            padding: 1rem 1.3rem;
            border-radius: 10px;
            font-family: 'Amiri', serif;
            font-size: 1.3rem;
            color: var(--gold-light);
            margin: 1.2rem 0;
        }

        /* الاختبار التفاعلي */
        .quiz-container {
            background: var(--navy-card);
            border: 1px solid rgba(212, 175, 55, 0.3);
            border-radius: 22px;
            padding: 2.5rem;
            max-width: 820px;
            margin: 0 auto;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.35);
        }

        .quiz-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            padding-bottom: 1rem;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .score-badge {
            background: rgba(212, 175, 55, 0.15);
            color: var(--gold);
            padding: 0.4rem 1.1rem;
            border-radius: 20px;
            font-weight: 700;
        }

        .question-text {
            font-family: 'Cairo', sans-serif;
            font-size: 1.4rem;
            margin-bottom: 1.5rem;
            color: var(--text-light);
        }

        .options-list {
            display: grid;
            gap: 1rem;
        }

        .option-btn {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.15);
            color: var(--text-light);
            padding: 1rem 1.4rem;
            border-radius: 12px;
            text-align: right;
            font-family: 'Tajawal', sans-serif;
            font-size: 1.1rem;
            cursor: pointer;
            transition: var(--transition);
        }

        .option-btn:hover:not(:disabled) {
            background: rgba(212, 175, 55, 0.15);
            border-color: var(--gold);
        }

        .option-btn.correct {
            background: rgba(42, 157, 143, 0.3);
            border-color: #2A9D8F;
            color: #A7F3D0;
        }

        .option-btn.wrong {
            background: rgba(230, 57, 70, 0.25);
            border-color: #E63946;
            color: #FECACA;
        }

        .quiz-feedback {
            margin-top: 1.3rem;
            padding: 1rem;
            border-radius: 10px;
            display: none;
            font-size: 1.05rem;
        }

        /* جدار المشاركات */
        .wall-layout {
            display: grid;
            grid-template-columns: 1fr 1.4fr;
            gap: 2.5rem;
            align-items: start;
        }

        .wall-form {
            background: var(--navy-card);
            padding: 2rem;
            border-radius: 18px;
            border: 1px solid rgba(212, 175, 55, 0.25);
        }

        .form-group {
            margin-bottom: 1.2rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--gold-light);
            font-weight: 600;
        }

        .form-control {
            width: 100%;
            padding: 0.85rem 1rem;
            border-radius: 10px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            background: rgba(10, 25, 47, 0.8);
            color: var(--text-light);
            font-family: 'Tajawal', sans-serif;
            font-size: 1rem;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--gold);
        }

        .posts-container {
            display: grid;
            gap: 1.2rem;
            max-height: 480px;
            overflow-y: auto;
            padding-left: 0.5rem;
        }

        .post-item {
            background: var(--navy-card);
            border-right: 4px solid var(--gold);
            padding: 1.3rem;
            border-radius: 14px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .post-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 0.6rem;
            color: var(--gold);
            font-weight: 700;
        }

        .like-btn {
            background: rgba(212, 175, 55, 0.12);
            border: 1px solid rgba(212, 175, 55, 0.3);
            color: var(--gold-light);
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            cursor: pointer;
            font-family: 'Tajawal', sans-serif;
            transition: var(--transition);
        }

        .like-btn:hover {
            background: var(--gold);
            color: var(--navy-dark);
        }

        /* الشهادة الإلكترونية */
        .cert-wrapper {
            max-width: 880px;
            margin: 0 auto;
        }

        .cert-controls {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            justify-content: center;
            margin-bottom: 2.5rem;
        }

        .cert-controls input {
            max-width: 340px;
        }

        .certificate-box {
            background: linear-gradient(135deg, #FFFDF9 0%, #F7F1E3 100%);
            color: #1A202C;
            padding: 3.5rem 2.5rem;
            border-radius: 16px;
            border: 12px double #B8860B;
            outline: 3px solid #0A192F;
            outline-offset: -20px;
            text-align: center;
            position: relative;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
        }

        .cert-header-school {
            font-family: 'Cairo', sans-serif;
            font-weight: 800;
            color: #0A192F;
            font-size: 1.2rem;
            margin-bottom: 0.4rem;
        }

        .cert-badge-title {
            font-family: 'Aref Ruqaa', serif;
            font-size: 3rem;
            color: #B8860B;
            margin: 0.5rem 0;
        }

        .cert-recipient {
            font-family: 'Amiri', serif;
            font-size: 2.4rem;
            font-weight: 700;
            color: #0A192F;
            border-bottom: 2px dashed #B8860B;
            display: inline-block;
            padding: 0.2rem 2.5rem;
            margin: 1rem 0;
        }

        .cert-body-text {
            font-family: 'Amiri', serif;
            font-size: 1.35rem;
            max-width: 650px;
            margin: 0 auto 2rem;
            color: #2D3748;
            line-height: 1.8;
        }

        .cert-signatures {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 1.5rem;
            margin-top: 2rem;
            padding-top: 1.2rem;
            border-top: 1px solid rgba(184, 134, 11, 0.35);
            font-family: 'Cairo', sans-serif;
        }

        .sig-block strong {
            display: block;
            color: #0A192F;
            font-size: 1.05rem;
        }

        .sig-block span {
            color: #744210;
            font-weight: 700;
            font-size: 1.1rem;
        }

        /* التذييل */
        footer {
            background: #06101F;
            border-top: 1px solid rgba(212, 175, 55, 0.25);
            text-align: center;
            padding: 3rem 5%;
            margin-top: 4rem;
        }

        .footer-school {
            font-family: 'Cairo', sans-serif;
            font-size: 1.3rem;
            color: var(--gold);
            margin-bottom: 0.6rem;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* تنسيق الطباعة للشهادة */
        @media print {
            body * { visibility: hidden; }
            #certificate-print-area, #certificate-print-area * { visibility: visible; }
            #certificate-print-area {
                position: fixed;
                inset: 0;
                width: 100%;
                height: auto;
                box-shadow: none;
            }
        }

        @media (max-width: 850px) {
            .nav-links { display: none; }
            .wall-layout { grid-template-columns: 1fr; }
            .certificate-box { padding: 2rem 1.2rem; }
        }
    </style>
</head>
<body class="islamic-pattern">

    <!-- شريط التنقل -->
    <nav>
        <a href="#home" class="logo-brand">✨ نفخر بيها</a>
        <ul class="nav-links">
            <li><a href="#goals">أهداف البرنامج</a></li>
            <li><a href="#stories">محطات الضاد</a></li>
            <li><a href="#quiz">تحدي الفرسان</a></li>
            <li><a href="#wall">جدار الفخر</a></li>
            <li><a href="#certificate">الشهادة الإلكترونية</a></li>
        </ul>
    </nav>

    <!-- الواجهة الرئيسية -->
    <header class="hero" id="home">
        <div class="school-badge">🏫 ثانوية القاعدة الملك فهد الجوية</div>
        <h1 class="hero-title">نفخر بيها</h1>
        <p class="hero-subtitle">
            رحلةٌ تفاعليةٌ ماتعة في رحاب لغة القرآن الكريم؛ نستكشف فيها أصالة الجذور، وجمال البيان، وروعة الخط العربي، لنعتز بهويتنا ونصنع مستقبلنا بلغتنا الخالدة.
        </p>
        <div class="supervision-banner">
            بإشراف المعلمة القديرة: <strong>أ. نوف محمد البيالي</strong> &nbsp;|&nbsp; ومديرة المدرسة: <strong>أ. منى عبدالله الثبيتي</strong>
        </div>
        <a href="#goals" class="btn-primary">ابدئي الرحلة المعرفية <span>←</span></a>
    </header>

    <!-- قسم أهداف البرنامج -->
    <section id="goals">
        <div class="section-header">
            <h2>أهداف برنامج «نفخر بيها»</h2>
            <p>مبادرة تعليمية تفاعلية في ثانوية القاعدة الملك فهد الجوية بإشراف أ. نوف محمد البيالي، ومديرة المدرسة أ. منى عبدالله الثبيتي</p>
        </div>
        <div class="goals-grid">
            <div class="goal-card">
                <div class="goal-icon">📜</div>
                <h3>التعرّف على تاريخ اللغة العربية</h3>
                <p>استكشاف الجذور التاريخية العريقة للغة الضاد، وتطورها عبر العصور، ومكانتها الحضارية والعلمية بين لغات العالم.</p>
            </div>
            <div class="goal-card">
                <div class="goal-icon">🎯</div>
                <h3>أنشطة وتحديات تفاعلية ممتعة</h3>
                <p>توظيف الألعاب اللغوية والاختبارات الذكية لتعزيز مهارات الفهم والبلاغة والإملاء بأسلوب مشوق ومبتكر.</p>
            </div>
            <div class="goal-card">
                <div class="goal-icon">🖋️</div>
                <h3>التعبير عن حب اللغة والمشاركة</h3>
                <p>إتاحة مساحة حرة للطالبات للتعبير عن اعتزازهن بلغتهن الأم عبر الكتابات الإبداعية والخواطر الأدبية.</p>
            </div>
            <div class="goal-card">
                <div class="goal-icon">🏆</div>
                <h3>تشجيع المشاركات والاحتفاء بالإنجازات</h3>
                <p>توثيق إبداعات الطالبات وتكريمهن بشهادات إنجاز إلكترونية فورية تعزز روح المبادرة والانتماء اللغوي.</p>
            </div>
        </div>
    </section>

    <!-- قسم القصص والمحطات التفاعلية -->
    <section id="stories">
        <div class="section-header">
            <h2>محطات في رحاب الضاد</h2>
            <p>اضغطي على أي بطاقة لاكتشاف أسرار اللغة العربية وقصصها الخالدة</p>
        </div>
        <div class="stories-grid">
            <div class="story-card" onclick="openStory(0)">
                <img src="https://images.unsplash.com/photo-1585829365295-ab7cd400c167?auto=format&fit=crop&w=800&q=80" alt="لغة الضاد" class="story-img">
                <div class="story-body">
                    <div>
                        <span class="story-tag">أصالة وتفرد</span>
                        <h3>لماذا سُمّيت بلغة الضاد؟</h3>
                        <p>سرّ الحرف الفريد الذي ميز اللسان العربي عن سائر ألسنة البشر عبر التاريخ.</p>
                    </div>
                    <span class="read-more-btn">اكتشفي القصة ←</span>
                </div>
            </div>

            <div class="story-card" onclick="openStory(1)">
                <img src="https://images.unsplash.com/photo-1579783902614-a3fb3927b6a5?auto=format&fit=crop&w=800&q=80" alt="الخط العربي" class="story-img">
                <div class="story-body">
                    <div>
                        <span class="story-tag">فنون بصرية</span>
                        <h3>سحر الخط العربي وهندسته</h3>
                        <p>كيف تحولت الحروف العربية إلى لوحات فنية خالدة تزيّن القباب والمخطوطات.</p>
                    </div>
                    <span class="read-more-btn">اكتشفي القصة ←</span>
                </div>
            </div>

            <div class="story-card" onclick="openStory(2)">
                <img src="https://images.unsplash.com/photo-1532012197267-da84d127e765?auto=format&fit=crop&w=800&q=80" alt="العلوم والترجمة" class="story-img">
                <div class="story-body">
                    <div>
                        <span class="story-tag">حضارة وعلم</span>
                        <h3>العربية لغة العلوم والابتكار</h3>
                        <p>حين كانت المكتبات العربية منارةً للطب والفلك والرياضيات، ومصدرًا لمصطلحات العالم.</p>
                    </div>
                    <span class="read-more-btn">اكتشفي القصة ←</span>
                </div>
            </div>
        </div>
    </section>

    <!-- قسم الألعاب والاختبارات التفاعلية -->
    <section id="quiz">
        <div class="section-header">
            <h2>تحدي فرسان الضاد</h2>
            <p>اختبري حصيلتك اللغوية والأدبية واجمعي النقاط</p>
        </div>
        <div class="quiz-container" id="quiz-box">
            <div class="quiz-header">
                <span id="question-counter">السؤال 1 من 5</span>
                <span class="score-badge">النقاط: <span id="score-val">0</span></span>
            </div>
            <div class="question-text" id="question-text">جاري تحميل السؤال...</div>
            <div class="options-list" id="options-list"></div>
            <div class="quiz-feedback" id="quiz-feedback"></div>
            <div style="margin-top: 1.5rem; text-align: