# I_dont_know
Не знаю, чё да как
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <!-- Про меня -->
  <title>Илья — Личный сайт</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <style>
    /* ═══════════════════════════════════════════════════════
       🔥 ОРАНЖЕВАЯ ПАЛИТРА ДЛЯ ИЛЬИ (можно менять цвета здесь)
    ═══════════════════════════════════════════════════════ */
    :root {
      --bg: #0f0a07;
      --bg-card: #1a120d;
      --border: rgba(255, 122, 24, 0.22);
      --orange-main: #ff6b00;
      --orange-bright: #ff9a1f;
      --amber: #ffb703;
      --text: #fff5ee;
      --muted: #bfa99b;
      --glow: 0 0 36px rgba(255, 107, 0, 0.22);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      background:
        radial-gradient(circle at 85% 10%, rgba(255, 107, 0, 0.14), transparent 38%),
        radial-gradient(circle at 10% 80%, rgba(255, 183, 3, 0.1), transparent 40%),
        var(--bg);
      color: var(--text);
      overflow-x: hidden;
      line-height: 1.65;
    }

    /* Тонкая сетка на фоне */
    .grid-bg {
      position: fixed;
      inset: 0;
      z-index: -2;
      background-image:
        linear-gradient(rgba(255, 122, 24, 0.05) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255, 122, 24, 0.05) 1px, transparent 1px);
      background-size: 46px 46px;
      mask-image: radial-gradient(circle at center, black 40%, transparent 95%);
      pointer-events: none;
    }

    #embersCanvas {
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
    }

    /* Навигация */
    header {
      position: sticky;
      top: 14px;
      z-index: 30;
      max-width: 1040px;
      margin: 14px auto 0;
      padding: 0 18px;
    }

    .nav-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      padding: 13px 22px;
      background: rgba(26, 18, 13, 0.78);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border);
      border-radius: 18px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
    }

    .logo {
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 700;
      font-size: 1.15rem;
      letter-spacing: 0.04em;
      color: var(--text);
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .logo-badge {
      padding: 2px 8px;
      border-radius: 7px;
      background: linear-gradient(135deg, var(--orange-main), var(--amber));
      color: #120b06;
      font-size: 0.78rem;
      font-weight: 700;
    }

    nav {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
    }

    nav a {
      text-decoration: none;
      color: var(--muted);
      font-weight: 600;
      font-size: 0.92rem;
      transition: color 0.2s ease;
    }

    nav a:hover {
      color: var(--orange-bright);
    }

    /* Контейнер */
    .container {
      max-width: 1040px;
      margin: 0 auto;
      padding: 40px 18px 72px;
      display: flex;
      flex-direction: column;
      gap: 76px;
    }

    /* Hero */
    .hero {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 32px;
      align-items: center;
      padding-top: 18px;
    }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(255, 107, 0, 0.12);
      border: 1px solid rgba(255, 122, 24, 0.38);
      color: var(--orange-bright);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
      margin-bottom: 18px;
    }

    .pulse-fire {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--orange-bright);
      box-shadow: 0 0 12px var(--orange-main);
      animation: firePulse 1.6s infinite;
    }

    @keyframes firePulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(1.35); }
    }

    .hero h1 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: clamp(2.3rem, 5.2vw, 3.7rem);
      font-weight: 700;
      line-height: 1.08;
      margin-bottom: 12px;
    }

    .orange-gradient {
      background: linear-gradient(90deg, #ff6b00, #ffb703, #ff7b00);
      background-size: 200% auto;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: flowOrange 4s linear infinite;
    }

    @keyframes flowOrange {
      to { background-position: 200% center; }
    }

    .typing-line {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.22rem;
      font-weight: 700;
      color: var(--amber);
      margin-bottom: 16px;
      min-height: 1.8em;
    }

    .cursor {
      display: inline-block;
      width: 2px;
      height: 1.1em;
      background: var(--orange-main);
      vertical-align: text-bottom;
      margin-left: 3px;
      animation: blink 0.8s steps(1) infinite;
    }

    @keyframes blink {
      50% { opacity: 0; }
    }

    .hero p {
      color: var(--muted);
      font-size: 1.03rem;
      max-width: 530px;
      margin-bottom: 26px;
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 13px 24px;
      border-radius: 12px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.94rem;
      text-decoration: none;
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }

    .btn-orange {
      background: linear-gradient(135deg, var(--orange-main), var(--orange-bright));
      color: #140b05;
      box-shadow: 0 10px 26px rgba(255, 107, 0, 0.35);
    }

    .btn-orange:hover {
      transform: translateY(-3px);
      box-shadow: 0 14px 34px rgba(255, 107, 0, 0.5);
    }

    .btn-dark {
      background: var(--bg-card);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-dark:hover {
      border-color: var(--orange-bright);
      transform: translateY(-3px);
    }

    /* Профиль справа */
    .profile-card {
      background: linear-gradient(165deg, #21150e, #140d09);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 26px;
      box-shadow: var(--glow);
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .profile-card::before {
      content: "";
      position: absolute;
      inset: -2px;
      background: conic-gradient(from 0deg, transparent 70%, rgba(255, 122, 24, 0.55), transparent);
      z-index: 0;
      animation: spinBorder 7s linear infinite;
      pointer-events: none;
    }

    @keyframes spinBorder {
      to { transform: rotate(360deg); }
    }

    .profile-inner {
      position: relative;
      z-index: 1;
      background: #17100b;
      border-radius: 20px;
      padding: 22px 16px;
    }

    .avatar-hex {
      width: 150px;
      height: 150px;
      margin: 0 auto 16px;
      border-radius: 26px;
      background: linear-gradient(135deg, #ff6b00, #ffb703);
      display: grid;
      place-items: center;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 4rem;
      font-weight: 700;
      color: #140b05;
      box-shadow: 0 12px 30px rgba(255, 107, 0, 0.35);
      transform: rotate(-3deg);
      transition: transform 0.3s ease;
      overflow: hidden;
    }

    .profile-card:hover .avatar-hex {
      transform: rotate(0deg) scale(1.04);
    }

    .avatar-hex img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .profile-inner h3 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.25rem;
      margin-bottom: 4px;
    }

    .profile-inner p {
      font-size: 0.88rem;
      color: var(--muted);
      margin-bottom: 14px;
    }

    .chips {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 7px;
    }

    .chip {
      font-size: 0.76rem;
      font-weight: 700;
      padding: 5px 11px;
      border-radius: 8px;
      background: rgba(255, 107, 0, 0.14);
      border: 1px solid rgba(255, 122, 24, 0.25);
      color: var(--orange-bright);
    }

    /* Бегущая полоса */
    .marquee {
      overflow: hidden;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      background: rgba(255, 107, 0, 0.08);
      padding: 13px 0;
      border-radius: 14px;
    }

    .marquee-track {
      display: flex;
      width: max-content;
      gap: 36px;
      animation: slideLeft 18s linear infinite;
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 700;
      color: var(--orange-bright);
      letter-spacing: 0.06em;
      font-size: 0.92rem;
    }

    @keyframes slideLeft {
      to { transform: translateX(-50%); }
    }

    /* Заголовки */
    .section-top {
      margin-bottom: 24px;
    }

    .section-tag {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 0.8rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--orange-bright);
      display: block;
      margin-bottom: 6px;
    }

    .section-top h2 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: clamp(1.65rem, 3.2vw, 2.2rem);
    }

    /* Карточки с эффектом подсветки под курсором */
    .card {
      position: relative;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 24px;
      transition: transform 0.24s ease, border-color 0.24s ease, box-shadow 0.24s ease;
      overflow: hidden;
    }

    .card::after {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(300px circle at var(--mx, 50%) var(--my, 50%), rgba(255, 122, 24, 0.14), transparent 70%);
      opacity: 0;
      transition: opacity 0.25s ease;
      pointer-events: none;
    }

    .card:hover {
      transform: translateY(-5px);
      border-color: rgba(255, 154, 31, 0.65);
      box-shadow: var(--glow);
    }

    .card:hover::after {
      opacity: 1;
    }

    .about-grid {
      display: grid;
      grid-template-columns: 1.25fr 0.75fr;
      gap: 20px;
    }

    .facts-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .fact-box {
      background: #140e0a;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .fact-box span {
      color: var(--muted);
      font-size: 0.88rem;
      font-weight: 600;
    }

    .fact-box strong {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.2rem;
      color: var(--amber);
    }

    /* Навыки */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 16px;
    }

    .skill-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 700;
    }

    .skill-head span {
      color: var(--amber);
      font-size: 0.9rem;
    }

    .card p {
      color: var(--muted);
      font-size: 0.92rem;
    }

    .bar-bg {
      margin-top: 14px;
      height: 8px;
      background: #2b1d14;
      border-radius: 999px;
      overflow: hidden;
    }

    .bar-fill {
      height: 100%;
      width: 0;
      border-radius: 999px;
      background: linear-gradient(90deg, var(--orange-main), var(--amber));
      transition: width 1.1s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Проекты */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
      gap: 18px;
    }

    .project-card {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 16px;
    }

    .proj-num {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--orange-bright);
    }

    .project-card h3 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.18rem;
      margin: 4px 0 8px;
    }

    .proj-link {
      color: var(--amber);
      font-weight: 700;
      text-decoration: none;
      font-size: 0.9rem;
    }

    .proj-link:hover {
      text-decoration: underline;
    }

    /* Контакты */
    .contact-card {
      text-align: center;
      padding: 38px 24px;
      background: linear-gradient(145deg, #1d130d, #130c08);
    }

    .contact-card p {
      max-width: 480px;
      margin: 8px auto 22px;
    }

    .contacts-btns {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
    }

    footer {
      text-align: center;
      padding: 24px 16px 38px;
      color: var(--muted);
      font-size: 0.86rem;
    }

    /* Scroll reveal */
    .reveal {
      opacity: 0;
      transform: translateY(28px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (max-width: 780px) {
      .hero, .about-grid {
        grid-template-columns: 1fr;
      }
      .nav-bar {
        flex-direction: column;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation: none !important;
        transition: none !important;
      }
    }
  </style>
</head>
<body>
  <div class="grid-bg"></div>
  <canvas id="embersCanvas"></canvas>

  <!-- ═══ НАВИГАЦИЯ ═══ -->
  <header>
    <div class="nav-bar">
      <!-- Амиго, или же НормБой_4 -->
      <a href="#" class="logo">ИЛЬЯ <span class="logo-badge">DEV</span></a>
      <nav>
        <a href="#about">Обо мне</a>
        <a href="#skills">Навыки</a>
        <a href="#projects">Проекты</a>
        <a href="#contacts">Контакты</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- ═══ HERO ═══ -->
    <section class="hero">
      <div class="reveal visible">
        <!-- Да хз -->
        <div class="pill"><span class="pulse-fire"></span> На связи и готов к новым задачам</div>

        <!--  -->
        <h1>Привет, я <span class="orange-gradient">Амиго</span> 🔥</h1>

        <!-- ✏️ ЗАГЛУШКА: Бегущие роли меняются в скрипте внизу (массив roles) -->
        <div class="typing-line"><span id="typedText"></span><span class="cursor"></span></div>

        <!-- ✏️ ЗАГЛУШКА: Короткое описание о себе -->
        <p>
          Хочу вопротить в жизнь какие-нибудь затеи, в основном игры.
        </p>

        <div class="btn-row">
          <a href="#projects" class="btn btn-orange">Мои проекты ⚡</a>
          <a href="#contacts" class="btn btn-dark">Связаться</a>
        </div>
      </div>

      <div class="profile-card reveal visible">
        <div class="profile-inner">
          <div class="avatar-hex">
            <!-- ✏️ ЗАГЛУШКА: Замени букву "И" на фото, если хочешь:
                 <img src="photo.jpg" alt="Илья"> -->
            И
          </div>
          <!-- ✏️ ЗАГЛУШКА: Имя и краткий слоган -->
          <h3>Амиго</h3>
          <p></p>

          <!-- ✏️ ЗАГЛУШКА: Теги интересов -->
          <div class="chips">
            <span class="chip">⚡ Код</span>
            <span class="chip">🎮 Игры</span>
            <span class="chip">🚀 Идеи</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ═══ БЕГУЩАЯ СТРОКА ═══ -->
    <!-- ✏️ ЗАГЛУШКА: Слова для бегущей строки -->
    <div class="marquee reveal">
      <div class="marquee-track">
        <span>HTML5</span><span>•</span>
        <span>CSS3 АНИМАЦИИ</span><span>•</span>
        <span>JAVASCRIPT</span><span>•</span>
        <span>GITHUB PAGES</span><span>•</span>
        <span>НОВЫЕ ПРОЕКТЫ</span><span>•</span>
        <span>HTML5</span><span>•</span>
        <span>CSS3 АНИМАЦИИ</span><span>•</span>
        <span>JAVASCRIPT</span><span>•</span>
        <span>GITHUB PAGES</span><span>•</span>
        <span>НОВЫЕ ПРОЕКТЫ</span><span>•</span>
      </div>
    </div>

    <!-- ═══ ОБО МНЕ ═══ -->
    <section id="about" class="reveal">
      <div class="section-top">
        <span class="section-tag">// 01. Кто я</span>
        <h2>Обо мне</h2>
      </div>

      <div class="about-grid">
        <div class="card">
          <!-- ✏️ ЗАГЛУШКА: Подробный текст о себе -->
          <p style="margin-bottom: 12px; color: var(--text);">
            Привет! Меня зовут Амиго. Увлекаюсь программированием с пяти лет. Люблю каратэ Киокушинкай и многое другое, там писать.
          </p>
          <p>
            Хочу создать очень популярные и реально крутые игры.
          </p>
        </div>

        <!-- ✏️ ЗАГЛУШКА: Мини-статистика -->
        <div class="facts-list">
          <div class="fact-box">
            <span>Проектов сделано</span>
            <strong>3+</strong>
          </div>
          <div class="fact-box">
            <span>Энергии и идей</span>
            <strong>100%</strong>
          </div>
          <div class="fact-box">
            <span>Цель на год</span>
            <strong>LVL UP</strong>
          </div>
        </div>
      </div>
    </section>

    <!-- ═══ НАВЫКИ ═══ -->
    <section id="skills" class="reveal">
      <div class="section-top">
        <span class="section-tag">// 02. Скиллы</span>
        <h2>Что я изучаю и умею</h2>
      </div>

      <div class="skills-grid">
        <!-- ✏️ ЗАГЛУШКА: Навык 1 -->
        <div class="card">
          <div class="skill-head"><h3>💻 Веб-разработка</h3><span>85%</span></div>
          <p>Создание страниц на HTML/CSS, оформление интерфейсов и публикация на GitHub Pages.</p>
          <div class="bar-bg"><div class="bar-fill" data-width="85%"></div></div>
        </div>

        <!-- ✏️ ЗАГЛУШКА: Навык 2 -->
        <div class="card">
          <div class="skill-head"><h3>⚙️ Логика и код</h3><span>75%</span></div>
          <p>Решение задач, работа с алгоритмами, скриптами или игровыми движками.</p>
          <div class="bar-bg"><div class="bar-fill" data-width="75%"></div></div>
        </div>

        <!-- ✏️ ЗАГЛУШКА: Навык 3 -->
        <div class="card">
          <div class="skill-head"><h3>🎯 Хобби и спорт</h3><span>90%</span></div>
          <p>Увлекаюсь каратэ, на момент создания сайта жёлтый пояс в Киокушинкай</p>
          <div class="bar-bg"><div class="bar-fill" data-width="90%"></div></div>
        </div>
      </div>
    </section>

    <!-- ═══ ПРОЕКТЫ ═══ -->
    <section id="projects" class="reveal">
      <div class="section-top">
        <span class="section-tag">// 03. Портфолио</span>
        <h2>Мои проекты</h2>
      </div>

      <div class="projects-grid">
        <!-- ✏️ ЗАГЛУШКА: Проект 1 -->
        <article class="card project-card">
          <div>
            <span class="proj-num">PROJECT_01</span>
            <h3>Первый крутой проект</h3>
            <p>Не выпускал его. Но чисто на 'if' сделал довольно играбельную игрушку на питоне в Pycharm про битву с Сансом. Жаль, но не доделал, только две фазы вроде, давно это было.</p>
          </div>
          <a href="#" class="proj-link">Открыть проект →</a>
        </article>
        <article class="card project-card">
          <div>
            <span class="proj-num">PROJECT_03</span>
            <h3>Будущая идея</h3>
            <p>Вот сделал бумажную игру - вот на её подобии хочу сделать.</p>
          </div>
          <a href="#" class="proj-link">В разработке →</a>
        </article>
      </div>
    </section>

    <!-- ═══ КОНТАКТЫ ═══ -->
    <section id="contacts" class="reveal">
      <div class="card contact-card">
        <span class="section-tag">// 04. Связь</span>
        <h2>Написать мне</h2>
        <!-- ✏️ ЗАГЛУШКА: Контактный текст и ссылки -->
        <p>Всегда рад новым знакомствам, вопросам и совместным идеям. Выбирай удобный способ связи:</p>
        <div class="contacts-btns">
          <a href="https://t.me/username" target="_blank" rel="noopener" class="btn btn-orange">ВК (@id1114997746)</a>
          <a href="https://github.com/username" target="_blank" rel="noopener" class="btn btn-dark">GitHub</a>
          <a href="mailto:example@mail.com" class="btn btn-dark">Email</a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <!-- ✏️ ЗАГЛУШКА: Подпись внизу -->
    © 2026 Илья • Сделано с огоньком 🔥
  </footer>

  <script>
    // ✏️ ЗАГЛУШКА: Фразы для эффекта печатной машинки
    const roles = [
      'Создаю стильные веб-сайты',
      'Изучаю код и дизайн',
      'Люблю сложные задачи и игры'
    ];

    const typedEl = document.getElementById('typedText');
    let roleIdx = 0;
    let charIdx = 0;
    let deleting = false;

    function typeLoop() {
      const current = roles[roleIdx];
      typedEl.textContent = current.slice(0, charIdx);

      if (!deleting && charIdx < current.length) {
        charIdx++;
        setTimeout(typeLoop, 65);
      } else if (!deleting && charIdx === current.length) {
        deleting = true;
        setTimeout(typeLoop, 1600);
      } else if (deleting && charIdx > 0) {
        charIdx--;
        setTimeout(typeLoop, 35);
      } else {
        deleting = false;
        roleIdx = (roleIdx + 1) % roles.length;
        setTimeout(typeLoop, 350);
      }
    }
    typeLoop();

    // Подсветка карточек под курсором
    document.querySelectorAll('.card').forEach((card) => {
      card.addEventListener('mousemove', (e) => {
        const rect = card.getBoundingClientRect();
        card.style.setProperty('--mx', `${e.clientX - rect.left}px`);
        card.style.setProperty('--my', `${e.clientY - rect.top}px`);
      });
    });

    // Анимация появления и прогресс-бары
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          entry.target.querySelectorAll('.bar-fill').forEach((bar) => {
            bar.style.width = bar.dataset.width;
          });
        }
      });
    }, { threshold: 0.15 });

    document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));

    // Оранжевые искры на фоне
    const canvas = document.getElementById('embersCanvas');
    const ctx = canvas.getContext('2d');
    const embers = [];

    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    for (let i = 0; i < 36; i++) {
      embers.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: 1.5 + Math.random() * 3,
        vx: (Math.random() - 0.5) * 0.4,
        vy: -0.35 - Math.random() * 0.65,
        alpha: 0.25 + Math.random() * 0.6
      });
    }

    function drawEmbers() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      embers.forEach((p) => {
        p.x += p.vx;
        p.y += p.vy;
        if (p.y < -10) {
          p.y = canvas.height + 10;
          p.x = Math.random() * canvas.width;
        }
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 138, 28, ${p.alpha})`;
        ctx.fill();
      });
      requestAnimationFrame(drawEmbers);
    }
    drawEmbers();
  </script>
</body>
</html>
