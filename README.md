<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>فلسفه طیف‌های شخصیتی | مدثر آسکانی</title>

    <!-- Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;700;900&display=swap" rel="stylesheet" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />

    <style>
        /* ===== RESET & BASE ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --green-dark: #0f3b2a;
            --green-mid: #1a6b4a;
            --green-light: #4caf7a;
            --green-pale: #a8d5ba;
            --white: #ffffff;
            --cream: #f5f9f5;
            --glass-bg: rgba(255, 255, 255, 0.15);
            --glass-border: rgba(255, 255, 255, 0.25);
            --shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
            --radius: 24px;
            --transition: 0.6s cubic-bezier(0.23, 1, 0.32, 1);
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Vazirmatn', sans-serif;
            background: var(--cream);
            color: var(--green-dark);
            overflow-x: hidden;
            line-height: 1.8;
        }

        /* ===== THREE.JS CANVAS ===== */
        #three-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            z-index: 0;
            pointer-events: none;
        }

        /* ===== SCROLL CONTAINER ===== */
        .app {
            position: relative;
            z-index: 1;
        }

        /* ===== HEADER / NAV ===== */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 100;
            padding: 16px 40px;
            background: rgba(255, 255, 255, 0.6);
            backdrop-filter: blur(20px) saturate(1.4);
            border-bottom: 1px solid rgba(255, 255, 255, 0.3);
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: var(--transition);
        }

        .header.scrolled {
            background: rgba(15, 59, 42, 0.85);
            backdrop-filter: blur(24px) saturate(1.6);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
        }

        .header.scrolled .logo-text,
        .header.scrolled .nav-link {
            color: var(--white);
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
        }

        .logo-icon {
            width: 44px;
            height: 44px;
            background: linear-gradient(135deg, var(--green-light), var(--green-mid));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            color: white;
            box-shadow: 0 4px 16px rgba(76, 175, 122, 0.35);
        }

        .logo-text {
            font-size: 20px;
            font-weight: 900;
            color: var(--green-dark);
            letter-spacing: -0.5px;
            transition: var(--transition);
        }

        .logo-text span {
            color: var(--green-light);
        }

        .nav {
            display: flex;
            gap: 8px;
            align-items: center;
        }

        .nav-link {
            padding: 8px 18px;
            border-radius: 40px;
            font-size: 14px;
            font-weight: 600;
            color: var(--green-dark);
            text-decoration: none;
            transition: var(--transition);
            position: relative;
        }

        .nav-link:hover {
            background: rgba(76, 175, 122, 0.15);
            color: var(--green-mid);
        }

        .nav-link.active {
            background: var(--green-light);
            color: white;
            box-shadow: 0 4px 16px rgba(76, 175, 122, 0.3);
        }

        .nav-toggle {
            display: none;
            background: none;
            border: none;
            font-size: 28px;
            color: var(--green-dark);
            cursor: pointer;
            padding: 8px;
        }

        /* ===== HERO ===== */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 120px 40px 80px;
            position: relative;
        }

        .hero-content {
            max-width: 900px;
            position: relative;
        }

        .hero-badge {
            display: inline-block;
            padding: 8px 28px;
            background: rgba(76, 175, 122, 0.15);
            border: 1px solid rgba(76, 175, 122, 0.25);
            border-radius: 40px;
            font-size: 14px;
            font-weight: 700;
            color: var(--green-mid);
            letter-spacing: 2px;
            margin-bottom: 30px;
            backdrop-filter: blur(8px);
        }

        .hero h1 {
            font-size: clamp(44px, 8vw, 80px);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 20px;
            background: linear-gradient(135deg, var(--green-dark), var(--green-mid), var(--green-light));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero p {
            font-size: clamp(18px, 2vw, 24px);
            color: #4a5a4f;
            max-width: 700px;
            margin: 0 auto 40px;
            font-weight: 400;
            line-height: 1.9;
        }

        .hero-cta {
            display: inline-flex;
            align-items: center;
            gap: 14px;
            padding: 16px 44px;
            background: linear-gradient(135deg, var(--green-mid), var(--green-dark));
            color: white;
            border: none;
            border-radius: 60px;
            font-size: 18px;
            font-weight: 700;
            cursor: pointer;
            transition: var(--transition);
            box-shadow: 0 8px 32px rgba(26, 107, 74, 0.3);
            text-decoration: none;
        }

        .hero-cta:hover {
            transform: translateY(-4px) scale(1.02);
            box-shadow: 0 16px 48px rgba(26, 107, 74, 0.4);
        }

        .hero-stats {
            display: flex;
            justify-content: center;
            gap: 60px;
            margin-top: 60px;
            flex-wrap: wrap;
        }

        .hero-stat {
            text-align: center;
        }

        .hero-stat-number {
            font-size: 36px;
            font-weight: 900;
            color: var(--green-mid);
        }

        .hero-stat-label {
            font-size: 14px;
            color: #6a7a6f;
            font-weight: 400;
            margin-top: 4px;
        }

        /* ===== SECTION BASE ===== */
        .section {
            padding: 100px 40px;
            max-width: 1300px;
            margin: 0 auto;
            position: relative;
        }

        .section-header {
            text-align: center;
            margin-bottom: 70px;
        }

        .section-header h2 {
            font-size: clamp(32px, 4vw, 52px);
            font-weight: 900;
            margin-bottom: 16px;
            color: var(--green-dark);
        }

        .section-header p {
            font-size: 18px;
            color: #5a6a5f;
            max-width: 600px;
            margin: 0 auto;
        }

        .section-divider {
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, var(--green-light), var(--green-mid));
            border-radius: 4px;
            margin: 0 auto 20px;
        }

        /* ===== ARTICLE CARDS (grid) ===== */
        .articles-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
            gap: 32px;
        }

        .article-card {
            background: var(--glass-bg);
            backdrop-filter: blur(16px) saturate(1.4);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius);
            padding: 36px 32px;
            transition: var(--transition);
            cursor: pointer;
            position: relative;
            overflow: hidden;
            box-shadow: var(--shadow);
        }

        .article-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--green-light), var(--green-mid));
            opacity: 0;
            transition: var(--transition);
        }

        .article-card:hover {
            transform: translateY(-12px);
            box-shadow: 0 40px 70px -20px rgba(0, 0, 0, 0.2);
        }

        .article-card:hover::before {
            opacity: 1;
        }

        .article-card-icon {
            width: 56px;
            height: 56px;
            border-radius: 16px;
            background: linear-gradient(135deg, rgba(76, 175, 122, 0.15), rgba(26, 107, 74, 0.08));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            color: var(--green-mid);
            margin-bottom: 20px;
        }

        .article-card h3 {
            font-size: 22px;
            font-weight: 800;
            margin-bottom: 12px;
            color: var(--green-dark);
        }

        .article-card p {
            color: #5a6a5f;
            font-size: 15px;
            line-height: 1.8;
            margin-bottom: 20px;
        }

        .article-card .tag {
            display: inline-block;
            padding: 4px 16px;
            border-radius: 40px;
            background: rgba(76, 175, 122, 0.12);
            color: var(--green-mid);
            font-size: 12px;
            font-weight: 700;
        }

        /* ===== FULL ARTICLE VIEW ===== */
        .article-full {
            display: none;
            padding: 40px 0;
            animation: fadeUp 0.8s ease;
        }

        .article-full.active {
            display: block;
        }

        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .article-full .back-btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 10px 28px;
            background: rgba(15, 59, 42, 0.08);
            border: 1px solid rgba(15, 59, 42, 0.12);
            border-radius: 40px;
            font-size: 15px;
            font-weight: 600;
            color: var(--green-dark);
            cursor: pointer;
            transition: var(--transition);
            margin-bottom: 40px;
            font-family: inherit;
        }

        .article-full .back-btn:hover {
            background: rgba(15, 59, 42, 0.15);
            transform: translateX(-4px);
        }

        .article-full .article-title {
            font-size: clamp(32px, 4vw, 48px);
            font-weight: 900;
            margin-bottom: 24px;
            color: var(--green-dark);
            line-height: 1.2;
        }

        .article-full .article-meta {
            display: flex;
            gap: 24px;
            flex-wrap: wrap;
            margin-bottom: 40px;
            color: #6a7a6f;
            font-size: 15px;
        }

        .article-full .article-meta span {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .article-full .article-body {
            font-size: 17px;
            line-height: 2.1;
            color: #2a3a2f;
            max-width: 900px;
        }

        .article-full .article-body h3 {
            font-size: 26px;
            font-weight: 800;
            margin: 40px 0 16px;
            color: var(--green-dark);
        }

        .article-full .article-body h4 {
            font-size: 20px;
            font-weight: 700;
            margin: 30px 0 12px;
            color: var(--green-mid);
        }

        .article-full .article-body p {
            margin-bottom: 18px;
        }

        .article-full .article-body .highlight-box {
            background: linear-gradient(135deg, rgba(76, 175, 122, 0.08), rgba(26, 107, 74, 0.04));
            border-right: 4px solid var(--green-light);
            padding: 24px 32px;
            border-radius: 12px;
            margin: 28px 0;
            font-style: italic;
            font-size: 18px;
        }

        .article-full .article-body ul,
        .article-full .article-body ol {
            padding-right: 28px;
            margin: 16px 0;
        }

        .article-full .article-body li {
            margin-bottom: 8px;
        }

        .article-full .article-body .person-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 24px;
            margin: 30px 0;
        }

        .article-full .article-body .person-card {
            background: rgba(255, 255, 255, 0.5);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(255, 255, 255, 0.3);
            border-radius: 16px;
            padding: 24px;
            text-align: center;
            transition: var(--transition);
        }

        .article-full .article-body .person-card:hover {
            transform: scale(1.03);
            box-shadow: 0 12px 32px rgba(0, 0, 0, 0.06);
        }

        .article-full .article-body .person-card .avatar {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--green-pale), var(--green-light));
            margin: 0 auto 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            color: white;
            font-weight: 900;
        }

        .article-full .article-body .person-card h5 {
            font-size: 18px;
            font-weight: 800;
            color: var(--green-dark);
        }

        .article-full .article-body .person-card .sub {
            font-size: 13px;
            color: #6a7a6f;
        }

        /* ===== COMPARE TABLE ===== */
        .compare-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 32px;
            margin: 40px 0;
        }

        .compare-col {
            background: rgba(255, 255, 255, 0.5);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.3);
            border-radius: var(--radius);
            padding: 32px 28px;
            transition: var(--transition);
        }

        .compare-col:hover {
            transform: translateY(-4px);
            box-shadow: var(--shadow);
        }

        .compare-col h4 {
            font-size: 22px;
            font-weight: 800;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .compare-col ul {
            list-style: none;
            padding: 0;
        }

        .compare-col ul li {
            padding: 10px 0;
            border-bottom: 1px solid rgba(0, 0, 0, 0.04);
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 15px;
        }

        .compare-col ul li i {
            color: var(--green-light);
            width: 20px;
        }

        /* ===== TESTIMONIAL ===== */
        .quote-block {
            background: linear-gradient(135deg, rgba(76, 175, 122, 0.06), rgba(15, 59, 42, 0.04));
            border-radius: var(--radius);
            padding: 40px 48px;
            margin: 40px 0;
            border-right: 6px solid var(--green-light);
            font-size: 20px;
            font-weight: 400;
            line-height: 1.9;
            color: #1a3a2a;
        }

        .quote-block .author {
            display: block;
            margin-top: 16px;
            font-size: 16px;
            font-weight: 700;
            color: var(--green-mid);
        }

        /* ===== FOOTER ===== */
        .footer {
            background: var(--green-dark);
            color: rgba(255, 255, 255, 0.8);
            padding: 60px 40px 30px;
            text-align: center;
            margin-top: 40px;
            position: relative;
            overflow: hidden;
        }

        .footer::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--green-light), var(--green-pale), var(--green-light));
        }

        .footer .name {
            font-size: 28px;
            font-weight: 900;
            color: white;
            margin-bottom: 8px;
            letter-spacing: 2px;
        }

        .footer .name span {
            color: var(--green-light);
        }

        .footer .title-role {
            font-size: 16px;
            color: rgba(255, 255, 255, 0.5);
            margin-bottom: 24px;
        }

        .footer .socials {
            display: flex;
            justify-content: center;
            gap: 16px;
            margin-bottom: 30px;
        }

        .footer .socials a {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.06);
            border: 1px solid rgba(255, 255, 255, 0.08);
            display: flex;
            align-items: center;
            justify-content: center;
            color: rgba(255, 255, 255, 0.5);
            transition: var(--transition);
            text-decoration: none;
            font-size: 18px;
        }

        .footer .socials a:hover {
            background: var(--green-light);
            color: white;
            transform: translateY(-4px);
            border-color: var(--green-light);
        }

        .footer .copy {
            font-size: 14px;
            color: rgba(255, 255, 255, 0.3);
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            padding-top: 24px;
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 900px) {
            .header {
                padding: 12px 20px;
            }

            .nav {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: rgba(255, 255, 255, 0.95);
                backdrop-filter: blur(20px);
                flex-direction: column;
                padding: 20px;
                border-bottom: 1px solid rgba(0, 0, 0, 0.06);
                gap: 4px;
            }

            .nav.open {
                display: flex;
            }

            .nav-toggle {
                display: block;
            }

            .hero {
                padding: 100px 20px 60px;
            }

            .hero-stats {
                gap: 30px;
            }

            .section {
                padding: 60px 20px;
            }

            .articles-grid {
                grid-template-columns: 1fr;
            }

            .compare-grid {
                grid-template-columns: 1fr;
            }

            .footer {
                padding: 40px 20px 20px;
            }
        }

        @media (max-width: 480px) {
            .logo-text {
                font-size: 16px;
            }

            .hero h1 {
                font-size: 32px;
            }

            .article-card {
                padding: 24px 20px;
            }

            .quote-block {
                padding: 24px 20px;
                font-size: 17px;
            }
        }

        /* ===== SCROLL INDICATOR ===== */
        .scroll-indicator {
            position: absolute;
            bottom: 40px;
            left: 50%;
            transform: translateX(-50%);
            animation: bounce 2s infinite;
            color: var(--green-mid);
            font-size: 28px;
            opacity: 0.4;
        }

        @keyframes bounce {
            0%,
            100% {
                transform: translateX(-50%) translateY(0);
            }
            50% {
                transform: translateX(-50%) translateY(12px);
            }
        }

        /* ===== LOADING ===== */
        .loading {
            position: fixed;
            inset: 0;
            background: var(--cream);
            z-index: 9999;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-direction: column;
            gap: 20px;
            transition: opacity 0.8s ease, visibility 0.8s ease;
        }

        .loading.hide {
            opacity: 0;
            visibility: hidden;
        }

        .loading-spinner {
            width: 56px;
            height: 56px;
            border-radius: 50%;
            border: 4px solid rgba(76, 175, 122, 0.12);
            border-top-color: var(--green-mid);
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            to {
                transform: rotate(360deg);
            }
        }

        .loading-text {
            font-size: 16px;
            color: var(--green-mid);
            font-weight: 600;
        }
    </style>
</head>
<body>

    <!-- ===== LOADING ===== -->
    <div class="loading" id="loading">
        <div class="loading-spinner"></div>
        <div class="loading-text">بارگذاری...</div>
    </div>

    <!-- ===== THREE.JS CANVAS ===== -->
    <div id="three-canvas"></div>

    <!-- ===== APP ===== -->
    <div class="app">

        <!-- HEADER -->
        <header class="header" id="header">
            <a href="#" class="logo">
                <div class="logo-icon"><i class="fas fa-brain"></i></div>
                <span class="logo-text">طیف<span>شناسی</span></span>
            </a>

            <nav class="nav" id="nav">
                <a href="#" class="nav-link active" data-target="hero">خانه</a>
                <a href="#" class="nav-link" data-target="articles">مقالات</a>
                <a href="#" class="nav-link" data-target="about">درباره</a>
            </nav>

            <button class="nav-toggle" id="navToggle" aria-label="منو">
                <i class="fas fa-bars"></i>
            </button>
        </header>

        <!-- HERO -->
        <section class="hero" id="hero">
            <div class="hero-content">
                <div class="hero-badge">
                    <i class="fas fa-leaf" style="margin-left:8px;"></i>
                    فلسفه روابط و روانشناسی
                </div>
                <h1>طیف‌های شخصیتی<br />در فلسفه و روانشناسی</h1>
                <p>
                    کاوشی عمیق در رهبر مجذوب و رهبر جذاب — از داوینچی تا فرانکلین،
                    از هیجان تا محاسبه. مجموعه‌ای از ۶ مقاله تخصصی.
                </p>
                <a href="#articles" class="hero-cta">
                    <span>مشاهده مقالات</span>
                    <i class="fas fa-arrow-left"></i>
                </a>

                <div class="hero-stats">
                    <div class="hero-stat">
                        <div class="hero-stat-number">۶</div>
                        <div class="hero-stat-label">مقاله تخصصی</div>
                    </div>
                    <div class="hero-stat">
                        <div class="hero-stat-number">۱۴+</div>
                        <div class="hero-stat-label">شخصیت تاریخی</div>
                    </div>
                    <div class="hero-stat">
                        <div class="hero-stat-number">۲</div>
                        <div class="hero-stat-label">طیف اصلی</div>
                    </div>
                </div>
            </div>
            <div class="scroll-indicator">
                <i class="fas fa-chevron-down"></i>
            </div>
        </section>

        <!-- ARTICLES SECTION -->
        <section class="section" id="articles">
            <div class="section-header">
                <div class="section-divider"></div>
                <h2>مقالات</h2>
                <p>۶ مقاله عمیق در فلسفه طیف‌های شخصیتی — هر مقاله یک دریچه به حقیقت</p>
            </div>

            <div class="articles-grid" id="articlesGrid">
                <!-- Cards will be injected by JS -->
            </div>
        </section>

        <!-- FULL ARTICLE VIEW -->
        <section class="section" id="articleFull">
            <div class="article-full" id="articleFullContent">
                <button class="back-btn" id="backToArticles">
                    <i class="fas fa-arrow-right"></i> بازگشت به مقالات
                </button>
                <div id="articleFullBody"></div>
            </div>
        </section>

        <!-- ABOUT SECTION -->
        <section class="section" id="about" style="text-align:center;max-width:800px;">
            <div class="section-header">
                <div class="section-divider"></div>
                <h2>درباره این پروژه</h2>
            </div>
            <p style="font-size:18px;color:#4a5a4f;line-height:2;">
                این پروژه گرافیکی با هدف ارائه <strong>فلسفه طیف‌های شخصیتی</strong>
                در قالب یک تجربه بصری غنی طراحی شده است. محتوای مقالات برگرفته از
                پژوهش‌های <strong>مدثر آسکانی</strong> با آموزه‌های استاد <strong>یاسر بامری</strong>
                است. تلفیقی از روانشناسی، فلسفه و هنر گرافیک.
            </p>
            <div style="margin-top:40px;display:flex;justify-content:center;gap:20px;flex-wrap:wrap;">
                <span style="padding:8px 24px;background:rgba(76,175,122,0.1);border-radius:40px;font-weight:600;color:var(--green-mid);">
                    <i class="fas fa-brain" style="margin-left:8px;"></i> فلسفه
                </span>
                <span style="padding:8px 24px;background:rgba(76,175,122,0.1);border-radius:40px;font-weight:600;color:var(--green-mid);">
                    <i class="fas fa-heart" style="margin-left:8px;"></i> روانشناسی
                </span>
                <span style="padding:8px 24px;background:rgba(76,175,122,0.1);border-radius:40px;font-weight:600;color:var(--green-mid);">
                    <i class="fas fa-users" style="margin-left:8px;"></i> روابط
                </span>
            </div>
        </section>

        <!-- FOOTER -->
        <footer class="footer">
            <div class="name">مدثر <span>آسکانی</span></div>
            <div class="title-role">پژوهشگر فلسفه روابط و روانشناسی</div>
            <div class="socials">
                <a href="#"><i class="fab fa-linkedin-in"></i></a>
                <a href="#"><i class="fab fa-telegram-plane"></i></a>
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fas fa-envelope"></i></a>
            </div>
            <div class="copy">
                © ۲۰۲۶ — تمامی حقوق محفوظ است. طراحی و توسعه با <span style="color:var(--green-light);">♥</span>
            </div>
        </footer>

    </div>

    <!-- ===== SCRIPTS ===== -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js">
    </script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js">
    </script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js">
    </script>

    <script>
        // ============================================================
        // DATA — 6 ARTICLES
        // ============================================================
        const articlesData = [{
            id: 'polymath',
            icon: 'fa-solid fa-asterisk',
            title: 'همه‌چیزدانی در طیف‌های شخصیتی',
            excerpt: 'بررسی فلسفه همه‌چیزدانی و سنجش آن در دو طیف رهبر مجذوب و رهبر جذاب — از لئوناردو تا فرانکلین.',
            tags: ['رهبر مجذوب', 'رهبر جذاب', 'پلی‌مث'],
            body: `
              <h2 class="article-title">همه‌چیزدانی در طیف‌های شخصیتی</h2>
              <div class="article-meta">
                <span><i class="fas fa-user"></i> مدثر آسکانی</span>
                <span><i class="fas fa-graduation-cap"></i> با آموزه‌های استاد یاسر بامری</span>
              </div>
              <div class="article-body">
                <p>یکی از کمتر ویژگی‌هایی که شاید ۱ درصد مردم هم در طول تاریخ نداشته باشند، ویژگی «همه‌چیزدانی» است. افراد زیادی در تاریخ بوده‌اند که آن‌ها را همه‌چیزدان می‌نامیدند. ما در این مقاله به فلسفه همه‌چیزدانی و سنجیدن آن در دو طیف شخصیتی یعنی <strong>رهبر مجذوب</strong> و <strong>رهبر جذاب</strong> استناد خواهیم کرد.</p>

                <h3>فلسفه همه‌چیزدانی</h3>
                <p>پلی‌مث (Polymath) به کسی گفته می‌شود که در حوزه‌های متعدد دانش عمیق دارد. اما تفاوت او با یک فرد پرمطالعه معمولی در این است که نه تنها در چند حوزه عمیق می‌شود، بلکه این حوزه‌ها را به هم متصل می‌کند. فلسفه همه‌چیزدانی می‌گوید که حقیقت چندوجهی است و هر حوزه از علم و فلسفه فقط یک وجه از این حقیقت را نشان می‌دهد.</p>

                <h3>همه‌چیزدانی در رهبر مجذوب</h3>
                <p>رهبر مجذوب با هیجان و عشق به کشف وارد حوزه‌های مختلف می‌شود. این هیجان محدود به یک حوزه نمی‌ماند — هر بار که به عمق یک حوزه می‌رود، درهای جدیدی به رویش باز می‌شود. قدرت تصور بالا و ژرف‌اندیشی او را به یک پلی‌مث واقعی تبدیل می‌کند.</p>

                <div class="person-grid">
                  <div class="person-card"><div class="avatar">د</div><h5>لئوناردو داوینچی</h5><div class="sub">نقاش، مهندس، آناتومیست</div></div>
                  <div class="person-card"><div class="avatar">ا</div><h5>ارسطو</h5><div class="sub">فیلسوف، زیست‌شناس، منطق‌دان</div></div>
                  <div class="person-card"><div class="avatar">ا</div><h5>ابن‌سینا</h5><div class="sub">پزشک، فیلسوف، ریاضیدان</div></div>
                  <div class="person-card"><div class="avatar">ت</div><h5>نیکولا تسلا</h5><div class="sub">فیزیک‌دان، مخترع، مهندس</div></div>
                </div>

                <h3>همه‌چیزدانی در رهبر جذاب</h3>
                <p>رهبر جذاب به حوزه‌های مختلف وارد می‌شود چون تشخیص داده که دانش در آن حوزه به هدفش کمک می‌کند. او برنامه‌ریزی مشخص دارد، می‌داند چه عمقی لازم است، و چه زمانی باید از آن حوزه بیرون بیاید. این نوع همه‌چیزدانی کنترل‌شده و سنجیده است.</p>

                <div class="person-grid">
                  <div class="person-card"><div class="avatar">ب</div><h5>فرانسیس بیکن</h5><div class="sub">فیلسوف، دانشمند، سیاستمدار</div></div>
                  <div class="person-card"><div class="avatar">ج</div><h5>توماس جفرسون</h5><div class="sub">رئیس‌جمهور، معمار، نویسنده</div></div>
                  <div class="person-card"><div class="avatar">ف</div><h5>بنجامین فرانکلین</h5><div class="sub">سیاستمدار، فیزیک‌دان، مخترع</div></div>
                </div>

                <div class="compare-grid">
                  <div class="compare-col" style="border-top:4px solid #4caf7a;">
                    <h4><i class="fas fa-fire" style="color:#4caf7a;"></i> رهبر مجذوب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> هیجان و عشق به کشف</li>
                      <li><i class="fas fa-check-circle"></i> ترکیب حوزه‌ها</li>
                      <li><i class="fas fa-check-circle"></i> قدرت تصور بالا</li>
                      <li><i class="fas fa-check-circle"></i> خلاقیت و نوآوری</li>
                    </ul>
                  </div>
                  <div class="compare-col" style="border-top:4px solid #1a6b4a;">
                    <h4><i class="fas fa-snowflake" style="color:#1a6b4a;"></i> رهبر جذاب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> هدف و محاسبه سرد</li>
                      <li><i class="fas fa-check-circle"></i> کنار هم داشتن حوزه‌ها</li>
                      <li><i class="fas fa-check-circle"></i> برنامه‌ریزی دقیق</li>
                      <li><i class="fas fa-check-circle"></i> پایداری و ثبات</li>
                    </ul>
                  </div>
                </div>

                <div class="quote-block">
                  «در نهایت همه‌چیزدانی در این دو طیف مثل دو رودخانه‌ست که هر دو به دریا می‌رسند اما از مسیرهای متفاوت — رهبر مجذوب با هیجان و طغیان، رهبر جذاب با آرامش و نظم.»
                  <span class="author">— مدثر آسکانی</span>
                </div>
              </div>
            `
        }, {
            id: 'critical',
            icon: 'fa-solid fa-scale-balanced',
            title: 'فلسفه انتقادی در طیف‌های شخصیتی',
            excerpt: 'بررسی تفکر انتقادی، معیارهای آن و جایگاه رهبران مجذوب و جذاب در نقد و تحلیل.',
            tags: ['تفکر انتقادی', 'نقد', 'تحلیل'],
            body: `
              <h2 class="article-title">فلسفه انتقادی در طیف‌های شخصیتی</h2>
              <div class="article-meta">
                <span><i class="fas fa-user"></i> مدثر آسکانی</span>
                <span><i class="fas fa-graduation-cap"></i> با آموزه‌های استاد یاسر بامری</span>
              </div>
              <div class="article-body">
                <p>یکی از بزرگترین عوامل رسیدن به حقیقت توسط بشر، فلسفه انتقادی بوده است که ما را به سمت حقیقت بدون تعصب سوق داده است. در این مقاله به چیستی و چرایی انتقاد، معیارهای تفکر انتقادی و جایگاه طیف‌های شخصیتی در آن می‌پردازیم.</p>

                <h3>چرایی و چیستی انتقاد</h3>
                <p>از منظر بزرگان فلسفه چون ویتگنشتاین و کارل پوپر، چرایی انتقاد، شک‌گرایی ما نسبت به یک موضوع برای رسیدن به حقیقت است. نقد فقط جبهه‌گیری نیست، بلکه تحلیل منطقی یک موضوع و شک به آن برای رسیدن به حقیقت است.</p>

                <h3>معیارهای تفکر انتقادی</h3>
                <ul>
                  <li><strong>چندوجهی‌نگری:</strong> نگاه از زوایای مختلف به یک موضوع</li>
                  <li><strong>دید بلندمدت و عمیق‌اندیشی:</strong> ریشه‌یابی باورها</li>
                  <li><strong>توان حل مسئله:</strong> رسیدن به موفقیت علمی از طریق تحلیل</li>
                  <li><strong>انعطاف‌ذهنی:</strong> تغییر نگرش در برابر حقیقت جدید</li>
                </ul>

                <h3>برتری رهبران مجذوب در تفکر انتقادی</h3>
                <p>به دلیل هوش هیجانی بالا و میل بیشتر به یادگیری، رهبران مجذوب در جایگاه اول تفکر انتقادی قرار دارند — به شرطی که بر احساسات خود چیره شوند. در غیر این صورت، رهبر جذاب با سردی و بی‌طرفی خود برتر خواهد بود.</p>

                <div class="quote-block">
                  «ما به اعماق فلسفه انتقادی و هوش انتقادی رفتیم و معیارها را بیان کردیم و پس از آن طیف‌ها را از هم در فلسفه انتقادی سنجیدیم.»
                  <span class="author">— مدثر آسکانی</span>
                </div>
              </div>
            `
        }, {
            id: 'majzub',
            icon: 'fa-solid fa-heart',
            title: 'فلسفه طیف شخصیتی رهبر مجذوب',
            excerpt: 'بررسی ویژگی‌های رهبر مجذوب: تخیل، هایپرفوکوس، خلاقیت و هوش هیجانی.',
            tags: ['رهبر مجذوب', 'تخیل', 'هوش هیجانی'],
            body: `
              <h2 class="article-title">فلسفه طیف شخصیتی رهبر مجذوب</h2>
              <div class="article-meta">
                <span><i class="fas fa-user"></i> مدثر آسکانی</span>
                <span><i class="fas fa-graduation-cap"></i> با آموزه‌های استاد یاسر بامری</span>
              </div>
              <div class="article-body">
                <p>رهبر مجذوب — ترکیبی از رهبری (رهبیت) و مجذوبیت (شیفتگی). این طیف شخصیتی با ویژگی‌های منحصر‌به‌فردی مثل تخیل قوی، هایپرفوکوس، خلاقیت و هوش هیجانی بالا شناخته می‌شود.</p>

                <h3>ویژگی‌های رهبر مجذوب</h3>
                <ul>
                  <li><strong>تخیل قوی:</strong> به گفته جوزف مورفی، تصور و خیال در ذهن انسان یکی از واجبات پیشرفت علمی و فلسفی است.</li>
                  <li><strong>هایپرفوکوس:</strong> بر اساس تحقیقات اندرو هوبرمن از استنفورد، تمرکز عمیق روی موضوعات جذاب با ترشح دوپامین همراه است.</li>
                  <li><strong>خلاقیت:</strong> منشأ آثار هنری و ماشین‌های خارق‌العاده.</li>
                  <li><strong>انعطاف‌ذهنی:</strong> تغییر ذهنیت در برابر اشتباه علمی.</li>
                </ul>

                <h3>چیرگی بر احساسات</h3>
                <p>رهبر مجذوب با اسم‌گذاری بر احساس، نوشتن چگونگی پیدایش آن، و در نهایت استفاده از خردگرایی برای قطع محرک، بر احساسات خود چیره می‌شود.</p>

                <div class="compare-grid">
                  <div class="compare-col" style="border-top:4px solid #4caf7a;">
                    <h4><i class="fas fa-brain"></i> رهبر مجذوب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> تخیل قوی</li>
                      <li><i class="fas fa-check-circle"></i> هایپرفوکوس</li>
                      <li><i class="fas fa-check-circle"></i> خلاقیت بالا</li>
                      <li><i class="fas fa-check-circle"></i> هوش هیجانی بالا</li>
                    </ul>
                  </div>
                </div>
              </div>
            `
        }, {
            id: 'deep',
            icon: 'fa-solid fa-eye',
            title: 'ژرف‌اندیشی در طیف‌های شخصیتی',
            excerpt: 'نگاه به اعماق، کشف حقایق پنهان و نقش رهبران مجذوب در تفکر عمیق.',
            tags: ['ژرف‌اندیشی', 'تفکر عمیق', 'حقیقت'],
            body: `
              <h2 class="article-title">ژرف‌اندیشی در طیف‌های شخصیتی</h2>
              <div class="article-meta">
                <span><i class="fas fa-user"></i> مدثر آسکانی</span>
                <span><i class="fas fa-graduation-cap"></i> با آموزه‌های استاد یاسر بامری</span>
              </div>
              <div class="article-body">
                <p>یکی از بزرگترین دلایل پیشرفت علم و فلسفه، ژرف‌اندیشی است. همان‌طور که نیچه می‌گوید: <em>«اگر به اعماق نگاه کنی، اعماق نیز به تو نگاه خواهند کرد.»</em></p>

                <h3>معیارهای ژرف‌اندیشی</h3>
                <ul>
                  <li>نگاه به اعماق با استفاده از تفکر</li>
                  <li>خلاقیت و چندوجهی‌نگری</li>
                  <li>حل مسئله و ریشه‌یابی</li>
                </ul>

                <h3>ژرف‌اندیشی در رهبر مجذوب</h3>
                <p>رهبر مجذوب با هوش هیجانی بالا و توجه عمیق به مسئله‌های جذاب، در ژرف‌اندیشی برتر است — به شرطی که احساساتش را کنترل کند و رهبیت (رهبری خردگرا) بالایی داشته باشد.</p>

                <div class="person-grid">
                  <div class="person-card"><div class="avatar">ف</div><h5>زیگموند فروید</h5><div class="sub">بنیان‌گذار روانکاوی</div></div>
                  <div class="person-card"><div class="avatar">ن</div><h5>فریدریش نیچه</h5><div class="sub">فیلسوف بزرگ غرب</div></div>
                </div>

                <div class="quote-block">
                  «ژرف‌اندیشی یکی از ویژگی‌های رهبر (رهبیت) است و منبعی از خرد واقعی و عمیق به شمار می‌رود.»
                  <span class="author">— مدثر آسکانی</span>
                </div>
              </div>
            `
        }, {
            id: 'jazab',
            icon: 'fa-solid fa-snowflake',
            title: 'رهبر جذاب یا چندوجهی جذاب',
            excerpt: 'بررسی ویژگی‌های رهبر جذاب: سردی، استقلال، برنامه‌ریزی و تمرکز بر اولویت‌ها.',
            tags: ['رهبر جذاب', 'سردی', 'برنامه‌ریزی'],
            body: `
              <h2 class="article-title">رهبر جذاب یا چندوجهی جذاب</h2>
              <div class="article-meta">
                <span><i class="fas fa-user"></i> مدثر آسکانی</span>
                <span><i class="fas fa-graduation-cap"></i> با آموزه‌های استاد یاسر بامری</span>
              </div>
              <div class="article-body">
                <p>رهبر جذاب — کسانی که با احساسات کمتر و هیجان کمتر عمل می‌کنند. بر خلاف رهبر مجذوب، احساساتشان سرد است مثل یخ، همدلی کمتری دارند و کمتر وابسته می‌شوند.</p>

                <h3>ویژگی‌های رهبر جذاب</h3>
                <ul>
                  <li><strong>خودآگاهی:</strong> شناخت نقاط قوت و ضعف</li>
                  <li><strong>کنترل احساسات:</strong> تحلیل و مدیریت محرک‌های احساسی</li>
                  <li><strong>استقلال فکری:</strong> تفکر مستقل از مکاتب</li>
                  <li><strong>دید بلندمدت:</strong> نگاه فراتر از زمان حال</li>
                  <li><strong>نظم و انضباط شخصی:</strong> حساسیت بالا به نظم</li>
                  <li><strong>میل به رشد و یادگیری:</strong> کاوش مداوم</li>
                  <li><strong>توان حل مسئله:</strong> تحلیل و ریشه‌یابی</li>
                  <li><strong>خلاقیت:</strong> آفرینش ایده‌های نو</li>
                  <li><strong>تأثیرگذاری:</strong> جذب دیگران</li>
                  <li><strong>انعطاف‌ذهنی:</strong> تغییر باور در برابر حقیقت</li>
                </ul>

                <div class="quote-block">
                  «افراد چندوجهی جذاب بر خلاف رهبرهای مجذوب احساساتشان کمتر است و همدلی کمتری دارند. احساساتشان سرد است مثل یخ.»
                  <span class="author">— مدثر آسکانی</span>
                </div>
              </div>
            `
        }, {
            id: 'rationalism',
            icon: 'fa-solid fa-lightbulb',
            title: 'خردگرایی در طیف‌های شخصیتی',
            excerpt: 'سنجش خردگرایی (rationalism) در رهبر مجذوب و رهبر جذاب — از دکارت تا کانت.',
            tags: ['خردگرایی', 'عقل‌گرایی', 'فلسفه'],
            body: `
              <h2 class="article-title">خردگرایی در طیف‌های شخصیتی</h2>
              <div class="article-meta">
                <span><i class="fas fa-user"></i> مدثر آسکانی</span>
                <span><i class="fas fa-graduation-cap"></i> با آموزه‌های استاد یاسر بامری</span>
              </div>
              <div class="article-body">
                <p>خردگرایی (rationalism) یکی از شاخه‌های اصلی فلسفه معرفت‌شناسی است که بر خلاف تجربه‌گرایی، معتقد است دست‌کم بخش مهمی از دانش انسان ریشه در عقل و استدلال دارد. در این مقاله، خردگرایی را در دو طیف رهبر مجذوب و رهبر جذاب می‌سنجیم.</p>

                <h3>خردگرایی در رهبر مجذوب</h3>
                <p>رهبر مجذوب — خردگرایی با قلب تپنده. او نه فقط به دنبال حل مسئله است، بلکه از خود مسئله لذت می‌برد. هوش هیجانی بالا به او اجازه می‌دهد در مواجهه با مسائل دشوار، اشتیاقش را حفظ کند. تخیل قوی و خلاقیت او را به ترکیب عقل و احساس قادر می‌سازد.</p>

                <h3>خردگرایی در رهبر جذاب</h3>
                <p>رهبر جذاب — خردگرایی با یخ در رگها. او هوش هیجانی پایین‌تری دارد، همدلی کمی نشان می‌دهد و تخیلش محدود است. اما در مدیریت پروژه‌های پیچیده، بهینه‌سازی سیستم‌ها و برنامه‌ریزی بلندمدت بی‌نظیر است.</p>

                <div class="compare-grid">
                  <div class="compare-col" style="border-top:4px solid #4caf7a;">
                    <h4><i class="fas fa-heart"></i> رهبر مجذوب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> خردگرایی زنده و پویا</li>
                      <li><i class="fas fa-check-circle"></i> تخیل قوی + هوش هیجانی بالا</li>
                      <li><i class="fas fa-check-circle"></i> مناسب برای اکتشافات بنیادین</li>
                    </ul>
                  </div>
                  <div class="compare-col" style="border-top:4px solid #1a6b4a;">
                    <h4><i class="fas fa-snowflake"></i> رهبر جذاب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> خردگرایی سرد و خشک</li>
                      <li><i class="fas fa-check-circle"></i> تمرکز + برنامه‌ریزی دقیق</li>
                      <li><i class="fas fa-check-circle"></i> مناسب برای سیستم‌های پایدار</li>
                    </ul>
                  </div>
                </div>

                <div class="quote-block">
                  «در قسمت خردگرایی نیازمند هیجان و احساسات و هوش هیجانی بالا، رهبر مجذوب بهتر عمل می‌کند اما در قسمت‌های مختلف دست رهبر جذاب باز است.»
                  <span class="author">— مدثر آسکانی</span>
                </div>
              </div>
            `
        }, {
            id: 'emotions',
            icon: 'fa-solid fa-heart-pulse',
            title: 'احساسات و کنترل آن در طیف‌های شخصیتی',
            excerpt: 'ریشه‌یابی احساسات، روش‌های کنترل آن در چهار طیف و تأکید بر تعادل به جای سرکوب.',
            tags: ['احساسات', 'کنترل', 'هوش هیجانی'],
            body: `
              <h2 class="article-title">احساسات و کنترل آن در طیف‌های شخصیتی</h2>
              <div class="article-meta">
                <span><i class="fas fa-user"></i> مدثر آسکانی</span>
                <span><i class="fas fa-graduation-cap"></i> با آموزه‌های استاد یاسر بامری</span>
              </div>
              <div class="article-body">
                <p>احساسات بخش جدایی‌ناپذیر وجود انسان هستند. اما چگونه می‌توان آن‌ها را کنترل کرد بدون اینکه سرکوب شوند؟ فروید می‌گوید: <em>«احساسات نباید سرکوب شوند چون به صورت مشکلات روانی ظاهر می‌شوند.»</em></p>

                <h3>ریشه‌یابی احساسات</h3>
                <p>احساسات از تعامل بین سیستم لیمبیک (مرکز هیجانی مغز) و قشر پیشانی (مرکز کنترل) شکل می‌گیرند. هر احساسی یک محرک دارد — شناسایی آن محرک کلید کنترل است.</p>

                <h3>روش کنترل احساسات</h3>
                <ol>
                  <li><strong>اسم‌گذاری:</strong> به احساس خود نام بدهید (مثلاً «خشم»، «اضطراب»)</li>
                  <li><strong>شناسایی محرک:</strong> چه چیزی باعث این احساس شده؟</li>
                  <li><strong>قطع محرک:</strong> راهی که از طریق آن احساسی می‌شوید را قطع کنید</li>
                  <li><strong>استفاده از خردگرایی:</strong> با عقل خود مسیر را تصحیح کنید</li>
                </ol>

                <h3>کنترل در چهار طیف</h3>
                <div class="compare-grid">
                  <div class="compare-col" style="border-top:4px solid #4caf7a;">
                    <h4><i class="fas fa-crown"></i> رهبر مجذوب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> هوش هیجانی بالا</li>
                      <li><i class="fas fa-check-circle"></i> نیاز به کنترل احساسات قوی</li>
                      <li><i class="fas fa-check-circle"></i> با خردگرایی و اسم‌گذاری</li>
                    </ul>
                  </div>
                  <div class="compare-col" style="border-top:4px solid #1a6b4a;">
                    <h4><i class="fas fa-crown"></i> رهبر جذاب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> سرد و منطقی</li>
                      <li><i class="fas fa-check-circle"></i> کنترل طبیعی احساسات</li>
                      <li><i class="fas fa-check-circle"></i> با برنامه‌ریزی و فاصله</li>
                    </ul>
                  </div>
                  <div class="compare-col" style="border-top:4px solid #a8d5ba;">
                    <h4><i class="fas fa-user"></i> پیرو مجذوب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> احساسی و تأثیرپذیر</li>
                      <li><i class="fas fa-check-circle"></i> نیاز به منبع معتبر</li>
                      <li><i class="fas fa-check-circle"></i> استفاده از تجربیات رهبران</li>
                    </ul>
                  </div>
                  <div class="compare-col" style="border-top:4px solid #a8d5ba;">
                    <h4><i class="fas fa-user"></i> پیرو جذاب</h4>
                    <ul>
                      <li><i class="fas fa-check-circle"></i> مطالعه و مشاهده</li>
                      <li><i class="fas fa-check-circle"></i> استفاده از نظریه‌ها</li>
                      <li><i class="fas fa-check-circle"></i> سطح کنترل وابسته به منبع</li>
                    </ul>
                  </div>
                </div>

                <div class="quote-block">
                  «احساسات نباید سرکوب بشوند زیرا به صورت مشکلات روانی ظاهر می‌شوند. نه باید احساسات افراطی باشند، نه سرکوب — متعادل باشند.»
                  <span class="author">— زیگموند فروید</span>
                </div>
              </div>
            `
        }];

        // ============================================================
        // RENDER ARTICLES GRID
        // ============================================================
        const grid = document.getElementById('articlesGrid');
        const fullView = document.getElementById('articleFullContent');
        const fullBody = document.getElementById('articleFullBody');

        articlesData.forEach((article) => {
            const card = document.createElement('div');
            card.className = 'article-card';
            card.dataset.id = article.id;
            card.innerHTML = `
            <div class="article-card-icon"><i class="${article.icon}"></i></div>
            <h3>${article.title}</h3>
            <p>${article.excerpt}</p>
            <div style="display:flex;gap:8px;flex-wrap:wrap;">
              ${article.tags.map(t => `<span class="tag">${t}</span>`).join('')}
            </div>
          `;
            card.addEventListener('click', () => openArticle(article.id));
            grid.appendChild(card);
        });

        // ============================================================
        // OPEN / CLOSE ARTICLE
        // ============================================================
        let currentArticleId = null;

        function openArticle(id) {
            const article = articlesData.find(a => a.id === id);
            if (!article) return;
            currentArticleId = id;
            fullBody.innerHTML = article.body;
            fullView.classList.add('active');
            fullView.scrollIntoView({ behavior: 'smooth', block: 'start' });
            window.history.pushState({ article: id }, '', `#article-${id}`);
            // highlight nav
            document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
        }

        document.getElementById('backToArticles').addEventListener('click', () => {
            fullView.classList.remove('active');
            document.getElementById('articles').scrollIntoView({ behavior: 'smooth' });
            window.history.pushState({}, '', '#articles');
            document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
            document.querySelector('.nav-link[data-target="articles"]')?.classList.add('active');
        });

        // ============================================================
        // NAVIGATION
        // ============================================================
        const navToggle = document.getElementById('navToggle');
        const nav = document.getElementById('nav');

        navToggle.addEventListener('click', () => {
            nav.classList.toggle('open');
            navToggle.innerHTML = nav.classList.contains('open') ?
                '<i class="fas fa-times"></i>' :
                '<i class="fas fa-bars"></i>';
        });

        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const target = link.dataset.target;
                document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
                link.classList.add('active');
                nav.classList.remove('open');
                navToggle.innerHTML = '<i class="fas fa-bars"></i>';

                if (target === 'hero') {
                    document.getElementById('hero').scrollIntoView({ behavior: 'smooth' });
                    fullView.classList.remove('active');
                } else if (target === 'articles') {
                    fullView.classList.remove('active');
                    document.getElementById('articles').scrollIntoView({ behavior: 'smooth' });
                } else if (target === 'about') {
                    fullView.classList.remove('active');
                    document.getElementById('about').scrollIntoView({ behavior: 'smooth' });
                }
            });
        });

        // ============================================================
        // HEADER SCROLL EFFECT
        // ============================================================
        const header = document.getElementById('header');
        window.addEventListener('scroll', () => {
            header.classList.toggle('scrolled', window.scrollY > 100);
        });

        // ============================================================
        // THREE.JS — BACKGROUND
        // ============================================================
        (function initThree() {
            const canvas = document.getElementById('three-canvas');
            const scene = new THREE.Scene();
            scene.background = null;

            const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.z = 30;

            const renderer = new THREE.WebGLRenderer({
                alpha: true,
                antialias: true
            });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            canvas.appendChild(renderer.domElement);

            // Particles
            const particlesGeo = new THREE.BufferGeometry();
            const count = 1200;
            const positions = new Float32Array(count * 3);
            for (let i = 0; i < count * 3; i++) {
                positions[i] = (Math.random() - 0.5) * 80;
            }
            particlesGeo.setAttribute('position', new THREE.BufferAttribute(positions, 3));

            const particlesMat = new THREE.PointsMaterial({
                color: 0x4caf7a,
                size: 0.12,
                transparent: true,
                opacity: 0.25,
                blending: THREE.AdditiveBlending,
            });
            const particles = new THREE.Points(particlesGeo, particlesMat);
            scene.add(particles);

            // Floating orbs
            const orbGroup = new THREE.Group();
            const orbMat = new THREE.MeshPhysicalMaterial({
                color: 0x4caf7a,
                transparent: true,
                opacity: 0.04,
                roughness: 0.2,
                metalness: 0.1,
                wireframe: false,
            });
            for (let i = 0; i < 5; i++) {
                const size = 2 + Math.random() * 6;
                const orb = new THREE.Mesh(new THREE.SphereGeometry(size, 32, 32), orbMat);
                orb.position.set(
                    (Math.random() - 0.5) * 50,
                    (Math.random() - 0.5) * 50,
                    (Math.random() - 0.5) * 30 - 10
                );
                orb.userData = {
                    speed: 0.05 + Math.random() * 0.1,
                    rotSpeed: 0.002 + Math.random() * 0.005,
                    phase: Math.random() * Math.PI * 2
                };
                orbGroup.add(orb);
            }
            scene.add(orbGroup);

            // Mouse tracking
            let mouseX = 0,
                mouseY = 0;
            document.addEventListener('mousemove', (e) => {
                mouseX = (e.clientX / window.innerWidth - 0.5) * 2;
                mouseY = (e.clientY / window.innerHeight - 0.5) * 2;
            });

            // Animation
            let time = 0;

            function animate() {
                requestAnimationFrame(animate);
                time += 0.01;

                // Rotate particles slowly
                particles.rotation.x += 0.0002;
                particles.rotation.y += 0.0004;

                // Float orbs
                orbGroup.children.forEach((orb, i) => {
                    const data = orb.userData;
                    orb.position.x += Math.sin(time * data.speed + data.phase) * 0.008;
                    orb.position.y += Math.cos(time * data.speed * 0.7 + data.phase) * 0.008;
                    orb.rotation.x += data.rotSpeed;
                    orb.rotation.y += data.rotSpeed * 0.7;
                    const scale = 1 + Math.sin(time * data.speed + data.phase) * 0.05;
                    orb.scale.set(scale, scale, scale);
                });

                // Follow mouse
                camera.position.x += (mouseX * 2 - camera.position.x) * 0.02;
                camera.position.y += (-mouseY * 2 - camera.position.y) * 0.02;
                camera.lookAt(0, 0, 0);

                renderer.render(scene, camera);
            }

            animate();

            // Resize
            window.addEventListener('resize', () => {
                const w = window.innerWidth;
                const h = window.innerHeight;
                camera.aspect = w / h;
                camera.updateProjectionMatrix();
                renderer.setSize(w, h);
            });
        })();

        // ============================================================
        // HIDE LOADING
        // ============================================================
        setTimeout(() => {
            document.getElementById('loading').classList.add('hide');
        }, 800);

        // ============================================================
        // URL HASH ROUTING
        // ============================================================
        window.addEventListener('hashchange', () => {
            const hash = window.location.hash;
            if (hash.startsWith('#article-')) {
                const id = hash.replace('#article-', '');
                if (articlesData.some(a => a.id === id)) {
                    openArticle(id);
                }
            } else if (hash === '#articles' || hash === '') {
                fullView.classList.remove('active');
            }
        });

        // If hash on load
        if (window.location.hash.startsWith('#article-')) {
            const id = window.location.hash.replace('#article-', '');
            if (articlesData.some(a => a.id === id)) {
                setTimeout(() => openArticle(id), 500);
            }
        }

        console.log('🌿 پروژه طیف‌شناسی | طراحی توسط مدثر آسکانی');
    </script>

</body>
</html>
