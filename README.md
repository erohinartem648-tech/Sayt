<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Эко-сайт: навигатор добрых дел для природы и животных</title>
  <style>
    :root {
      --bg-page: #f4f8f5;
      --bg-surface: #ffffff;
      --bg-subtle: #e8f2ec;
      --primary: #1b5e20;
      --primary-hover: #144718;
      --accent: #2e7d32;
      --text-main: #1c241e;
      --text-muted: #4b5d50;
      --border: #d0dfd5;
      --radius: 16px;
      --shadow: 0 6px 20px rgba(27, 94, 32, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Arial, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.5;
      min-height: 100vh;
    }

    .container {
      max-width: 980px;
      margin: 0 auto;
      padding: 20px 16px 48px;
    }

    header.hero {
      background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
      color: #ffffff;
      border-radius: 20px;
      padding: 28px 22px;
      box-shadow: var(--shadow);
      margin-bottom: 24px;
    }

    .hero-badge {
      display: inline-block;
      background: rgba(255, 255, 255, 0.18);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      margin-bottom: 10px;
    }

    header.hero h1 {
      font-size: clamp(1.5rem, 3.5vw, 2.2rem);
      line-height: 1.2;
      margin-bottom: 10px;
    }

    header.hero p {
      color: rgba(255, 255, 255, 0.92);
      font-size: 1rem;
      max-width: 720px;
      margin-bottom: 18px;
    }

    .geo-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 12px;
    }

    button {
      cursor: pointer;
      font-family: inherit;
      font-size: 0.95rem;
      min-height: 48px;
      border-radius: 12px;
      border: none;
      transition: transform 0.12s ease, background-color 0.2s ease, box-shadow 0.2s ease;
    }

    button:active {
      transform: scale(0.99);
    }

    .btn-geo {
      background-color: #ffffff;
      color: var(--primary);
      font-weight: 700;
      padding: 0 18px;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .btn-geo:hover {
      background-color: #eef7f0;
    }

    .geo-status {
      font-size: 0.9rem;
      color: #e8f5e9;
    }

    /* Главное меню — 4 карточки */
    .main-nav {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
      margin-bottom: 28px;
    }

    @media (max-width: 600px) {
      .main-nav {
        grid-template-columns: 1fr;
      }
    }

    .nav-card {
      background-color: var(--bg-surface);
      border: 2px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      text-align: left;
      min-height: 92px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      gap: 4px;
      box-shadow: var(--shadow);
      color: var(--text-main);
    }

    .nav-card:hover {
      border-color: var(--accent);
      background-color: #f9fcf9;
    }

    .nav-card.active {
      background-color: var(--bg-subtle);
      border-color: var(--primary);
      box-shadow: 0 0 0 2px rgba(27, 94, 32, 0.15);
    }

    .nav-card .num {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--primary);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .nav-card .title {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text-main);
    }

    .nav-card .desc {
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    /* Рабочая область разделов */
    .content-section {
      background-color: var(--bg-surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 22px;
      box-shadow: var(--shadow);
    }

    .section-header {
      display: flex;
      f
10:28
lex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 18px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border);
    }

    .section-header h2 {
      font-size: 1.35rem;
      color: var(--primary);
    }

    .filter-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 18px;
    }

    .chip {
      background-color: var(--bg-subtle);
      color: var(--text-main);
      border: 1px solid var(--border);
      padding: 0 14px;
      min-height: 44px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.9rem;
    }

    .chip.active {
      background-color: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }

    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 14px;
    }

    .item-card {
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      background-color: #fcfefd;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .item-card h3 {
      font-size: 1.08rem;
      color: var(--text-main);
      margin-bottom: 6px;
    }

    .meta {
      font-size: 0.88rem;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .badge-dist {
      display: inline-block;
      background-color: var(--bg-subtle);
      color: var(--primary);
      font-weight: 700;
      font-size: 0.8rem;
      padding: 3px 9px;
      border-radius: 8px;
      margin-bottom: 8px;
    }

    .needs-box {
      background-color: #f4f8f5;
      border-left: 3px solid var(--accent);
      padding: 8px 10px;
      border-radius: 6px;
      font-size: 0.88rem;
      margin-top: 6px;
    }

    .btn-route {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      background-color: var(--primary);
      color: #ffffff;
      font-weight: 600;
      font-size: 0.9rem;
      min-height: 44px;
      padding: 0 14px;
      border-radius: 10px;
      margin-top: 6px;
    }

    .btn-route:hover {
      background-color: var(--primary-hover);
    }

    .btn-secondary {
      background-color: var(--bg-subtle);
      color: var(--primary);
      font-weight: 700;
      padding: 0 16px;
      border: 1px solid var(--border);
    }

    .btn-secondary:hover {
      background-color: #dcebe2;
    }

    /* Эко-советы */
    .tip-highlight {
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 18px;
      margin-bottom: 18px;
    }

    .tip-highlight h3 {
      color: var(--primary);
      margin-bottom: 6px;
    }

    /* Волонтёры */
    .steps-list {
      display: grid;
      gap: 12px;
      margin-bottom: 20px;
    }

    .step-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 16px;
      background: #fcfefd;
    }

    .step-card strong {
      color: var(--primary);
    }

    .checklist {
      background: var(--bg-subtle);
      border-radius: 14px;
      padding: 16px;
    }

    .checklist h3 {
      margin-bottom: 10px;
      color: var(--primary);
    }

    .checklist label {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 8px 4px;
      cursor: pointer;
      font-size: 0.95rem;
    }

    .checklist input[type="checkbox"] {
      width: 20px;
      height: 20px;
      accent-color: var(--primary);
    }

    footer {
      text-align: center;
      color: var(--text-muted);
      font-size: 0.85rem;
      margin-top: 28px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="hero">
      <span class="hero-badge">Команда «Дорожный указатель» • Навигатор за 2 клика</span>
      <h1>Эко-сайт: помощь природе в один клик</h1>
      <p>
        Быстрый поиск пунктов приёма вторсырья, действующи
10:28
х приютов для животных,
        ежедневных эко-советов и пошаговых инструкций для волонтёров — без регистрации и лишних вкладок.
      </p>
      <div class="geo-bar">
        <button type="button" id="btnGeo" class="btn-geo">
          <span>📍   Определить моё местоположение</span>
        </button>
        <span id="geoStatus" class="geo-status">Геолокация не включена — показан общий список</span>
      </div>
    </header>

    <!-- 4 кнопки главного меню (правило 2 кликов) -->
    <nav class="main-nav" aria-label="Основные разделы навигатора">
      <button type="button" class="nav-card active" data-section="recycling">
        <span class="num">01 • Вторсырьё</span>
        <span class="title">Адреса переработки</span>
        <span class="desc">Пластик, батарейки, стекло, макулатура и одежда рядом с вами</span>
      </button>

      <button type="button" class="nav-card" data-section="shelters">
        <span class="num">02 • Животные</span>
        <span class="title">Список приютов</span>
        <span class="desc">Актуальные нужды, контакты и маршрут до приюта</span>
      </button>

      <button type="button" class="nav-card" data-section="tips">
        <span class="num">03 • Привычки</span>
        <span class="title">Эко-советы</span>
        <span class="desc">Короткие практические рекомендации на каждый день</span>
      </button>

      <button type="button" class="nav-card" data-section="volunteers">
        <span class="num">04 • Участие</span>
        <span class="title">Для волонтёров</span>
        <span class="desc">Пошаговый план старта и чек-лист подготовки</span>
      </button>
    </nav>

    <!-- Раздел 01: Адреса переработки -->
    <section id="section-recycling" class="content-section">
      <div class="section-header">
        <h2>01. Адреса переработки</h2>
        <span class="meta">Клик 2: выберите фракцию вторсырья</span>
      </div>

      <div id="fractionChips" class="filter-chips" role="group" aria-label="Выбор фракции вторсырья">
        <button type="button" class="chip active" data-fraction="all">Все фракции</button>
        <button type="button" class="chip" data-fraction="batteries">Батарейки</button>
        <button type="button" class="chip" data-fraction="plastic">Пластик</button>
        <button type="button" class="chip" data-fraction="glass">Стекло</button>
        <button type="button" class="chip" data-fraction="paper">Макулатура</button>
        <button type="button" class="chip" data-fraction="clothes">Одежда</button>
      </div>

      <div id="recyclingList" class="cards-grid"></div>
    </section>

    <!-- Раздел 02: Список приютов -->
    <section id="section-shelters" class="content-section" hidden>
      <div class="section-header">
        <h2>02. Список приютов</h2>
        <span class="meta">Клик 2: отфильтруйте приют или откройте маршрут</span>
      </div>

      <div id="shelterChips" class="filter-chips" role="group" aria-label="Фильтр приютов">
        <button type="button" class="chip active" data-animal="all">Все приюты</button>
        <button type="button" class="chip" data-animal="dogs">Собаки</button>
        <button type="button" class="chip" data-animal="cats">Кошки</button>
        <button type="button" class="chip" data-animal="mixed">Смешанные</button>
      </div>

      <div id="sheltersList" class="cards-grid"></div>
    </section>

    <!-- Раздел 03: Эко-советы -->
    <section id="section-tips" class="content-section" hidden>
      <div class="section-header">
        <h2>03. Эко-советы на каждый день</h2>
        <button type="button" id="btnRandomTip" class="btn-secondary">🎲   Совет на сегодня</button>
      </div>

      <div id="featuredTip" class="tip-highlight"></div>
      <div id="tipsList" class="cards-grid"></div>
    </section>

    <!-- Раздел 04: Для волонтёров -->
    <section id="section-volunteers" class="content-section" hidden>
      <div class="section-header">
        <h2>04. Для волонтёров: первый шаг</h2>
        <sp
10:28
an class="meta">Пошаговый маршрут без лишней сложности</span>
      </div>

      <div id="volunteerTracks" class="filter-chips">
        <button type="button" class="chip active" data-track="shelter">Помощь в приюте</button>
        <button type="button" class="chip" data-track="eco">Эко-акции и РСО</button>
      </div>

      <div id="volunteerSteps" class="steps-list"></div>

      <div class="checklist">
        <h3>Чек-лист перед выходом</h3>
        <label><input type="checkbox" /> Проверил актуальный график и правила приёма</label>
        <label><input type="checkbox" /> Подготовил удобную одежду и обувь по погоде</label>
        <label><input type="checkbox" /> Построил маршрут в навигаторе заранее</label>
        <label><input type="checkbox" /> Предупредил координатора о времени прибытия</label>
      </div>
    </section>

    <footer>
      «Эко-сайт: навигатор добрых дел для природы и животных» • Статическая версия для GitHub Pages
    </footer>
  </div>

  <script>
    // Демо-данные (замените или дополните актуальными адресами вашего города/региона)
    const recyclingPoints = [
      {
        id: 1,
        name: "Экоцентр «Сборка» (пример точки)",
        address: "ул. Покровка, д. 17, стр. 1",
        lat: 55.7586,
        lon: 37.6484,
        fractions: ["plastic", "batteries", "glass", "paper"],
        fractionsLabel: "Пластик, батарейки, стекло, макулатура",
        schedule: "Вт–Вс: 11:00–20:00",
        rules: "Тара должна быть чистой и сухой, крышки — отдельно."
      },
      {
        id: 2,
        name: "Пункт приёма батареек и электроники",
        address: "пр-т Мира, д. 119, павильон эко-пункта",
        lat: 55.8263,
        lon: 37.6376,
        fractions: ["batteries"],
        fractionsLabel: "Батарейки и мелкая электроника",
        schedule: "Ежедневно: 10:00–21:00",
        rules: "Принимаются бытовые батарейки и аккумуляторы без повреждений корпуса."
      },
      {
        id: 3,
        name: "Контейнер добрых вещей и текстиля",
        address: "ул. Большая Ордынка, д. 40",
        lat: 55.7369,
        lon: 37.6243,
        fractions: ["clothes", "paper"],
        fractionsLabel: "Одежда, обувь, домашний текстиль, книги",
        schedule: "Круглосуточно",
        rules: "Чистые вещи в завязанном пакете; пригодные — на благотворительность, ветхие — на ветошь."
      }
    ];

    const shelters = [
      {
        id: 1,
        title: "Приют «Пушистый друг» (пример карточки)",
        animalType: "dogs",
        animalLabel: "Собаки",
        address: "Зеленоград, проезд 4922-й, вл. 4",
        lat: 55.9721,
        lon: 37.1945,
        phone: "+7 (900) 000-00-01",
        needs: "Сухие корма, одноразовые пелёнки, плотные поводки, ветошь.",
        visiting: "Посещение по предварительной записи с координатором в выходные."
      },
      {
        id: 2,
        title: "Котокафе и центр помощи «Мягкие лапки»",
        animalType: "cats",
        animalLabel: "Кошки",
        address: "ул. Новослободская, д. 36/1",
        lat: 55.7867,
        lon: 37.5981,
        phone: "+7 (900) 000-00-02",
        needs: "Влажные корма, древесный наполнитель, когтеточки, дезсредства.",
        visiting: "Ежедневно с 12:00 до 20:00 по согласованию с куратором."
      },
      {
        id: 3,
        title: "Волонтёрский центр «Тёплый дом»",
        animalType: "mixed",
        animalLabel: "Собаки и кошки",
        address: "ш. Энтузиастов, д. 56",
        lat: 55.7524,
        lon: 37.7168,
        phone: "+7 (900) 000-00-03",
        needs: "Вакцины и антипаразитарные препараты по списку, миски, пледы.",
        visiting: "Помощь руками и выгул — по субботам с 11:00."
      }
    ];

    const ecoTips = [
      {
        category: "Быт",
        title: "Берите многоразовую сумку и бутылку для воды",
        description: "Отказ от одноразовых пакетов и стаканчиков снижает объём бытового пластика уже с первого дня.",
        benefit: "Минус десятки одноразовых изделий в месяц"
      },
10:28
{
        category: "РСО",
        title: "Ополаскивайте тару перед сдачей на переработку",
        description: "Остатки пищи и напитков портят вторсырьё и привлекают насекомых при хранении дома.",
        benefit: "Повышает качество вторсырья для переработки"
      },
      {
        category: "Энергия",
        title: "Выключайте свет и зарядные устройства при выходе",
        description: "Простая привычка снижает нагрузку на энергосистему и экономит домашний бюджет.",
        benefit: "Стабильная экономия электроэнергии"
      }
    ];

    const volunteerGuides = {
      shelter: [
        { step: "Шаг 1", title: "Выберите формат участия", text: "Определитесь, что вам ближе: помощь руками на территории, автоволонтёрство или передача нужных вещей." },
        { step: "Шаг 2", title: "Свяжитесь с координатором", text: "Уточните актуальные правила посещения, карантинный режим и список срочных потребностей." },
        { step: "Шаг 3", title: "Подготовьтесь к визиту", text: "Наденьте закрытую удобную одежду и обувь, возьмите воду и хорошее настроение." },
        { step: "Шаг 4", title: "Соблюдайте технику безопасности", text: "Не подходите к животным без разрешения сотрудника и следуйте инструкциям куратора." }
      ],
      eco: [
        { step: "Шаг 1", title: "Начните с сортировки дома", text: "Выделите отдельный пакет или контейнер для чистых сухих фракций и батареек." },
        { step: "Шаг 2", title: "Найдите ближайший пункт приёма", text: "Воспользуйтесь разделом «Адреса переработки» и проверьте график работы точки." },
        { step: "Шаг 3", title: "Присоединитесь к локальной акции", text: "Участвуйте в районных сдачах вторсырья или субботниках в качестве помощника." },
        { step: "Шаг 4", title: "Поделитесь опытом с близкими", text: "Покажите друзьям или одноклассникам, как просто сделать первый шаг." }
      ]
    };

    let userCoords = null;
    let currentFraction = "all";
    let currentAnimal = "all";
    let currentTrack = "shelter";

    function haversineKm(lat1, lon1, lat2, lon2) {
      const r = 6371;
      const toRad = (deg) => (deg * Math.PI) / 180;
      const dLat = toRad(lat2 - lat1);
      const dLon = toRad(lon2 - lon1);
      const a =
        Math.sin(dLat / 2) ** 2 +
        Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2;
      return +(r * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a))).toFixed(1);
    }

    function buildMapRouteUrl(lat, lon, addressText) {
      if (lat && lon) {
        return `https://yandex.ru/maps/?rtext=~${lat},${lon}&rtt=mt`;
      }
      return `https://yandex.ru/maps/?text=${encodeURIComponent(addressText)}`;
    }

    function withDistance(items) {
      return items
        .map((item) => ({
          ...item,
          distanceKm: userCoords ? haversineKm(userCoords.lat, userCoords.lon, item.lat, item.lon) : null
        }))
        .sort((a, b) => {
          if (a.distanceKm === null || b.distanceKm === null) return 0;
          return a.distanceKm - b.distanceKm;
        });
    }

    function renderRecycling() {
      const listEl = document.getElementById("recyclingList");
      const filtered = recyclingPoints.filter(
        (p) => currentFraction === "all" || p.fractions.includes(currentFraction)
      );
      const sorted = withDistance(filtered);

      listEl.innerHTML = sorted
        .map(
          (p) => `
          <article class="item-card">
            <div>
              ${p.distanceKm !== null ? `<span class="badge-dist">≈ ${p.distanceKm} км от вас</span>` : ""}
              <h3>${p.name}</h3>
              <p class="meta"><strong>Адрес:</strong> ${p.address}</p>
              <p class="meta"><strong>Фракции:</strong> ${p.fractionsLabel}</p>
              <p class="meta"><strong>График:</strong> ${p.schedule}</p>
              <div class="needs-box"><strong>Правила приёма:</strong> ${p.rules}</div>
            </div>
            <a class="btn-route" href="${buildMapRouteUrl(p.lat, p.lon, p.address)
10:28
}" target="_blank" rel="noopener noreferrer">
              Построить маршрут
            </a>
          </article>
        `
        )
        .join("");
    }

    function renderShelters() {
      const listEl = document.getElementById("sheltersList");
      const filtered = shelters.filter(
        (s) => currentAnimal === "all" || s.animalType === currentAnimal
      );
      const sorted = withDistance(filtered);

      listEl.innerHTML = sorted
        .map(
          (s) => `
          <article class="item-card">
            <div>
              ${s.distanceKm !== null ? `<span class="badge-dist">≈ ${s.distanceKm} км от вас</span>` : ""}
              <h3>${s.title}</h3>
              <p class="meta"><strong>Направление:</strong> ${s.animalLabel}</p>
              <p class="meta"><strong>Адрес:</strong> ${s.address}</p>
              <p class="meta"><strong>Телефон:</strong> <a href="tel:${s.phone.replace(/[^+\d]/g, "")}">${s.phone}</a></p>
              <div class="needs-box"><strong>Актуальные нужды:</strong> ${s.needs}</div>
              <p class="meta" style="margin-top:8px;"><strong>Посещение:</strong> ${s.visiting}</p>
            </div>
            <a class="btn-route" href="${buildMapRouteUrl(s.lat, s.lon, s.address)}" target="_blank" rel="noopener noreferrer">
              Построить маршрут
            </a>
          </article>
        `
        )
        .join("");
    }

    function showTip(index) {
      const tip = ecoTips[index % ecoTips.length];
      document.getElementById("featuredTip").innerHTML = `
        <span class="badge-dist">${tip.category} • ${tip.benefit}</span>
        <h3>${tip.title}</h3>
        <p>${tip.description}</p>
      `;
    }

    function renderTips() {
      showTip(0);
      document.getElementById("tipsList").innerHTML = ecoTips
        .map(
          (t) => `
          <article class="item-card">
            <div>
              <span class="badge-dist">${t.category}</span>
              <h3>${t.title}</h3>
              <p class="meta">${t.description}</p>
            </div>
            <p class="meta"><strong>Эффект:</strong> ${t.benefit}</p>
          </article>
        `
        )
        .join("");
    }

    function renderVolunteerSteps() {
      const steps = volunteerGuides[currentTrack] || [];
      document.getElementById("volunteerSteps").innerHTML = steps
        .map(
          (item) => `
          <div class="step-card">
            <strong>${item.step}: ${item.title}</strong>
            <p class="meta" style="margin-top:4px;">${item.text}</p>
          </div>
        `
        )
        .join("");
    }

    // Переключение разделов (Клик 1)
    document.querySelectorAll(".nav-card").forEach((btn) => {
      btn.addEventListener("click", () => {
        const target = btn.dataset.section;
        document.querySelectorAll(".nav-card").forEach((b) => b.classList.toggle("active", b === btn));
        document.querySelectorAll(".content-section").forEach((sec) => {
          sec.hidden = sec.id !== `section-${target}`;
        });
      });
    });

    // Фильтры фракций (Клик 2)
    document.querySelectorAll("#fractionChips .chip").forEach((chip) => {
      chip.addEventListener("click", () => {
        document.querySelectorAll("#fractionChips .chip").forEach((c) => c.classList.remove("active"));
        chip.classList.add("active");
        currentFraction = chip.dataset.fraction;
        renderRecycling();
      });
    });

    // Фильтры приютов (Клик 2)
    document.querySelectorAll("#shelterChips .chip").forEach((chip) => {
      chip.addEventListener("click", () => {
        document.querySelectorAll("#shelterChips .chip").forEach((c) => c.classList.remove("active"));
        chip.classList.add("active");
        currentAnimal = chip.dataset.animal;
        renderShelters();
      });
    });

    // Случайный совет
    document.getElementById("btnRandomTip").addEventListener("click", () => {
      const randomIndex = Math.floor(Math.random() * e
10:28
coTips.length);
      showTip(randomIndex);
    });

    // Треки волонтёров
    document.querySelectorAll("#volunteerTracks .chip").forEach((chip) => {
      chip.addEventListener("click", () => {
        document.querySelectorAll("#volunteerTracks .chip").forEach((c) => c.classList.remove("active"));
        chip.classList.add("active");
        currentTrack = chip.dataset.track;
        renderVolunteerSteps();
      });
    });

    // Запрос геолокации по явному согласию пользователя
    document.getElementById("btnGeo").addEventListener("click", () => {
      const statusEl = document.getElementById("geoStatus");
      if (!navigator.geolocation) {
        statusEl.textContent = "Геолокация не поддерживается вашим браузером";
        return;
      }
      statusEl.textContent = "Определяем координаты...";
      navigator.geolocation.getCurrentPosition(
        (pos) => {
          userCoords = { lat: pos.coords.latitude, lon: pos.coords.longitude };
          statusEl.textContent = "Координаты получены — объекты отсортированы по расстоянию";
          renderRecycling();
          renderShelters();
        },
        () => {
          statusEl.textContent = "Доступ к геолокации не предоставлен — показан общий список";
        }
      );
    });

    // Первичная отрисовка
    renderRecycling();
    renderShelters();
    renderTips();
    renderVolunteerSteps();
  </script>
</body>
</html>
10:28
10:35
