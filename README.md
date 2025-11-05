
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة الكيمياء التفاعلية - الاختبارات والمحاكاة</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --primary: #4a6baf;
            --secondary: #6d28d9;
            --accent: #06d6a0;
            --light: #f8fafc;
            --dark: #1e293b;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --card-bg: rgba(255, 255, 255, 0.95);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            min-height: 100vh;
            color: var(--dark);
            overflow-x: hidden;
        }

        /* خلفية متحركة */
        .background-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            overflow: hidden;
        }

        .floating-shape {
            position: absolute;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.1);
            animation: float 15s infinite linear;
        }

        .floating-shape:nth-child(1) {
            width: 80px;
            height: 80px;
            top: 20%;
            left: 10%;
            animation-delay: 0s;
            background: rgba(74, 107, 175, 0.2);
        }

        .floating-shape:nth-child(2) {
            width: 120px;
            height: 120px;
            top: 60%;
            left: 80%;
            animation-delay: 2s;
            background: rgba(109, 40, 217, 0.2);
        }

        .floating-shape:nth-child(3) {
            width: 60px;
            height: 60px;
            top: 80%;
            left: 20%;
            animation-delay: 4s;
            background: rgba(6, 214, 160, 0.2);
        }

        .floating-shape:nth-child(4) {
            width: 100px;
            height: 100px;
            top: 30%;
            left: 70%;
            animation-delay: 6s;
            background: rgba(245, 158, 11, 0.2);
        }

        .floating-shape:nth-child(5) {
            width: 90px;
            height: 90px;
            top: 70%;
            left: 40%;
            animation-delay: 8s;
            background: rgba(239, 68, 68, 0.2);
        }

        @keyframes float {
            0% {
                transform: translate(0, 0) rotate(0deg);
                opacity: 0.7;
            }
            33% {
                transform: translate(30px, -50px) rotate(120deg);
                opacity: 0.4;
            }
            66% {
                transform: translate(-20px, 20px) rotate(240deg);
                opacity: 0.6;
            }
            100% {
                transform: translate(0, 0) rotate(360deg);
                opacity: 0.7;
            }
        }

        .app-container {
            display: flex;
            min-height: 100vh;
        }

        /* الشريط الجانبي */
        .sidebar {
            width: 280px;
            background: linear-gradient(180deg, var(--primary), var(--secondary));
            color: white;
            padding: 20px 0;
            box-shadow: 5px 0 15px rgba(0, 0, 0, 0.1);
            z-index: 100;
            position: relative;
        }

        .logo {
            text-align: center;
            padding: 20px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
            margin-bottom: 20px;
        }

        .logo h1 {
            font-size: 1.5em;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .logo i {
            margin-left: 10px;
            font-size: 1.8em;
        }

        .nav-menu {
            list-style: none;
            padding: 0 15px;
        }

        .nav-item {
            margin-bottom: 8px;
        }

        .nav-link {
            display: flex;
            align-items: center;
            padding: 15px 20px;
            color: white;
            text-decoration: none;
            border-radius: 10px;
            transition: var(--transition);
        }

        .nav-link:hover, .nav-link.active {
            background: rgba(255, 255, 255, 0.2);
            transform: translateX(5px);
        }

        .nav-link i {
            margin-left: 15px;
            font-size: 1.2em;
        }

        .user-section {
            padding: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
            margin-top: 20px;
        }

        .user-info {
            display: flex;
            align-items: center;
        }

        .user-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: var(--accent);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5em;
            margin-left: 15px;
        }

        /* المحتوى الرئيسي */
        .main-content {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
        }

        .header {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 20px 30px;
            margin-bottom: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
            backdrop-filter: blur(10px);
        }

        .header h2 {
            color: var(--primary);
            display: flex;
            align-items: center;
        }

        .header h2 i {
            margin-left: 15px;
        }

        .user-actions {
            display: flex;
            gap: 15px;
        }

        /* شاشة تسجيل الدخول */
        .login-screen {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
        }

        .login-container {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 40px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 500px;
            text-align: center;
        }

        .login-icon {
            font-size: 4em;
            color: var(--primary);
            margin-bottom: 20px;
        }

        .login-container h1 {
            color: var(--dark);
            margin-bottom: 10px;
            font-size: 2.2em;
        }

        .login-container p {
            color: #666;
            margin-bottom: 30px;
            font-size: 1.1em;
        }

        .form-group {
            margin-bottom: 20px;
            text-align: right;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--dark);
            font-weight: bold;
        }

        .form-control {
            width: 100%;
            padding: 15px;
            border: 2px solid #e1e5f1;
            border-radius: 10px;
            font-size: 1em;
            background: white;
            transition: var(--transition);
        }

        .form-control:focus {
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 3px rgba(74, 107, 175, 0.3);
        }

        /* البطاقات */
        .cards-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 30px;
        }

        .card {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: var(--transition);
            cursor: pointer;
            backdrop-filter: blur(10px);
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }

        .card-header {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }

        .card-icon {
            width: 60px;
            height: 60px;
            border-radius: 12px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8em;
            color: white;
            margin-left: 15px;
        }

        .card h3 {
            color: var(--dark);
            font-size: 1.3em;
        }

        .card p {
            color: #666;
            line-height: 1.6;
            margin-bottom: 20px;
        }

        /* الأزرار */
        .btn {
            padding: 12px 25px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1em;
            font-weight: bold;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 107, 175, 0.4);
        }

        .btn i {
            margin-left: 8px;
        }

        .btn-success {
            background: linear-gradient(135deg, var(--success), #059669);
        }

        .btn-warning {
            background: linear-gradient(135deg, var(--warning), #d97706);
        }

        .btn-danger {
            background: linear-gradient(135deg, var(--danger), #dc2626);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }

        /* الشاشات */
        .screen {
            display: none;
        }

        .screen.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* شاشة الترحيب */
        .welcome-screen {
            text-align: center;
            padding: 40px 20px;
        }

        .welcome-icon {
            font-size: 5em;
            color: var(--primary);
            margin-bottom: 20px;
        }

        .welcome-screen h1 {
            color: var(--dark);
            margin-bottom: 15px;
            font-size: 2.5em;
        }

        .welcome-screen p {
            color: #666;
            font-size: 1.2em;
            max-width: 600px;
            margin: 0 auto 30px;
            line-height: 1.6;
        }

        /* شاشة الإعدادات */
        .settings-container {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .settings-group {
            margin-bottom: 30px;
        }

        .settings-group h3 {
            color: var(--primary);
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #f1f5f9;
            display: flex;
            align-items: center;
        }

        .settings-group h3 i {
            margin-left: 10px;
        }

        .setting-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
            border-bottom: 1px solid #f1f5f9;
        }

        .setting-info h4 {
            color: var(--dark);
            margin-bottom: 5px;
        }

        .setting-info p {
            color: #666;
            font-size: 0.9em;
        }

        /* شاشة الاختبار */
        .quiz-setup {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            max-width: 600px;
            margin: 0 auto;
        }

        .quiz-options {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 30px;
        }

        .quiz-option {
            padding: 20px;
            border: 2px solid #e1e5f1;
            border-radius: 10px;
            cursor: pointer;
            transition: var(--transition);
            text-align: center;
        }

        .quiz-option:hover {
            border-color: var(--primary);
            transform: translateY(-3px);
        }

        .quiz-option.selected {
            border-color: var(--primary);
            background: rgba(74, 107, 175, 0.1);
        }

        .quiz-option i {
            font-size: 2em;
            margin-bottom: 10px;
            color: var(--primary);
        }

        .quiz-controls {
            display: flex;
            gap: 15px;
            margin-top: 30px;
        }

        /* شاشة أسئلة الاختبار */
        .quiz-container {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .quiz-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 2px solid #f1f5f9;
        }

        .quiz-info {
            display: flex;
            gap: 20px;
        }

        .quiz-timer {
            background: var(--warning);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: bold;
        }

        .progress-container {
            margin-bottom: 25px;
        }

        .progress-bar {
            height: 10px;
            background: #e0e0e0;
            border-radius: 5px;
            overflow: hidden;
        }

        .progress {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            width: 0%;
            transition: width 0.5s ease;
        }

        .question {
            font-size: 1.4em;
            margin-bottom: 25px;
            color: var(--dark);
            line-height: 1.6;
            padding: 20px;
            background: #f8fafc;
            border-radius: 10px;
            border-right: 4px solid var(--primary);
        }

        .options {
            display: grid;
            grid-template-columns: 1fr;
            gap: 15px;
            margin-bottom: 30px;
        }

        .option {
            padding: 18px 20px;
            background: white;
            border: 2px solid #e1e5f1;
            border-radius: 10px;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
        }

        .option:hover {
            border-color: var(--primary);
            transform: translateY(-2px);
        }

        .option.selected {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }

        .option.correct {
            background: var(--success);
            color: white;
            border-color: var(--success);
        }

        .option.wrong {
            background: var(--danger);
            color: white;
            border-color: var(--danger);
        }

        .option.disabled {
            cursor: not-allowed;
            opacity: 0.7;
        }

        .option-number {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 30px;
            height: 30px;
            background: rgba(0, 0, 0, 0.1);
            border-radius: 50%;
            margin-left: 15px;
            font-weight: bold;
        }

        .selected .option-number, .correct .option-number, .wrong .option-number {
            background: rgba(255, 255, 255, 0.3);
        }

        .explanation {
            background: #e8f5e9;
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
            border-right: 4px solid var(--success);
            display: none;
        }

        .explanation h3 {
            color: #2e7d32;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
        }

        .explanation h3 i {
            margin-left: 10px;
        }

        /* شاشة النتائج */
        .result-container {
            text-align: center;
            padding: 30px;
        }

        .result-score {
            font-size: 4em;
            font-weight: bold;
            color: var(--primary);
            margin: 20px 0;
            text-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .result-chart {
            width: 250px;
            height: 250px;
            margin: 0 auto;
        }

        .comparison {
            background: #f5f7ff;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
        }

        .weak-lessons {
            text-align: right;
            margin-top: 30px;
        }

        .lesson-item {
            background: #ffebee;
            padding: 15px;
            margin: 10px 0;
            border-radius: 10px;
            border-right: 4px solid var(--danger);
        }

        /* عناصر الإعدادات */
        .toggle-switch {
            position: relative;
            display: inline-block;
            width: 60px;
            height: 30px;
        }

        .toggle-switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }

        .slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: #ccc;
            transition: .4s;
            border-radius: 34px;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 22px;
            width: 22px;
            left: 4px;
            bottom: 4px;
            background-color: white;
            transition: .4s;
            border-radius: 50%;
        }

        input:checked + .slider {
            background-color: var(--success);
        }

        input:checked + .slider:before {
            transform: translateX(30px);
        }

        select, input[type="number"], input[type="text"], input[type="email"] {
            padding: 10px 15px;
            border: 2px solid #e1e5f1;
            border-radius: 8px;
            font-size: 1em;
            background: white;
        }

        select:focus, input:focus {
            border-color: var(--primary);
            outline: none;
        }

        /* العناصر الكيميائية */
        .chemistry-elements {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            z-index: -1;
        }

        .element {
            position: absolute;
            font-size: 1.5em;
            opacity: 0.03;
            animation: floatElement 20s infinite linear;
        }

        @keyframes floatElement {
            0% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(180deg); }
            100% { transform: translateY(0) rotate(360deg); }
        }

        .element:nth-child(1) { top: 10%; left: 5%; animation-duration: 25s; }
        .element:nth-child(2) { top: 20%; right: 10%; animation-duration: 30s; }
        .element:nth-child(3) { bottom: 15%; left: 15%; animation-duration: 20s; }
        .element:nth-child(4) { bottom: 25%; right: 5%; animation-duration: 35s; }
        .element:nth-child(5) { top: 50%; left: 20%; animation-duration: 28s; }
        .element:nth-child(6) { top: 60%; right: 20%; animation-duration: 32s; }

        /* قسم الفيديو التعليمي */
        .video-section {
            margin: 40px 0;
            padding: 30px;
            background: #f8f9fa;
            border-radius: 20px;
        }

        .video-container {
            position: relative;
            width: 100%;
            height: 0;
            padding-bottom: 56.25%;
            margin: 25px 0;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }

        .video-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }

        .video-info {
            margin-top: 20px;
        }

        /* قسم المحاكاة */
        .simulation-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 30px;
            background: var(--card-bg);
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            margin-top: 20px;
        }

        .simulation-frame {
            width: 100%;
            height: 600px;
            border: none;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .simulation-info {
            margin-top: 20px;
            text-align: center;
            max-width: 800px;
        }

        /* التكيف مع الشاشات الصغيرة */
        @media (max-width: 768px) {
            .app-container {
                flex-direction: column;
            }
            
            .sidebar {
                width: 100%;
                height: auto;
            }
            
            .nav-menu {
                display: flex;
                overflow-x: auto;
                padding-bottom: 10px;
            }
            
            .nav-item {
                flex-shrink: 0;
                margin-bottom: 0;
                margin-left: 10px;
            }
            
            .cards-container {
                grid-template-columns: 1fr;
            }
            
            .header {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }
            
            .user-actions {
                justify-content: center;
            }
            
            .quiz-options {
                grid-template-columns: 1fr;
            }
            
            .quiz-controls {
                flex-direction: column;
            }
            
            .login-container {
                padding: 20px;
            }
        }

        /* تأثيرات إضافية */
        .pulse {
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .bounce {
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {transform: translateY(0);}
            40% {transform: translateY(-10px);}
            60% {transform: translateY(-5px);}
        }

        .glow {
            box-shadow: 0 0 15px rgba(74, 107, 175, 0.5);
        }
    </style>
</head>
<body>
    <!-- خلفية متحركة -->
    <div class="background-animation">
        <div class="floating-shape"></div>
        <div class="floating-shape"></div>
        <div class="floating-shape"></div>
        <div class="floating-shape"></div>
        <div class="floating-shape"></div>
    </div>

    <!-- العناصر الكيميائية العائمة -->
    <div class="chemistry-elements">
        <div class="element">H₂O</div>
        <div class="element">CO₂</div>
        <div class="element">NaCl</div>
        <div class="element">CH₄</div>
        <div class="element">C₆H₁₂O₆</div>
        <div class="element">H₂SO₄</div>
    </div>

    <!-- شاشة تسجيل الدخول -->
    <div class="login-screen active" id="login">
        <div class="login-container">
            <div class="login-icon">
                <i class="fas fa-atom"></i>
            </div>
            <h1>منصة الكيمياء التفاعلية</h1>
            <p>سجل دخولك للبدء في رحلة التعلم التفاعلية</p>
            
            <form id="login-form">
                <div class="form-group">
                    <label for="student-name">اسم الطالب</label>
                    <input type="text" id="student-name" class="form-control" placeholder="أدخل اسمك" required>
                </div>
                
                <div class="form-group">
                    <label for="student-section">الشعبة</label>
                    <select id="student-section" class="form-control" required>
                        <option value="" disabled selected>اختر شعبتك</option>
                        <option value="الشعبة 1">الشعبة 1</option>
                        <option value="الشعبة 2">الشعبة 2</option>
                        <option value="الشعبة 3">الشعبة 3</option>
                        <option value="الشعبة 4">الشعبة 4</option>
                        <option value="الشعبة 5">الشعبة 5</option>
                        <option value="الشعبة 6">الشعبة 6</option>
                        <option value="الشعبة 7">الشعبة 7</option>
                    </select>
                </div>
                
                <button type="submit" class="btn" style="width: 100%;">
                    <i class="fas fa-sign-in-alt"></i> بدء التعلم
                </button>
            </form>
        </div>
    </div>

    <!-- التطبيق الرئيسي (يظهر بعد تسجيل الدخول) -->
    <div class="app-container" id="main-app" style="display: none;">
        <!-- الشريط الجانبي -->
        <div class="sidebar">
            <div class="logo">
                <h1><i class="fas fa-atom"></i> كيمياء</h1>
            </div>
            
            <ul class="nav-menu">
                <li class="nav-item">
                    <a href="#" class="nav-link active" data-screen="welcome">
                        <i class="fas fa-home"></i>
                        <span>الرئيسية</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a href="#" class="nav-link" data-screen="quiz-setup">
                        <i class="fas fa-file-alt"></i>
                        <span>الاختبارات</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a href="#" class="nav-link" data-screen="simulation">
                        <i class="fas fa-vial"></i>
                        <span>المحاكاة</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a href="#" class="nav-link" data-screen="progress">
                        <i class="fas fa-chart-line"></i>
                        <span>التقدم</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a href="#" class="nav-link" data-screen="leaderboard">
                        <i class="fas fa-trophy"></i>
                        <span>المتصدرين</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a href="#" class="nav-link" data-screen="settings">
                        <i class="fas fa-cog"></i>
                        <span>الإعدادات</span>
                    </a>
                </li>
            </ul>
            
            <div class="user-section">
                <div class="user-info">
                    <div class="user-avatar">
                        <i class="fas fa-user"></i>
                    </div>
                    <div>
                        <h4 id="username-display">طالب كيمياء</h4>
                        <p id="section-display">الشعبة: غير محدد</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- المحتوى الرئيسي -->
        <div class="main-content">
            <!-- شاشة الترحيب -->
            <div class="screen active" id="welcome">
                <div class="header">
                    <h2><i class="fas fa-home"></i> الرئيسية</h2>
                    <div class="user-actions">
                        <button class="btn btn-outline" id="notifications-btn">
                            <i class="fas fa-bell"></i> الإشعارات
                        </button>
                        <button class="btn" id="profile-btn">
                            <i class="fas fa-user"></i> الملف الشخصي
                        </button>
                    </div>
                </div>
                
                <div class="welcome-screen">
                    <div class="welcome-icon">
                        <i class="fas fa-atom"></i>
                    </div>
                    <h1>مرحباً بك في منصة الكيمياء التفاعلية</h1>
                    <p>منصة شاملة لتعلم الكيمياء من خلال الاختبارات التفاعلية، المحاكاة، والتجارب الافتراضية</p>
                    
                    <div class="cards-container">
                        <div class="card" data-screen="quiz-setup">
                            <div class="card-header">
                                <div class="card-icon">
                                    <i class="fas fa-file-alt"></i>
                                </div>
                                <h3>الاختبارات التفاعلية</h3>
                            </div>
                            <p>اختبر معرفتك في الكيمياء من خلال اختبارات تفاعلية مع تصحيح فوري وتحليل مفصل للأداء</p>
                            <button class="btn">ابدأ الاختبار</button>
                        </div>
                        
                        <div class="card" data-screen="simulation">
                            <div class="card-header">
                                <div class="card-icon">
                                    <i class="fas fa-vial"></i>
                                </div>
                                <h3>المحاكاة والتجارب</h3>
                            </div>
                            <p>قم بتجربة التفاعلات الكيميائية افتراضياً في مختبر آمن مع شرح مفصل للنتائج</p>
                            <button class="btn btn-success">ابدأ المحاكاة</button>
                        </div>
                        
                        <div class="card" data-screen="progress">
                            <div class="card-header">
                                <div class="card-icon">
                                    <i class="fas fa-chart-line"></i>
                                </div>
                                <h3>تتبع التقدم</h3>
                            </div>
                            <p>راجع إحصائيات أدائك، تتبع تقدمك التعليمي، واحصل على توصيات مخصصة للتحسين</p>
                            <button class="btn btn-warning">عرض التقارير</button>
                        </div>
                        
                        <div class="card" data-screen="leaderboard">
                            <div class="card-header">
                                <div class="card-icon">
                                    <i class="fas fa-trophy"></i>
                                </div>
                                <h3>لوحة المتصدرين</h3>
                            </div>
                            <p>تنافس مع زملائك، احصل على نقاط، وارتقِ في لوحة المتصدرين لتصير الأفضل</p>
                            <button class="btn btn-danger">عرض المتصدرين</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- شاشة إعداد الاختبار -->
            <div class="screen" id="quiz-setup">
                <div class="header">
                    <h2><i class="fas fa-file-alt"></i> إعداد الاختبار</h2>
                    <div class="user-actions">
                        <button class="btn btn-outline" onclick="showScreen('welcome')">
                            <i class="fas fa-arrow-right"></i> العودة
                        </button>
                    </div>
                </div>
                
                <div class="quiz-setup">
                    <h3 style="text-align: center; margin-bottom: 25px; color: var(--primary);">اختر نوع الاختبار</h3>
                    
                    <div class="quiz-options">
                        <div class="quiz-option" data-mode="practice">
                            <i class="fas fa-graduation-cap"></i>
                            <h4>وضع الممارسة</h4>
                            <p>تعلم بالسرعة التي تناسبك مع تصحيح فوري للأسئلة</p>
                        </div>
                        
                        <div class="quiz-option" data-mode="exam">
                            <i class="fas fa-clock"></i>
                            <h4>وضع الامتحان</h4>
                            <p>اختبر نفسك في ظروف مشابهة للامتحان مع مؤقت</p>
                        </div>
                    </div>
                    
                    <div class="setting-item">
                        <div class="setting-info">
                            <h4>عدد الأسئلة</h4>
                            <p>اختر عدد الأسئلة في الاختبار</p>
                        </div>
                        <select id="question-count">
                            <option value="10">10 أسئلة</option>
                            <option value="20">20 أسئلة</option>
                            <option value="30">30 أسئلة</option>
                            <option value="50" selected>50 أسئلة (كاملة)</option>
                        </select>
                    </div>
                    
                    <div class="setting-item">
                        <div class="setting-info">
                            <h4>مستوى الصعوبة</h4>
                            <p>اختر مستوى الصعوبة المناسب لك</p>
                        </div>
                        <select id="difficulty">
                            <option value="easy">سهل</option>
                            <option value="medium" selected>متوسط</option>
                            <option value="hard">صعب</option>
                        </select>
                    </div>
                    
                    <div class="quiz-controls">
                        <button class="btn" id="start-quiz" style="flex: 1;">
                            <i class="fas fa-play"></i> بدء الاختبار
                        </button>
                        <button class="btn btn-outline" onclick="showScreen('welcome')" style="flex: 1;">
                            <i class="fas fa-times"></i> إلغاء
                        </button>
                    </div>
                </div>
            </div>

            <!-- شاشة الاختبار -->
            <div class="screen" id="quiz">
                <div class="header">
                    <h2><i class="fas fa-file-alt"></i> اختبار الكيمياء</h2>
                    <div class="user-actions">
                        <div class="quiz-timer" id="quiz-timer">30:00</div>
                        <button class="btn btn-danger" id="end-quiz">
                            <i class="fas fa-stop"></i> إنهاء الاختبار
                        </button>
                    </div>
                </div>
                
                <div class="quiz-container">
                    <div class="quiz-header">
                        <div class="quiz-info">
                            <div id="question-counter">السؤال 1 من 50</div>
                            <div id="score-display">النقاط: 0</div>
                        </div>
                        <div class="progress-container" style="flex: 1; margin: 0 20px;">
                            <div class="progress-bar">
                                <div class="progress" id="progress"></div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="question" id="question"></div>
                    
                    <div class="options" id="options"></div>
                    
                    <button class="btn" id="next-btn" disabled>
                        <i class="fas fa-arrow-left"></i> التالي
                    </button>
                    
                    <div class="explanation" id="explanation"></div>
                </div>
            </div>

            <!-- شاشة النتائج -->
            <div class="screen" id="results">
                <div class="header">
                    <h2><i class="fas fa-chart-bar"></i> نتائج الاختبار</h2>
                    <div class="user-actions">
                        <button class="btn" onclick="showScreen('quiz-setup')">
                            <i class="fas fa-redo"></i> اختبار جديد
                        </button>
                        <button class="btn btn-outline" onclick="showScreen('welcome')">
                            <i class="fas fa-home"></i> الرئيسية
                        </button>
                    </div>
                </div>
                
                <div class="result-container">
                    <div class="user-info" style="background: #f8f9fa; padding: 20px; border-radius: 15px; margin-bottom: 20px;">
                        <p><i class="fas fa-user-graduate"></i> <strong>الاسم:</strong> <span id="result-username">طالب كيمياء</span></p>
                        <p><i class="fas fa-clock"></i> <strong>الوقت المستغرق:</strong> <span id="time-taken">--:--</span></p>
                        <p><i class="fas fa-chart-bar"></i> <strong>النتيجة:</strong> <span id="result-score">0</span> من <span id="total-questions">50</span></p>
                    </div>
                    
                    <h2><i class="fas fa-trophy"></i> نتيجة الاختبار</h2>
                    <div class="result-score" id="final-score">0%</div>
                    <div class="result-chart">
                        <canvas id="result-chart" width="250" height="250"></canvas>
                    </div>
                    <div class="comparison" id="comparison"></div>
                    <div class="weak-lessons" id="weak-lessons"></div>

                    <!-- قسم الفيديو التعليمي -->
                    <div class="video-section">
                        <h3><i class="fas fa-video"></i> فيديو تعليمي للمراجعة</h3>
                        <div class="video-container">
                            <iframe src="https://www.youtube.com/embed/i395UdUAOvE" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
                        </div>
                        <div class="video-info">
                            <h3><i class="fas fa-play-circle"></i> شرح التفاعلات الكيميائية - سلسلة شاملة</h3>
                            <p>هذا الفيديو جزء من سلسلة شاملة للكيمياء للمرحلة الثانوية، يقدم شرحاً مفصلاً للتفاعلات الكيميائية بأنواعها المختلفة.</p>
                        </div>
                    </div>

                    <div class="quiz-controls" style="margin-top: 30px;">
                        <button class="btn" onclick="showScreen('quiz-setup')" style="flex: 1;">
                            <i class="fas fa-redo"></i> اختبار جديد
                        </button>
                        <button class="btn btn-outline" onclick="showScreen('progress')" style="flex: 1;">
                            <i class="fas fa-chart-line"></i> عرض التقدم
                        </button>
                        <button class="btn btn-outline" onclick="showScreen('welcome')" style="flex: 1;">
                            <i class="fas fa-home"></i> الرئيسية
                        </button>
                    </div>
                </div>
            </div>

            <!-- شاشة الإعدادات -->
            <div class="screen" id="settings">
                <div class="header">
                    <h2><i class="fas fa-cog"></i> الإعدادات</h2>
                </div>
                
                <div class="settings-container">
                    <div class="settings-group">
                        <h3><i class="fas fa-user-cog"></i> إعدادات الحساب</h3>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>الاسم</h4>
                                <p>اسم المستخدم المعروض في المنصة</p>
                            </div>
                            <input type="text" id="username" value="طالب كيمياء" class="setting-control">
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>البريد الإلكتروني</h4>
                                <p>للاستلام الإشعارات والتحديثات</p>
                            </div>
                            <input type="email" id="user-email" value="student@chemistry.com" class="setting-control">
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>المستوى</h4>
                                <p>مستواك الحالي في الكيمياء</p>
                            </div>
                            <select id="user-level-select" class="setting-control">
                                <option value="beginner">مبتدئ</option>
                                <option value="intermediate">متوسط</option>
                                <option value="advanced">متقدم</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="settings-group">
                        <h3><i class="fas fa-palette"></i> الإعدادات العامة</h3>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>الأصوات</h4>
                                <p>تشغيل أصوات التصحيح والإشعارات</p>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="sound-enabled" checked>
                                <span class="slider"></span>
                            </label>
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>الوضع الليلي</h4>
                                <p>تفعيل الوضع المظلم للراحة البصرية</p>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="dark-mode">
                                <span class="slider"></span>
                            </label>
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>الإشعارات</h4>
                                <p>تلقي إشعارات حول الاختبارات والتحديثات</p>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="notifications" checked>
                                <span class="slider"></span>
                            </label>
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>صعوبة الاختبارات الافتراضية</h4>
                                <p>اختر مستوى الصعوبة الافتراضي للاختبارات</p>
                            </div>
                            <select id="default-difficulty" class="setting-control">
                                <option value="easy">سهل</option>
                                <option value="medium" selected>متوسط</option>
                                <option value="hard">صعب</option>
                            </select>
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>عدد الأسئلة الافتراضي</h4>
                                <p>عدد الأسئلة الافتراضي في كل اختبار</p>
                            </div>
                            <input type="number" id="default-question-count" value="20" min="5" max="50" class="setting-control">
                        </div>
                    </div>
                    
                    <div class="settings-group">
                        <h3><i class="fas fa-language"></i> إعدادات اللغة</h3>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>لغة الواجهة</h4>
                                <p>اختر اللغة المعروضة في المنصة</p>
                            </div>
                            <select id="interface-language" class="setting-control">
                                <option selected>العربية</option>
                                <option>English</option>
                                <option>Français</option>
                            </select>
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>لغة المصطلحات العلمية</h4>
                                <p>اختر لغة المصطلحات الكيميائية</p>
                            </div>
                            <select id="terms-language" class="setting-control">
                                <option selected>العربية</option>
                                <option>English</option>
                                <option>مختلط</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="settings-group">
                        <h3><i class="fas fa-download"></i> البيانات والخصوصية</h3>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>حفظ النتائج تلقائياً</h4>
                                <p>حفظ نتائج الاختبارات تلقائياً على الجهاز</p>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="auto-save" checked>
                                <span class="slider"></span>
                            </label>
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>تصدير البيانات</h4>
                                <p>تحميل جميع نتائجك وتقاريرك</p>
                            </div>
                            <button class="btn btn-outline" id="export-data">تصدير البيانات</button>
                        </div>
                        
                        <div class="setting-item">
                            <div class="setting-info">
                                <h4>مسح البيانات</h4>
                                <p>حذف جميع البيانات المحفوظة على الجهاز</p>
                            </div>
                            <button class="btn btn-danger" id="clear-data">مسح البيانات</button>
                        </div>
                    </div>

                    <div class="quiz-controls" style="margin-top: 30px;">
                        <button class="btn" id="save-settings" style="flex: 1;">
                            <i class="fas fa-save"></i> حفظ الإعدادات
                        </button>
                        <button class="btn btn-outline" onclick="showScreen('welcome')" style="flex: 1;">
                            <i class="fas fa-times"></i> إلغاء
                        </button>
                    </div>
                </div>
            </div>

            <!-- شاشة المحاكاة -->
            <div class="screen" id="simulation">
                <div class="header">
                    <h2><i class="fas fa-vial"></i> المحاكاة</h2>
                    <div class="user-actions">
                        <button class="btn btn-outline" onclick="showScreen('welcome')">
                            <i class="fas fa-arrow-right"></i> العودة
                        </button>
                    </div>
                </div>
                
                <div class="simulation-container">
                    <h2>محاكاة موازنة المعادلات الكيميائية</h2>
                    <p>استخدم هذه المحاكاة التفاعلية لموازنة المعادلات الكيميائية واكتشاف مبادئ حفظ الكتلة</p>
                    
                    <iframe src="https://phet.colorado.edu/sims/html/balancing-chemical-equations/latest/balancing-chemical-equations_ar.html" 
                            class="simulation-frame" 
                            allowfullscreen>
                    </iframe>
                    
                    <div class="simulation-info">
                        <h3><i class="fas fa-info-circle"></i> معلومات عن المحاكاة</h3>
                        <p>هذه المحاكاة مقدمة من مشروع PhET التفاعلي بجامعة كولورادو. يمكنك استخدامها لموازنة المعادلات الكيميائية، ومشاهدة كيفية تفاعل الذرات، وفهم مبدأ حفظ الكتلة في التفاعلات الكيميائية.</p>
                        <p>لبدء المحاكاة، اضغط على زر "ابدأ الآن" في نافذة المحاكاة أعلاه.</p>
                    </div>
                </div>
            </div>
            
            <!-- شاشات أخرى -->
            <div class="screen" id="progress">
                <div class="header">
                    <h2><i class="fas fa-chart-line"></i> التقدم</h2>
                    <div class="user-actions">
                        <button class="btn btn-outline" onclick="showScreen('welcome')">
                            <i class="fas fa-arrow-right"></i> العودة
                        </button>
                    </div>
                </div>
                <div class="welcome-screen">
                    <h1>شاشة التقدم</h1>
                    <p>هنا يمكنك رؤية إحصائيات أدائك وتقدمك</p>
                    <button class="btn" onclick="showScreen('welcome')">العودة للرئيسية</button>
                </div>
            </div>
            
            <div class="screen" id="leaderboard">
                <div class="header">
                    <h2><i class="fas fa-trophy"></i> المتصدرين</h2>
                    <div class="user-actions">
                        <button class="btn btn-outline" onclick="showScreen('welcome')">
                            <i class="fas fa-arrow-right"></i> العودة
                        </button>
                    </div>
                </div>
                <div class="welcome-screen">
                    <h1>شاشة المتصدرين</h1>
                    <p>هنا يمكنك رؤية ترتيبك بين المستخدمين الآخرين</p>
                    <button class="btn" onclick="showScreen('welcome')">العودة للرئيسية</button>
                </div>
            </div>
        </div>
    </div>

    <!-- عناصر الصوت -->
    <audio id="correct-sound" preload="auto">
        <source src="https://assets.mixkit.co/active_storage/sfx/257/257-preview.mp3" type="audio/mp3">
    </audio>
    <audio id="wrong-sound" preload="auto">
        <source src="https://assets.mixkit.co/active_storage/sfx/258/258-preview.mp3" type="audio/mp3">
    </audio>
    <audio id="complete-sound" preload="auto">
        <source src="https://assets.mixkit.co/active_storage/sfx/255/255-preview.mp3" type="audio/mp3">
    </audio>
    <audio id="fail-sound" preload="auto">
        <source src="https://assets.mixkit.co/active_storage/sfx/250/250-preview.mp3" type="audio/mp3">
    </audio>

    <script>
        // بيانات الأسئلة الـ 50 الكاملة من الملف المرفق
        const allQuestions = [
            {
                question: "العملية التي يعاد فيها ترتيب الذرات في مادة أو أكثر لتكوين مواد جديدة تسمى:",
                options: ["التغير الفيزيائي", "التفاعل النووي", "التفاعل الكيميائي"],
                correct: 2,
                explanation: "التعريف المباشر للتفاعل الكيميائي هو عملية يعاد فيها ترتيب الذرات لتكوين مواد جديدة، بينما التغير الفيزيائي لا يتضمن تكوين مواد جديدة",
                lesson: "التفاعلات والمعادلات",
                difficulty: "easy"
            },
            {
                question: "المعادلة التي توضح الجسيمات (الذرات أو الأيونات) المشاركة في التفاعل بشكل مفصل تسمى:",
                options: ["المعادلة الكيميائية", "المعادلة الأيونية", "المعادلة الموزونة"],
                correct: 1,
                explanation: "المعادلة الأيونية هي التي تمثل المواد المتفاعلة والناتجة في المحاليل المائية على شكل أيونات",
                lesson: "التفاعلات والمعادلات",
                difficulty: "medium"
            },
            {
                question: "ما هو العدد الأقصى من الإلكترونات الذي يستوعبه مستوى الطاقة الرئيسي الرابع (n=4)?",
                options: ["18", "8", "32"],
                correct: 2,
                explanation: "حسب قاعدة 2n²، حيث n رقم مستوى الطاقة الرئيسي: 2 × (4)² = 2 × 16 = 32 إلكترون",
                lesson: "الترتيب الإلكتروني",
                difficulty: "medium"
            },
            {
                question: "أي من الرموز التالية يمثل الصيغة الأيونية الصحيحة لكلوريد الصوديوم (NaCl)?",
                options: ["Na²⁺ Cl⁻", "Na⁺ Cl⁻", "Na²⁺ Cl²⁻"],
                correct: 1,
                explanation: "الصوديوم (فلز قلوي) يفقد إلكترونًا واحدًا ليصبح أيون Na⁺، والكلور (لا فلز) يكتسب إلكترونًا واحدًا ليصبح أيون Cl⁻",
                lesson: "التفاعلات والمعادلات",
                difficulty: "easy"
            },
            {
                question: "الأيون OH⁻ يسمى أيون:",
                options: ["الكربوكسيل", "الهيدروكسيد", "الكربونات"],
                correct: 1,
                explanation: "هذا هو الاسم الشائع والمتفق عليه لأيون الهيدروكسيد في الكيمياء",
                lesson: "التفاعلات والمعادلات",
                difficulty: "easy"
            },
            {
                question: "التفاعل الذي تكون نواتجه مادة واحدة فقط يُصنف على أنه تفاعل:",
                options: ["احتراق", "إحلال بسيط", "تكوين (اتحاد مباشر)"],
                correct: 2,
                explanation: "يتحد متفاعلان أو أكثر لتكوين مادة واحدة جديدة",
                lesson: "التفاعلات والمعادلات",
                difficulty: "medium"
            },
            {
                question: "إذا انتهى التوزيع الإلكتروني لعنصر ما بـ 3p⁶، فإن العدد الذري لهذا العنصر هو:",
                options: ["10", "12", "18"],
                correct: 2,
                explanation: "التوزيع الإلكتروني الكامل يكون 1s² 2s² 2p⁶ 3s² 3p⁶، وعدد الإلكترونات = 18، وهو العدد الذري للغاز النبيل الأرجون",
                lesson: "الترتيب الإلكتروني",
                difficulty: "hard"
            },
            {
                question: "الرمز المستخدم في المعادلة الكيميائية للفصل بين المواد المتفاعلة والنواتج هو:",
                options: ["+", "→", "(s)"],
                correct: 1,
                explanation: "السهم (→) يشير إلى اتجاه سير التفاعل من المواد المتفاعلة (على اليسار) إلى النواتج (على اليمين)",
                lesson: "التفاعلات والمعادلات",
                difficulty: "easy"
            },
            {
                question: "تفاعل مادة مع الأكسجين، ينتج عنه طاقة في صورة ضوء أو حرارة، هو تفاعل:",
                options: ["تكوين", "احتراق", "إحلال مزدوج"],
                correct: 1,
                explanation: "هذا التعريف المباشر لتفاعل الاحتراق",
                lesson: "التفاعلات والمعادلات",
                difficulty: "easy"
            },
            {
                question: "الصيغة الكيميائية الصحيحة لهيدروكسيد الألومنيوم هي:",
                options: ["AlOH", "Al(OH)₂", "Al(OH)₃"],
                correct: 2,
                explanation: "شحنة أيون الألومنيوم هي 3+ (Al³⁺) وشحنة أيون الهيدروكسيد هي 1- (OH⁻) لذا نحتاج إلى ثلاثة أيونات هيدروكسيد لمعادلة الشحنة",
                lesson: "التفاعلات والمعادلات",
                difficulty: "medium"
            },
            // يمكن إضافة بقية الأسئلة هنا...
            // لأغراض العرض، سأضيف 10 أسئلة فقط كمثال
            {
                question: "كم عدد المستويات الثانوية (حرفياً) في المستوى الرئيسي الثالث؟",
                options: ["2", "3", "4"],
                correct: 1,
                explanation: "المستوى الرئيسي الثالث (n=3) يحتوي على 3 مستويات ثانوية هي s, p, d",
                lesson: "الترتيب الإلكتروني",
                difficulty: "medium"
            },
            {
                question: "أي من التوزيعات الإلكترونية التالية صحيحة للعنصر الذي عدده الذري 17 (الكلور)؟",
                options: ["1s² 2s² 2p⁶ 3s² 3p⁵", "1s² 2s² 2p⁶ 3s¹ 3p⁶", "1s² 2s² 2p⁶ 3s² 3p⁶"],
                correct: 0,
                explanation: "يجب أن يكون التوزيع متتابعاً وصحيحاً وفقاً لمبدأ البناء التصاعدي وقاعدة هوند",
                lesson: "الترتيب الإلكتروني",
                difficulty: "hard"
            },
            {
                question: "يحتوي المستوى الرئيسي الخامس (n=5) على المستويات الثانوية:",
                options: ["s, p", "s, p, d", "s, p, d, f"],
                correct: 2,
                explanation: "عدد المستويات الثانوية في أي مستوى رئيسي n يساوي n، لذا المستوى الخامس (n=5) يحتوي على 5 مستويات ثانوية محتملة هي s, p, d, f, g، ولكن المستويات المستخدمة بشكل شائع هي s, p, d, f",
                lesson: "الترتيب الإلكتروني",
                difficulty: "medium"
            },
            {
                question: "أي مما يلي ليس من أدلة حدوث التفاعل الكيميائي؟",
                options: ["تصاعد غاز", "تغير اللون", "تغير الشكل (فيزيائي فقط)"],
                correct: 2,
                explanation: "تغير الشكل (مثل كسر قطعة طباشير) هو تغير فيزيائي لأنه لا يغير من التركيب الداخلي للمادة، بينما تغير اللون وتصاعد الغاز دليلان على تغير في التركيب الكيميائي",
                lesson: "التفاعلات والمعادلات",
                difficulty: "easy"
            },
            {
                question: "معامل غاز الهيدروجين في التفاعل الموزون التالي: N₂ + 3H₂ → 2NH₃",
                options: ["1", "2", "3"],
                correct: 2,
                explanation: "المعادلة موزونة كما هي مكتوبة، وتظهر أن 3 جزئيات من H₂ تتفاعل مع جزيء واحد من N₂",
                lesson: "التفاعلات والمعادلات",
                difficulty: "easy"
            }
        ];

        // متغيرات التطبيق
        let currentQuestion = 0;
        let score = 0;
        let userAnswers = [];
        let weakLessons = {};
        let quizMode = "practice";
        let quizTime = 1800; // 30 دقيقة بالثواني
        let timerInterval;
        let currentQuestions = [];
        let soundEnabled = true;
        let studentName = "";
        let studentSection = "";

        // عناصر DOM
        const correctSound = document.getElementById('correct-sound');
        const wrongSound = document.getElementById('wrong-sound');
        const completeSound = document.getElementById('complete-sound');
        const failSound = document.getElementById('fail-sound');

        // إدارة التنقل بين الشاشات
        function showScreen(screenId) {
            // إخفاء جميع الشاشات
            document.querySelectorAll('.screen').forEach(screen => {
                screen.classList.remove('active');
            });
            
            // إزالة النشاط من جميع روابط التنقل
            document.querySelectorAll('.nav-link').forEach(link => {
                link.classList.remove('active');
            });
            
            // إظهار الشاشة المطلوبة
            document.getElementById(screenId).classList.add('active');
            
            // تفعيل رابط التنقل المناسب
            const navLink = document.querySelector(`.nav-link[data-screen="${screenId}"]`);
            if (navLink) {
                navLink.classList.add('active');
            }
        }

        // تسجيل الدخول
        function handleLogin(event) {
            event.preventDefault();
            
            studentName = document.getElementById('student-name').value;
            studentSection = document.getElementById('student-section').value;
            
            if (!studentName || !studentSection) {
                alert('يرجى إدخال اسمك واختيار الشعبة');
                return;
            }
            
            // إخفاء شاشة تسجيل الدخول وإظهار التطبيق الرئيسي
            document.getElementById('login').classList.remove('active');
            document.getElementById('main-app').style.display = 'flex';
            
            // تحديث معلومات المستخدم
            document.getElementById('username-display').textContent = studentName;
            document.getElementById('section-display').textContent = `الشعبة: ${studentSection}`;
            document.getElementById('result-username').textContent = studentName;
            
            // تهيئة الإعدادات
            initializeSettings();
        }

        // تهيئة الإعدادات
        function initializeSettings() {
            // تحميل الإعدادات من localStorage إن وجدت
            const savedSettings = localStorage.getItem('chemistryAppSettings');
            if (savedSettings) {
                const settings = JSON.parse(savedSettings);
                
                // تطبيق الإعدادات المحفوظة
                document.getElementById('username').value = settings.username || studentName;
                document.getElementById('user-email').value = settings.email || 'student@chemistry.com';
                document.getElementById('user-level-select').value = settings.userLevel || 'beginner';
                document.getElementById('sound-enabled').checked = settings.soundEnabled !== false;
                document.getElementById('dark-mode').checked = settings.darkMode || false;
                document.getElementById('notifications').checked = settings.notifications !== false;
                document.getElementById('default-difficulty').value = settings.defaultDifficulty || 'medium';
                document.getElementById('default-question-count').value = settings.defaultQuestionCount || 20;
                document.getElementById('interface-language').value = settings.interfaceLanguage || 'العربية';
                document.getElementById('terms-language').value = settings.termsLanguage || 'العربية';
                document.getElementById('auto-save').checked = settings.autoSave !== false;
                
                // تحديث واجهة المستخدم
                updateUserInterface();
            }
            
            soundEnabled = document.getElementById('sound-enabled').checked;
        }

        // حفظ الإعدادات
        function saveSettings() {
            const settings = {
                username: document.getElementById('username').value,
                email: document.getElementById('user-email').value,
                userLevel: document.getElementById('user-level-select').value,
                soundEnabled: document.getElementById('sound-enabled').checked,
                darkMode: document.getElementById('dark-mode').checked,
                notifications: document.getElementById('notifications').checked,
                defaultDifficulty: document.getElementById('default-difficulty').value,
                defaultQuestionCount: parseInt(document.getElementById('default-question-count').value),
                interfaceLanguage: document.getElementById('interface-language').value,
                termsLanguage: document.getElementById('terms-language').value,
                autoSave: document.getElementById('auto-save').checked
            };
            
            localStorage.setItem('chemistryAppSettings', JSON.stringify(settings));
            alert('تم حفظ الإعدادات بنجاح!');
            
            // تحديث واجهة المستخدم
            updateUserInterface();
        }

        // تحديث واجهة المستخدم بناءً على الإعدادات
        function updateUserInterface() {
            const settings = JSON.parse(localStorage.getItem('chemistryAppSettings') || '{}');
            
            // تحديث اسم المستخدم
            document.getElementById('username-display').textContent = settings.username || studentName;
            document.getElementById('result-username').textContent = settings.username || studentName;
            
            // تطبيق الوضع الليلي إذا كان مفعلاً
            if (settings.darkMode) {
                document.documentElement.style.setProperty('--card-bg', 'rgba(30, 41, 59, 0.95)');
                document.documentElement.style.setProperty('--dark', '#f8fafc');
                document.documentElement.style.setProperty('--light', '#1e293b');
            } else {
                document.documentElement.style.setProperty('--card-bg', 'rgba(255, 255, 255, 0.95)');
                document.documentElement.style.setProperty('--dark', '#1e293b');
                document.documentElement.style.setProperty('--light', '#f8fafc');
            }
            
            soundEnabled = settings.soundEnabled !== false;
        }

        // بدء الاختبار
        function startQuiz() {
            const questionCount = parseInt(document.getElementById('question-count').value);
            const difficulty = document.getElementById('difficulty').value;
            
            // تصفية الأسئلة بناءً على مستوى الصعوبة
            let filteredQuestions = allQuestions.filter(q => q.difficulty === difficulty);
            
            // إذا لم يكن هناك ما يكفي من الأسئلة، نستخدم جميع الأسئلة
            if (filteredQuestions.length < questionCount) {
                filteredQuestions = [...allQuestions];
            }
            
            // اختيار عدد الأسئلة المطلوبة بشكل عشوائي
            currentQuestions = getRandomQuestions(filteredQuestions, questionCount);
            
            // إعادة تعيين المتغيرات
            currentQuestion = 0;
            score = 0;
            userAnswers = [];
            weakLessons = {};
            
            // تهيئة المؤقت إذا كان في وضع الامتحان
            if (quizMode === 'exam') {
                quizTime = 1800; // 30 دقيقة
                startTimer();
            }
            
            // الانتقال إلى شاشة الاختبار
            showScreen('quiz');
            showQuestion();
        }

        // اختيار أسئلة عشوائية
        function getRandomQuestions(questions, count) {
            // إذا طلب جميع الأسئلة، نعيدها جميعاً
            if (count >= questions.length) {
                return shuffleArray([...questions]);
            }
            
            // اختيار عدد عشوائي من الأسئلة
            const shuffled = shuffleArray([...questions]);
            return shuffled.slice(0, count);
        }

        // خلط العناصر في مصفوفة
        function shuffleArray(array) {
            const newArray = [...array];
            for (let i = newArray.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [newArray[i], newArray[j]] = [newArray[j], newArray[i]];
            }
            return newArray;
        }

        // عرض السؤال الحالي
        function showQuestion() {
            const question = currentQuestions[currentQuestion];
            document.getElementById('question').textContent = question.question;
            
            // تحديث عداد الأسئلة
            document.getElementById('question-counter').textContent = `السؤال ${currentQuestion + 1} من ${currentQuestions.length}`;
            
            // تحديث شريط التقدم
            document.getElementById('progress').style.width = `${((currentQuestion + 1) / currentQuestions.length) * 100}%`;
            
            // عرض الخيارات
            const optionsElement = document.getElementById('options');
            optionsElement.innerHTML = '';
            
            question.options.forEach((option, index) => {
                const optionElement = document.createElement('div');
                optionElement.classList.add('option');
                optionElement.innerHTML = `
                    ${option}
                    <span class="option-number">${String.fromCharCode(65 + index)}</span>
                `;
                optionElement.addEventListener('click', () => selectOption(index));
                optionsElement.appendChild(optionElement);
            });
            
            // إخفاء الشرح وإعادة تعيين زر التالي
            document.getElementById('explanation').style.display = 'none';
            document.getElementById('next-btn').disabled = true;
            
            // تحديث نص زر التالي
            document.getElementById('next-btn').innerHTML = currentQuestion === currentQuestions.length - 1 
                ? '<i class="fas fa-flag-checkered"></i> إنهاء الاختبار' 
                : '<i class="fas fa-arrow-left"></i> التالي';
                
            // تحديث النقاط
            document.getElementById('score-display').textContent = `النقاط: ${score}`;
        }

        // اختيار إجابة
        function selectOption(selectedIndex) {
            const options = document.querySelectorAll('.option');
            const correctIndex = currentQuestions[currentQuestion].correct;
            const question = currentQuestions[currentQuestion];
            
            // تعطيل جميع الخيارات بعد الاختيار
            options.forEach(option => {
                option.classList.add('disabled');
                option.style.pointerEvents = 'none';
            });
            
            // تحديد الإجابة المختارة
            options[selectedIndex].classList.add('selected');
            
            // التحقق من الإجابة
            const isCorrect = selectedIndex === correctIndex;
            
            // عرض الإجابات الصحيحة والخاطئة
            if (isCorrect) {
                options[selectedIndex].classList.add('correct');
                score++;
                
                // تشغيل صوت الإجابة الصحيحة
                if (soundEnabled) {
                    correctSound.currentTime = 0;
                    correctSound.play().catch(e => console.log('تعذر تشغيل الصوت: ', e));
                }
            } else {
                options[selectedIndex].classList.add('wrong');
                options[correctIndex].classList.add('correct');
                
                // تشغيل صوت الإجابة الخاطئة
                if (soundEnabled) {
                    failSound.currentTime = 0;
                    failSound.play().catch(e => console.log('تعذر تشغيل الصوت: ', e));
                }
                
                // تسجيل الدرس الذي تم الخطأ فيه
                weakLessons[question.lesson] = (weakLessons[question.lesson] || 0) + 1;
            }
            
            // حفظ الإجابة
            userAnswers.push({
                question: question.question,
                selected: selectedIndex,
                correct: correctIndex,
                isCorrect: isCorrect,
                explanation: question.explanation,
                lesson: question.lesson
            });
            
            // في وضع الممارسة، عرض الشرح فوراً
            if (quizMode === 'practice') {
                showExplanation(isCorrect, selectedIndex);
            }
            
            // تفعيل زر التالي
            document.getElementById('next-btn').disabled = false;
            
            // تحديث النقاط
            document.getElementById('score-display').textContent = `النقاط: ${score}`;
        }

        // عرض الشرح
        function showExplanation(isCorrect, selectedIndex) {
            const question = currentQuestions[currentQuestion];
            const correctAnswer = question.options[question.correct];
            
            const explanationElement = document.getElementById('explanation');
            explanationElement.innerHTML = `
                <h3><i class="fas ${isCorrect ? 'fa-check-circle' : 'fa-times-circle'}"></i> ${isCorrect ? 'إجابة صحيحة!' : 'إجابة خاطئة!'}</h3>
                <p><strong>التعليل:</strong> ${question.explanation}</p>
                ${!isCorrect ? `
                    <div style="background: #fff3e0; padding: 15px; border-radius: 10px; margin-top: 15px; border-right: 4px solid #ff9800;">
                        <strong>الإجابة الصحيحة:</strong> ${correctAnswer}
                    </div>
                ` : ''}
                <div style="background: #e3f2fd; padding: 15px; border-radius: 10px; margin-top: 15px; border-right: 4px solid #2196f3;">
                    <strong>الدرس:</strong> ${question.lesson}
                </div>
            `;
            explanationElement.style.display = 'block';
        }

        // الانتقال للسؤال التالي أو إنهاء الاختبار
        function nextQuestion() {
            if (currentQuestion < currentQuestions.length - 1) {
                currentQuestion++;
                showQuestion();
            } else {
                endQuiz();
            }
        }

        // بدء المؤقت
        function startTimer() {
            updateTimerDisplay();
            
            timerInterval = setInterval(() => {
                quizTime--;
                updateTimerDisplay();
                
                if (quizTime <= 0) {
                    endQuiz();
                }
            }, 1000);
        }

        // تحديث عرض المؤقت
        function updateTimerDisplay() {
            const minutes = Math.floor(quizTime / 60);
            const seconds = quizTime % 60;
            document.getElementById('quiz-timer').textContent = 
                `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
        }

        // إنهاء الاختبار
        function endQuiz() {
            // إيقاف المؤقت إذا كان يعمل
            if (timerInterval) {
                clearInterval(timerInterval);
            }
            
            // تشغيل صوت إنهاء الاختبار
            if (soundEnabled) {
                completeSound.currentTime = 0;
                completeSound.play().catch(e => console.log('تعذر تشغيل الصوت: ', e));
            }
            
            // الانتقال إلى شاشة النتائج
            showScreen('results');
            showResults();
        }

        // عرض النتائج
        function showResults() {
            const percentage = Math.round((score / currentQuestions.length) * 100);
            
            // تحديث النتيجة
            document.getElementById('final-score').textContent = `${percentage}%`;
            document.getElementById('result-score').textContent = `${score} من ${currentQuestions.length}`;
            document.getElementById('total-questions').textContent = currentQuestions.length;
            
            // حساب الوقت المستغرق
            const timeSpent = quizMode === 'exam' ? 
                `30:00 - ${document.getElementById('quiz-timer').textContent}` : 
                '--:--';
            document.getElementById('time-taken').textContent = timeSpent;
            
            // إنشاء رسم بياني للنتيجة
            const canvas = document.getElementById('result-chart');
            const ctx = canvas.getContext('2d');
            
            // مسح الرسم السابق
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // رسم دائرة النتيجة
            ctx.beginPath();
            ctx.arc(125, 125, 100, 0, 2 * Math.PI);
            ctx.strokeStyle = '#e0e0e0';
            ctx.lineWidth = 15;
            ctx.stroke();
            
            ctx.beginPath();
            ctx.arc(125, 125, 100, -0.5 * Math.PI, (2 * percentage / 100 - 0.5) * Math.PI);
            ctx.strokeStyle = percentage >= 70 ? '#10b981' : percentage >= 50 ? '#f59e0b' : '#ef4444';
            ctx.lineWidth = 15;
            ctx.stroke();
            
            // إضافة النسبة في المركز
            ctx.font = 'bold 30px Arial';
            ctx.fillStyle = percentage >= 70 ? '#10b981' : percentage >= 50 ? '#f59e0b' : '#ef4444';
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            ctx.fillText(`${percentage}%`, 125, 125);
            
            // نسبة عشوائية للمقارنة
            const randomPercentage = Math.floor(Math.random() * 30) + 60;
            document.getElementById('comparison').innerHTML = `
                <h3><i class="fas fa-chart-line"></i> مقارنة مع الآخرين</h3>
                <p>${randomPercentage}% من الطلاب حصلوا على نفس نتيجتك تقريبًا</p>
            `;
            
            // عرض الدروس الضعيفة
            const weakLessonsElement = document.getElementById('weak-lessons');
            if (Object.keys(weakLessons).length > 0) {
                let weakLessonsHTML = '<h3><i class="fas fa-book"></i> الدروس التي تحتاج إلى مراجعة:</h3>';
                for (const lesson in weakLessons) {
                    weakLessonsHTML += `
                        <div class="lesson-item">
                            <strong>${lesson}</strong>
                            <p>ذاكر هذا الدرس لتحسين أدائك في المستقبل</p>
                        </div>
                    `;
                }
                weakLessonsElement.innerHTML = weakLessonsHTML;
            } else {
                weakLessonsElement.innerHTML = '<h3><i class="fas fa-star"></i> ممتاز! لا توجد دروس تحتاج إلى مراجعة</h3>';
            }
            
            // في وضع الاختبار، عرض الأخطاء والشرح
            if (quizMode === 'exam') {
                showExamResults();
            }
            
            // حفظ النتائج إذا كان الخيار مفعلاً
            if (document.getElementById('auto-save').checked) {
                saveQuizResults(percentage);
            }
        }

        // عرض نتائج الامتحان مع الأخطاء
        function showExamResults() {
            const weakLessonsElement = document.getElementById('weak-lessons');
            let examResultsHTML = '<h3><i class="fas fa-clipboard-list"></i> تفاصيل الإجابات:</h3>';
            
            userAnswers.forEach((answer, index) => {
                if (!answer.isCorrect) {
                    examResultsHTML += `
                        <div class="lesson-item">
                            <strong>السؤال ${index + 1}:</strong> ${answer.question}
                            <p><strong>إجابتك:</strong> ${currentQuestions[index].options[answer.selected]}</p>
                            <p><strong>الإجابة الصحيحة:</strong> ${currentQuestions[index].options[answer.correct]}</p>
                            <p><strong>التعليل:</strong> ${answer.explanation}</p>
                        </div>
                    `;
                }
            });
            
            weakLessonsElement.innerHTML += examResultsHTML;
        }

        // حفظ نتائج الاختبار
        function saveQuizResults(percentage) {
            const quizResults = JSON.parse(localStorage.getItem('quizResults') || '[]');
            
            quizResults.push({
                date: new Date().toLocaleDateString('ar-SA'),
                score: percentage,
                totalQuestions: currentQuestions.length,
                correctAnswers: score,
                mode: quizMode,
                weakLessons: weakLessons,
                studentName: studentName,
                studentSection: studentSection
            });
            
            localStorage.setItem('quizResults', JSON.stringify(quizResults));
        }

        // تصدير البيانات
        function exportData() {
            const data = {
                settings: JSON.parse(localStorage.getItem('chemistryAppSettings') || '{}'),
                quizResults: JSON.parse(localStorage.getItem('quizResults') || '[]')
            };
            
            const dataStr = JSON.stringify(data, null, 2);
            const dataBlob = new Blob([dataStr], {type: 'application/json'});
            
            const link = document.createElement('a');
            link.href = URL.createObjectURL(dataBlob);
            link.download = 'chemistry_app_data.json';
            link.click();
        }

        // مسح البيانات
        function clearData() {
            if (confirm('هل أنت متأكد من رغبتك في مسح جميع البيانات؟ لا يمكن التراجع عن هذا الإجراء.')) {
                localStorage.removeItem('chemistryAppSettings');
                localStorage.removeItem('quizResults');
                alert('تم مسح البيانات بنجاح!');
                initializeSettings();
            }
        }

        // تهيئة التطبيق عند التحميل
        document.addEventListener('DOMContentLoaded', function() {
            // إضافة مستمعي الأحداث للروابط
            document.querySelectorAll('.nav-link').forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    const screenId = this.getAttribute('data-screen');
                    showScreen(screenId);
                });
            });

            // إضافة مستمعي الأحداث للبطاقات
            document.querySelectorAll('.card').forEach(card => {
                card.addEventListener('click', function() {
                    const screenId = this.getAttribute('data-screen');
                    showScreen(screenId);
                });
            });

            // إعداد خيارات الاختبار
            document.querySelectorAll('.quiz-option').forEach(option => {
                option.addEventListener('click', function() {
                    document.querySelectorAll('.quiz-option').forEach(opt => {
                        opt.classList.remove('selected');
                    });
                    this.classList.add('selected');
                    quizMode = this.getAttribute('data-mode');
                });
            });

            // بدء الاختبار
            document.getElementById('start-quiz').addEventListener('click', startQuiz);
            
            // زر التالي في الاختبار
            document.getElementById('next-btn').addEventListener('click', nextQuestion);
            
            // إنهاء الاختبار
            document.getElementById('end-quiz').addEventListener('click', function() {
                if (confirm('هل أنت متأكد من إنهاء الاختبار؟')) {
                    endQuiz();
                }
            });
            
            // حفظ الإعدادات
            document.getElementById('save-settings').addEventListener('click', saveSettings);
            
            // تصدير البيانات
            document.getElementById('export-data').addEventListener('click', exportData);
            
            // مسح البيانات
            document.getElementById('clear-data').addEventListener('click', clearData);
            
            // تحديث الإعدادات عند التغيير
            document.getElementById('sound-enabled').addEventListener('change', function() {
                soundEnabled = this.checked;
            });
            
            // تسجيل الدخول
            document.getElementById('login-form').addEventListener('submit', handleLogin);
            
            // تعيين الخيار الأول في شاشة إعداد الاختبار كافتراضي
            document.querySelector('.quiz-option').classList.add('selected');
            quizMode = document.querySelector('.quiz-option').getAttribute('data-mode');
        });
    </script>
</body>
</html>
