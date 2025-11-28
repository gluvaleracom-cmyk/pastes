<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <title>Панель текстовых заготовок</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-gradient: linear-gradient(135deg, #c4a9ff, #f9b9ff);
      --card-bg: rgba(255, 255, 255, 0.18);
      --card-bg-strong: rgba(255, 255, 255, 0.25);
      --border-color: rgba(255, 255, 255, 0.35);
      --accent: #ff5aa5;
      --accent-soft: rgba(255, 90, 165, 0.3);
      --text-main: #1f1633;
      --text-muted: #6b5c88;
      --shadow-soft: 0 18px 40px rgba(75, 0, 130, 0.25);
      --radius-xl: 24px;
      --transition-fast: 0.18s ease-out;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      background: var(--bg-gradient);
      min-height: 100vh;
      display: flex;
      align-items: stretch;
      justify-content: center;
      color: var(--text-main);
    }

    .app-shell {
      width: 100%;
      max-width: 1440px;
      height: 100vh;
      padding: 20px;
      display: flex;
      gap: 20px;
    }

    @media (max-width: 960px) {
      .app-shell {
        flex-direction: column;
        height: auto;
      }
    }

    .glass-card {
      background: var(--card-bg);
      border-radius: var(--radius-xl);
      border: 1px solid var(--border-color);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      box-shadow: var(--shadow-soft);
    }

    /* SIDEBAR */

    .sidebar {
      flex: 0 0 280px;
      display: flex;
      flex-direction: column;
      padding: 16px 14px;
      overflow: hidden;
    }

    .sidebar-header {
      margin-bottom: 12px;
    }

    .sidebar-title {
      font-weight: 600;
      font-size: 20px;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      color: #fdfbff;
      text-shadow: 0 0 12px rgba(0, 0, 0, 0.25);
    }

    .search-box {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.5);
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
      font-size: 13px;
      outline: none;
    }

    .search-box::placeholder {
      color: rgba(255, 255, 255, 0.75);
    }

    .sidebar-scroll {
      margin-top: 10px;
      overflow-y: auto;
      padding-right: 6px;
    }

    .category-group {
      margin-bottom: 6px;
    }

    .category-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 10px;
      border-radius: 18px;
      cursor: pointer;
      transition: background var(--transition-fast), transform var(--transition-fast), box-shadow var(--transition-fast);
      color: #fdfbff;
    }

    .category-header:hover {
      background: rgba(255, 255, 255, 0.14);
      transform: translateY(-1px);
      box-shadow: 0 10px 20px rgba(65, 0, 130, 0.35);
    }

    .category-header-main {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .category-toggle-icon {
      font-size: 12px;
      transition: transform var(--transition-fast);
    }

    .category-group.open .category-toggle-icon {
      transform: rotate(90deg);
    }

    .category-name {
      font-size: 14px;
      font-weight: 500;
      letter-spacing: 0.03em;
      text-transform: uppercase;
    }

    .category-actions {
      display: flex;
      align-items: center;
      gap: 4px;
      font-size: 12px;
    }

    .icon-btn {
      border: none;
      background: transparent;
      cursor: pointer;
      padding: 2px;
      border-radius: 6px;
      color: rgba(255, 255, 255, 0.85);
      transition: background var(--transition-fast), transform var(--transition-fast);
    }

    .icon-btn:hover {
      background: rgba(255, 255, 255, 0.15);
      transform: translateY(-0.5px);
    }

    .subcategory-list {
      margin-left: 18px;
      margin-top: 4px;
      margin-bottom: 8px;
      border-left: 1px dashed rgba(255, 255, 255, 0.35);
      padding-left: 10px;
      display: none;
    }

    .category-group.open .subcategory-list {
      display: block;
    }

    .subcategory-item {
      margin: 4px 0;
    }

    .subcategory-btn {
      width: 100%;
      text-align: left;
      padding: 6px 10px;
      border-radius: 14px;
      border: none;
      background: transparent;
      color: rgba(255, 255, 255, 0.9);
      font-size: 13px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      cursor: pointer;
      transition: background var(--transition-fast), transform var(--transition-fast), box-shadow var(--transition-fast);
    }

    .subcategory-btn span {
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .subcategory-btn:hover {
      background: rgba(255, 255, 255, 0.14);
      transform: translateY(-1px);
      box-shadow: 0 10px 18px rgba(75, 0, 130, 0.4);
    }

    .subcategory-btn.active {
      background: linear-gradient(135deg, #ff7ad9, #ff5aa5);
      box-shadow: 0 16px 28px rgba(255, 90, 165, 0.65);
      color: #fff;
    }

    .subcategory-actions {
      display: flex;
      align-items: center;
      gap: 4px;
      margin-left: 8px;
    }

    .subcategory-actions button {
      font-size: 11px;
      padding: 2px;
      border-radius: 8px;
      border: none;
      background: transparent;
      color: rgba(255, 255, 255, 0.85);
      cursor: pointer;
      transition: background var(--transition-fast), transform var(--transition-fast);
    }

    .subcategory-actions button:hover {
      background: rgba(255, 255, 255, 0.2);
      transform: translateY(-0.5px);
    }

    /* MAIN CONTENT */

    .main {
      flex: 1;
      padding: 18px 20px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      position: relative;
      overflow: hidden;
    }

    .main-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 4px 4px 10px;
      color: #fdfbff;
    }

    .main-title-group {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .main-title {
      font-size: 24px;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      text-shadow: 0 0 14px rgba(0, 0, 0, 0.28);
    }

    .main-subtitle {
      font-size: 13px;
      opacity: 0.9;
    }

    .user-indicator {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 13px;
    }

    .badge-role {
      padding: 4px 10px;
      border-radius: 999px;
      font-weight: 500;
      border: 1px solid rgba(255, 255, 255, 0.6);
      background: rgba(0, 0, 0, 0.1);
      color: #fdfbff;
    }

    .btn-outline-light {
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.7);
      background: transparent;
      color: #fdfbff;
      font-size: 13px;
      cursor: pointer;
      transition: background var(--transition-fast), transform var(--transition-fast), box-shadow var(--transition-fast);
    }

    .btn-outline-light:hover {
      background: rgba(255, 255, 255, 0.16);
      transform: translateY(-1px);
      box-shadow: 0 10px 25px rgba(60, 0, 100, 0.4);
    }

    .workspace-card {
      flex: 1;
      border-radius: 28px;
      background: radial-gradient(circle at top left, rgba(255, 255, 255, 0.3), rgba(255, 255, 255, 0.08));
      border: 1px solid rgba(255, 255, 255, 0.45);
      padding: 18px 18px 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      position: relative;
      overflow: hidden;
    }

    .template-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      font-size: 13px;
      color: var(--text-muted);
    }

    .template-path {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      align-items: center;
    }

    .crumb {
      padding: 4px 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.8);
      border: 1px solid rgba(0, 0, 0, 0.05);
      font-size: 12px;
    }

    .template-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn-pill {
      padding: 6px 12px;
      border-radius: 999px;
      border: none;
      background: rgba(255, 255, 255, 0.85);
      color: var(--text-main);
      cursor: pointer;
      font-size: 13px;
      font-weight: 500;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: background var(--transition-fast), transform var(--transition-fast), box-shadow var(--transition-fast), opacity var(--transition-fast);
    }

    .btn-pill:hover:not([disabled]) {
      background: #ffffff;
      transform: translateY(-1px);
      box-shadow: 0 16px 28px rgba(60, 0, 100, 0.35);
    }

    .btn-pill.secondary {
      background: rgba(255, 255, 255, 0.7);
    }

    .btn-pill.danger {
      background: rgba(255, 255, 255, 0.75);
      color: #b00020;
    }

    .btn-pill[disabled] {
      opacity: 0.5;
      cursor: default;
      box-shadow: none;
    }

    .template-editor {
      flex: 1;
      position: relative;
      border-radius: 20px;
      overflow: hidden;
    }

    .template-textarea {
      width: 100%;
      height: 100%;
      resize: none;
      border-radius: 20px;
      border: none;
      padding: 16px 16px 40px;
      background: rgba(255, 255, 255, 0.8);
      font-size: 14px;
      line-height: 1.55;
      color: var(--text-main);
      outline: none;
      box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.03);
      white-space: pre-wrap;
    }

    .template-textarea[readonly] {
      background: rgba(255, 255, 255, 0.85);
      cursor: default;
    }

    .template-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-top: 6px;
      font-size: 12px;
      color: var(--text-muted);
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      margin-right: 6px;
      background: #39c46a;
      box-shadow: 0 0 10px rgba(57, 196, 106, 0.8);
    }

    .bottom-bar {
      margin-top: 4px;
      display: flex;
      justify-content: flex-end;
    }

    /* LOGIN OVERLAY */

    .overlay {
      position: fixed;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at top, rgba(255, 255, 255, 0.55), rgba(57, 0, 99, 0.55));
      z-index: 10;
    }

    .login-card {
      width: 100%;
      max-width: 420px;
      padding: 22px 24px 20px;
      border-radius: 26px;
      background: rgba(255, 255, 255, 0.9);
      box-shadow: 0 24px 45px rgba(70, 0, 110, 0.45);
      border: 1px solid rgba(255, 255, 255, 0.9);
      backdrop-filter: blur(18px);
    }

    .login-title {
      font-size: 20px;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .login-subtitle {
      font-size: 13px;
      color: #6b5c88;
      margin-bottom: 14px;
    }

    .tabs {
      display: inline-flex;
      padding: 3px;
      border-radius: 999px;
      background: rgba(125, 86, 255, 0.12);
      margin-bottom: 14px;
    }

    .tab-btn {
      border: none;
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 13px;
      cursor: pointer;
      background: transparent;
      color: #6b5c88;
      transition: background var(--transition-fast), color var(--transition-fast), transform var(--transition-fast);
    }

    .tab-btn.active {
      background: #7e5bff;
      color: #fff;
      transform: translateY(-1px);
      box-shadow: 0 10px 20px rgba(126, 91, 255, 0.6);
    }

    .form-group {
      margin-bottom: 10px;
    }

    label {
      display: block;
      font-size: 13px;
      margin-bottom: 4px;
      color: #44305e;
    }

    .input {
      width: 100%;
      padding: 9px 11px;
      border-radius: 12px;
      border: 1px solid rgba(116, 90, 182, 0.4);
      background: rgba(255, 255, 255, 0.9);
      font-size: 14px;
      outline: none;
      transition: border var(--transition-fast), box-shadow var(--transition-fast), background var(--transition-fast);
    }

    .input:focus {
      border-color: #7e5bff;
      box-shadow: 0 0 0 1px rgba(126, 91, 255, 0.4);
      background: #fff;
    }

    .login-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 6px;
      font-size: 12px;
      color: #6b5c88;
    }

    .btn-primary {
      border: none;
      border-radius: 999px;
      padding: 9px 18px;
      font-size: 14px;
      font-weight: 500;
      cursor: pointer;
      background: linear-gradient(135deg, #ff7ad9, #ff5aa5);
      color: #fff;
      box-shadow: 0 16px 28px rgba(255, 90, 165, 0.6);
      transition: transform var(--transition-fast), box-shadow var(--transition-fast), opacity var(--transition-fast), filter var(--transition-fast);
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 20px 34px rgba(255, 90, 165, 0.75);
      filter: brightness(1.05);
    }

    .login-note {
      margin-top: 10px;
      font-size: 12px;
      color: #6b5c88;
      background: rgba(126, 91, 255, 0.06);
      border-radius: 12px;
      padding: 8px 10px;
    }

    .login-note strong {
      color: #4a2f89;
    }

    .error {
      color: #b00020;
      font-size: 12px;
      margin-bottom: 6px;
    }

    /* ADMIN PANEL */

    .admin-panel {
      position: absolute;
      right: 16px;
      top: 60px;
      width: 260px;
      padding: 12px 12px 14px;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.97);
      box-shadow: 0 16px 32px rgba(45, 0, 85, 0.45);
      border: 1px solid rgba(255, 255, 255, 0.9);
      font-size: 12px;
      z-index: 5;
    }

    .admin-panel-header {
      font-weight: 600;
      margin-bottom: 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .admin-users-list {
      max-height: 160px;
      overflow-y: auto;
      margin-top: 6px;
      border-radius: 10px;
      background: rgba(249, 246, 255, 0.8);
      padding: 6px 8px;
    }

    .admin-user-item {
      padding: 4px 4px;
      border-radius: 8px;
      display: flex;
      justify-content: space-between;
      gap: 6px;
      align-items: center;
    }

    .admin-user-item:nth-child(odd) {
      background: rgba(255, 255, 255, 0.7);
    }

    .btn-link {
      border: none;
      background: none;
      padding: 0;
      font-size: 11px;
      color: #7e5bff;
      cursor: pointer;
      text-decoration: underline;
    }

    @media (max-width: 768px) {
      .main-header {
        flex-direction: column;
        align-items: flex-start;
        gap: 8px;
      }
      .sidebar {
        flex: 0 0 auto;
        max-height: 320px;
      }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- SIDEBAR -->
    <aside class="glass-card sidebar">
      <div class="sidebar-header">
        <div class="sidebar-title">ПАНЕЛЬ</div>
        <input id="searchInput" class="search-box" placeholder="Поиск заготовки..." />
      </div>
      <div id="sidebarList" class="sidebar-scroll">
        <!-- категории и подзаголовки рендерятся из JS -->
      </div>
    </aside>

    <!-- MAIN -->
    <main class="glass-card main">
      <header class="main-header">
        <div class="main-title-group">
          <div class="main-title">Новые</div>
          <div class="main-subtitle">Выберите папку слева, чтобы открыть заготовку</div>
        </div>
        <div class="user-indicator">
          <span id="currentUserName">Гость</span>
          <span id="currentUserRole" class="badge-role">Только чтение</span>
          <button id="adminPanelToggle" class="btn-outline-light" style="display:none;">Админ-панель</button>
          <button id="logoutBtn" class="btn-outline-light">Сменить пользователя</button>
        </div>
      </header>

      <section class="workspace-card">
        <div class="template-meta">
          <div class="template-path">
            <span class="crumb" id="crumbCategory">Категория не выбрана</span>
            <span class="crumb" id="crumbSubcategory">Подзаголовок не выбран</span>
            <span class="crumb" id="crumbTemplate">Заготовка не выбрана</span>
          </div>
          <div class="template-actions">
            <button id="addTemplateBtn" class="btn-pill secondary" disabled>
              ➕ Добавить заготовку
            </button>
            <button id="saveTemplateBtn" class="btn-pill" disabled>
              💾 Сохранить изменения
            </button>
            <button id="deleteTemplateBtn" class="btn-pill danger" disabled>
              🗑 Удалить
            </button>
          </div>
        </div>

        <div class="template-editor">
          <textarea id="templateTextarea" class="template-textarea" placeholder="Текст заготовки будет здесь..." readonly></textarea>
        </div>

        <div class="template-footer">
          <div style="display:flex; align-items:center;">
            <span class="status-dot"></span>
            <span id="statusText">Режим чтения</span>
          </div>
          <span id="lengthInfo">0 символов</span>
        </div>
      </section>

      <div class="bottom-bar">
        <button id="refreshBtn" class="btn-pill secondary">⟳ Обновить данные</button>
      </div>

      <!-- ADMIN PANEL -->
      <div id="adminPanel" class="admin-panel" style="display:none;">
        <div class="admin-panel-header">
          <span>Админ-панель</span>
          <button id="closeAdminPanel" class="btn-link">Закрыть</button>
        </div>
        <div class="form-group">
          <label>Создать пользователя</label>
          <input id="newUserName" class="input" placeholder="Логин" />
          <input id="newUserPassword" class="input" placeholder="Пароль" type="password" style="margin-top:6px;" />
          <button id="createUserBtn" class="btn-primary" style="margin-top:8px; width:100%;">Зарегистрировать</button>
        </div>
        <div class="form-group" style="margin-top:10px;">
          <label>Выданные доступы</label>
          <div id="usersList" class="admin-users-list"></div>
        </div>
      </div>
    </main>

    <!-- LOGIN OVERLAY -->
    <div id="loginOverlay" class="overlay">
      <div class="login-card">
        <div class="login-title">Вход в панель</div>
        <div class="login-subtitle">Авторизуйтесь, чтобы просматривать заготовки. Права на редактирование выдаёт администратор.</div>

        <div class="tabs">
          <button id="tabUser" class="tab-btn active" type="button">Пользователь</button>
          <button id="tabAdmin" class="tab-btn" type="button">Администратор</button>
        </div>

        <div id="errorBox" class="error" style="display:none;"></div>

        <div id="userLoginForm">
          <div class="form-group">
            <label for="userLogin">Логин</label>
            <input id="userLogin" class="input" />
          </div>
          <div class="form-group">
            <label for="userPassword">Пароль</label>
            <input id="userPassword" class="input" type="password" />
          </div>
        </div>

        <div id="adminLoginForm" style="display:none;">
          <div class="form-group">
            <label for="adminPassword">Пароль администратора</label>
            <input id="adminPassword" class="input" type="password" />
          </div>
        </div>

        <div class="login-footer">
          <span></span>
          <button id="loginBtn" class="btn-primary">Войти</button>
        </div>

        <div class="login-note">
          <strong>Доступ к редактированию</strong> вы выдаёте сами через админ-панель: создаёте пользователю логин и пароль и передаёте ему.
        </div>
      </div>
    </div>
  </div>

  <script>
    // ---------- ДАННЫЕ ПО УМОЛЧАНИЮ ----------

    const DEFAULT_DATA = {
      "РАССЫЛКИ": {
        "Общие": [
          {
            id: "tmpl_1",
            title: "Стартовая рассылка",
            content:
`Привет! 👋

Это пример текстовой заготовки для рассылки.
Здесь можно хранить готовые блоки текста и быстро подставлять их в работу.

— Заголовок
— Основное сообщение
— Призыв к действию`
          }
        ]
      },
      "ВЧ": {
        "Черновики": [
          {
            id: "tmpl_2",
            title: "ВЧ заготовка",
            content:
`Черновик для ВЧ-направления.

Здесь вы можете описывать структуру диалога или сценарий ответа.`
          }
        ]
      },
      "КАСТОМ": { "Общие": [] },
      "ПЛАТКИ": { "Черновики": [] },
      "ОФФЕРЫ": { "Идеи офферов": [] },
      "СЕКСИНГ": { "Черновики": [] },
      "РАБЫ": { "Черновики": [] },
      "ПРОБЛЕМЫ": { "Черновики": [] },
      "ФАКЛИСТ": { "Черновики": [] },
      "БАНДЛЫ": { "Черновики": [] },
      "ВОПРОСЫ": {
        "Новые": [
          {
            id: "tmpl_3",
            title: "Список вопросов",
            content:
`Список частых вопросов для диалога.

1. Вступительный вопрос
2. Уточнение
3. Мягкое подведение к следующему шагу`
          }
        ]
      },
      "ДИКРЕЙТ": { "Черновики": [] }
    };

    const STORAGE_KEY_TEMPLATES = "template_panel_data_v1";
    const STORAGE_KEY_USERS = "template_panel_users_v1";
    const ADMIN_PASSWORD = "qwerty1234";

    let appData = null;
    let currentUser = { name: "Гость", role: "guest" };
    let selectedCategory = null;
    let selectedSubcategory = null;
    let selectedTemplateId = null;
    let isAdminPanelOpen = false;

    // ---------- УТИЛИТЫ ----------

    function loadData() {
      const raw = localStorage.getItem(STORAGE_KEY_TEMPLATES);
      if (raw) {
        try {
          appData = JSON.parse(raw);
        } catch {
          appData = DEFAULT_DATA;
          saveData();
        }
      } else {
        appData = DEFAULT_DATA;
        saveData();
      }
    }

    function saveData() {
      localStorage.setItem(STORAGE_KEY_TEMPLATES, JSON.stringify(appData));
    }

    function loadUsers() {
      const raw = localStorage.getItem(STORAGE_KEY_USERS);
      if (raw) {
        try {
          return JSON.parse(raw);
        } catch {
          return [];
        }
      }
      return [];
    }

    function saveUsers(users) {
      localStorage.setItem(STORAGE_KEY_USERS, JSON.stringify(users));
    }

    function generateId() {
      return "tmpl_" + Math.random().toString(36).slice(2, 9);
    }

    function getCurrentTemplatesArray() {
      if (!selectedCategory || !selectedSubcategory) return null;
      const cat = appData[selectedCategory];
      if (!cat) return null;
      const sub = cat[selectedSubcategory];
      if (!Array.isArray(sub)) return null;
      return sub;
    }

    function findCurrentTemplateIndex() {
      const arr = getCurrentTemplatesArray();
      if (!arr || !selectedTemplateId) return -1;
      return arr.findIndex(t => t.id === selectedTemplateId);
    }

    // ---------- РЕНДЕР СИДЕБАРА (КАТЕГОРИИ) ----------

    function renderSidebar() {
      const sidebar = document.getElementById("sidebarList");
      sidebar.innerHTML = "";

      const searchValue = document.getElementById("searchInput").value.trim().toLowerCase();

      Object.entries(appData).forEach(([categoryName, subcategories]) => {
        const group = document.createElement("div");
        group.className = "category-group";
        if (selectedCategory === categoryName) {
          group.classList.add("open");
        }

        const header = document.createElement("div");
        header.className = "category-header";

        const headerMain = document.createElement("div");
        headerMain.className = "category-header-main";

        const icon = document.createElement("span");
        icon.className = "category-toggle-icon";
        icon.textContent = "▶";

        const nameEl = document.createElement("span");
        nameEl.className = "category-name";
        nameEl.textContent = categoryName;

        headerMain.appendChild(icon);
        headerMain.appendChild(nameEl);

        const actions = document.createElement("div");
        actions.className = "category-actions";

        const addSubBtn = document.createElement("button");
        addSubBtn.className = "icon-btn";
        addSubBtn.title = "Добавить подзаголовок";
        addSubBtn.innerHTML = "＋";
        addSubBtn.addEventListener("click", (e) => {
          e.stopPropagation();
          if (currentUser.role !== "admin") {
            alert("Добавлять подзаголовки может только администратор.");
            return;
          }
          const name = prompt("Название нового подзаголовка:");
          if (!name) return;
          if (!appData[categoryName][name]) {
            appData[categoryName][name] = [];
            saveData();
            renderSidebar();
          } else {
            alert("Подзаголовок с таким именем уже существует.");
          }
        });

        actions.appendChild(addSubBtn);

        header.appendChild(headerMain);
        header.appendChild(actions);

        header.addEventListener("click", () => {
          // НЕ закрываем другие категории — просто переключаем текущую
          group.classList.toggle("open");
          selectedCategory = categoryName;
          renderSidebar();
          updateCrumbs();
        });

        group.appendChild(header);

        const subList = document.createElement("div");
        subList.className = "subcategory-list";

        Object.entries(subcategories).forEach(([subName, templates]) => {
          // фильтр по поиску: если в названии подзаголовка или в одной из заготовок есть совпадение
          const matchesSearch = (() => {
            if (!searchValue) return true;
            if (subName.toLowerCase().includes(searchValue)) return true;
            return templates.some(t =>
              (t.title && t.title.toLowerCase().includes(searchValue)) ||
              (t.content && t.content.toLowerCase().includes(searchValue))
            );
          })();
          if (!matchesSearch) return;

          const item = document.createElement("div");
          item.className = "subcategory-item";

          const btn = document.createElement("button");
          btn.className = "subcategory-btn";
          if (selectedCategory === categoryName && selectedSubcategory === subName) {
            btn.classList.add("active");
          }

          const labelSpan = document.createElement("span");
          labelSpan.textContent = subName;

          const actionsDiv = document.createElement("div");
          actionsDiv.className = "subcategory-actions";

          const renameBtn = document.createElement("button");
          renameBtn.title = "Переименовать подзаголовок";
          renameBtn.textContent = "✎";
          renameBtn.addEventListener("click", (e) => {
            e.stopPropagation();
            if (currentUser.role !== "admin") {
              alert("Переименовывать подзаголовки может только администратор.");
              return;
            }
            const newName = prompt("Новое название подзаголовка:", subName);
            if (!newName || newName === subName) return;
            if (appData[categoryName][newName]) {
              alert("Подзаголовок с таким именем уже существует.");
              return;
            }
            appData[categoryName][newName] = appData[categoryName][subName];
            delete appData[categoryName][subName];
            if (selectedSubcategory === subName) {
              selectedSubcategory = newName;
            }
            saveData();
            renderSidebar();
            updateCrumbs();
          });

          const deleteBtn = document.createElement("button");
          deleteBtn.title = "Удалить подзаголовок";
          deleteBtn.textContent = "🗑";
          deleteBtn.addEventListener("click", (e) => {
            e.stopPropagation();
            if (currentUser.role !== "admin") {
              alert("Удалять подзаголовки может только администратор.");
              return;
            }
            if (!confirm(`Удалить подзаголовок "${subName}" со всеми заготовками?`)) return;
            delete appData[categoryName][subName];
            if (selectedSubcategory === subName) {
              selectedSubcategory = null;
              selectedTemplateId = null;
              document.getElementById("templateTextarea").value = "";
            }
            saveData();
            renderSidebar();
            updateCrumbs();
          });

          actionsDiv.appendChild(renameBtn);
          actionsDiv.appendChild(deleteBtn);

          btn.appendChild(labelSpan);
          btn.appendChild(actionsDiv);

          btn.addEventListener("click", () => {
            selectedCategory = categoryName;
            selectedSubcategory = subName;
            // Если в подзаголовке есть заготовки — открываем первую
            const first = templates[0];
            selectedTemplateId = first ? first.id : null;
            renderSidebar();
            renderCurrentTemplate();
          });

          item.appendChild(btn);
          subList.appendChild(item);
        });

        group.appendChild(subList);

        sidebar.appendChild(group);
      });
    }

    // ---------- РЕНДЕР ТЕКУЩЕЙ ЗАГОТОВКИ ----------

    function renderCurrentTemplate() {
      const textarea = document.getElementById("templateTextarea");
      const lengthInfo = document.getElementById("lengthInfo");

      updateCrumbs();

      const arr = getCurrentTemplatesArray();
      if (!arr || arr.length === 0) {
        textarea.value = "";
        lengthInfo.textContent = "0 символов";
        selectedTemplateId = null;
        updateButtonsState();
        return;
      }

      // если selectedTemplateId пустой — берём первую
      if (!selectedTemplateId) {
        selectedTemplateId = arr[0].id;
      }
      const index = findCurrentTemplateIndex();
      const tmpl = index >= 0 ? arr[index] : arr[0];

      selectedTemplateId = tmpl.id;
      textarea.value = tmpl.content || "";
      lengthInfo.textContent = textarea.value.length + " символов";
      updateButtonsState();
    }

    function updateCrumbs() {
      document.getElementById("crumbCategory").textContent =
        selectedCategory || "Категория не выбрана";
      document.getElementById("crumbSubcategory").textContent =
        selectedSubcategory || "Подзаголовок не выбран";

      const arr = getCurrentTemplatesArray();
      let tmplTitle = "Заготовка не выбрана";
      if (arr && selectedTemplateId) {
        const idx = arr.findIndex(t => t.id === selectedTemplateId);
        if (idx >= 0) tmplTitle = arr[idx].title || "Без названия";
      }
      document.getElementById("crumbTemplate").textContent = tmplTitle;
    }

    function updateButtonsState() {
      const isAdmin = currentUser.role === "admin";
      const hasContext = !!getCurrentTemplatesArray();

      document.getElementById("addTemplateBtn").disabled = !isAdmin || !selectedCategory || !selectedSubcategory;
      document.getElementById("saveTemplateBtn").disabled = !isAdmin || !selectedTemplateId;
      document.getElementById("deleteTemplateBtn").disabled = !isAdmin || !selectedTemplateId;

      const textarea = document.getElementById("templateTextarea");
      textarea.readOnly = !isAdmin || !hasContext;
      const statusText = document.getElementById("statusText");

      if (isAdmin) {
        statusText.textContent = "Режим администратора — можно редактировать";
      } else if (currentUser.role === "user") {
        statusText.textContent = "Режим пользователя — только чтение";
      } else {
        statusText.textContent = "Режим гостя — только чтение";
      }
    }

    function updateUserIndicator() {
      document.getElementById("currentUserName").textContent = currentUser.name;
      const roleBadge = document.getElementById("currentUserRole");
      const adminToggle = document.getElementById("adminPanelToggle");

      if (currentUser.role === "admin") {
        roleBadge.textContent = "Администратор";
        adminToggle.style.display = "inline-flex";
      } else if (currentUser.role === "user") {
        roleBadge.textContent = "Пользователь";
        adminToggle.style.display = "none";
      } else {
        roleBadge.textContent = "Только чтение";
        adminToggle.style.display = "none";
      }
      updateButtonsState();
    }

    // ---------- АВТОРИЗАЦИЯ ----------

    function showError(msg) {
      const box = document.getElementById("errorBox");
      box.textContent = msg;
      box.style.display = "block";
    }

    function clearError() {
      const box = document.getElementById("errorBox");
      box.textContent = "";
      box.style.display = "none";
    }

    function handleLogin() {
      clearError();

      const isAdminTab = document.getElementById("tabAdmin").classList.contains("active");

      if (isAdminTab) {
        const pass = document.getElementById("adminPassword").value.trim();
        if (pass !== ADMIN_PASSWORD) {
          showError("Неверный пароль администратора.");
          return;
        }
        currentUser = { name: "Админ", role: "admin" };
      } else {
        const login = document.getElementById("userLogin").value.trim();
        const pass = document.getElementById("userPassword").value.trim();
        const users = loadUsers();
        const found = users.find(u => u.name === login && u.password === pass);

        if (!found) {
          showError("Пользователь не найден или пароль неверен. Доступ выдаётся через админ-панель.");
          return;
        }
        currentUser = { name: found.name, role: "user" };
      }

      document.getElementById("loginOverlay").style.display = "none";
      updateUserIndicator();
      renderSidebar();
      renderCurrentTemplate();
    }

    function handleLogout() {
      currentUser = { name: "Гость", role: "guest" };
      document.getElementById("loginOverlay").style.display = "flex";
      updateUserIndicator();
      updateButtonsState();
    }

    // ---------- АДМИН-ПАНЕЛЬ ----------

    function renderUsersList() {
      const container = document.getElementById("usersList");
      const users = loadUsers();
      if (!users.length) {
        container.textContent = "Пока нет зарегистрированных пользователей.";
        return;
      }
      container.innerHTML = "";
      users.forEach((u, idx) => {
        const row = document.createElement("div");
        row.className = "admin-user-item";
        const info = document.createElement("div");
        info.textContent = u.name;
        const actions = document.createElement("button");
        actions.className = "btn-link";
        actions.textContent = "Удалить";
        actions.addEventListener("click", () => {
          if (!confirm(`Удалить пользователя "${u.name}"?`)) return;
          const updated = users.filter((_, i) => i !== idx);
          saveUsers(updated);
          renderUsersList();
        });
        row.appendChild(info);
        row.appendChild(actions);
        container.appendChild(row);
      });
    }

    function toggleAdminPanel() {
      if (currentUser.role !== "admin") return;
      isAdminPanelOpen = !isAdminPanelOpen;
      document.getElementById("adminPanel").style.display = isAdminPanelOpen ? "block" : "none";
      if (isAdminPanelOpen) {
        renderUsersList();
      }
    }

    function initAdminPanelEvents() {
      document.getElementById("adminPanelToggle").addEventListener("click", toggleAdminPanel);
      document.getElementById("closeAdminPanel").addEventListener("click", () => {
        isAdminPanelOpen = false;
        document.getElementById("adminPanel").style.display = "none";
      });

      document.getElementById("createUserBtn").addEventListener("click", () => {
        if (currentUser.role !== "admin") return;
        const name = document.getElementById("newUserName").value.trim();
        const password = document.getElementById("newUserPassword").value.trim();
        if (!name || !password) {
          alert("Введите логин и пароль.");
          return;
        }
        const users = loadUsers();
        if (users.some(u => u.name === name)) {
          alert("Пользователь с таким логином уже существует.");
          return;
        }
        users.push({ name, password });
        saveUsers(users);
        document.getElementById("newUserName").value = "";
        document.getElementById("newUserPassword").value = "";
        renderUsersList();
        alert("Пользователь зарегистрирован. Передайте ему логин и пароль.");
      });
    }

    // ---------- СОБЫТИЯ UI ----------

    function initEvents() {
      document.getElementById("loginBtn").addEventListener("click", handleLogin);
      document.getElementById("logoutBtn").addEventListener("click", handleLogout);

      document.getElementById("tabUser").addEventListener("click", () => {
        document.getElementById("tabUser").classList.add("active");
        document.getElementById("tabAdmin").classList.remove("active");
        document.getElementById("userLoginForm").style.display = "block";
        document.getElementById("adminLoginForm").style.display = "none";
        clearError();
      });

      document.getElementById("tabAdmin").addEventListener("click", () => {
        document.getElementById("tabAdmin").classList.add("active");
        document.getElementById("tabUser").classList.remove("active");
        document.getElementById("userLoginForm").style.display = "none";
        document.getElementById("adminLoginForm").style.display = "block";
        clearError();
      });

      document.getElementById("templateTextarea").addEventListener("input", (e) => {
        const text = e.target.value;
        document.getElementById("lengthInfo").textContent = text.length + " символов";
      });

      document.getElementById("addTemplateBtn").addEventListener("click", () => {
        if (currentUser.role !== "admin") return;
        if (!selectedCategory || !selectedSubcategory) {
          alert("Сначала выберите категорию и подзаголовок.");
          return;
        }
        const title = prompt("Название новой заготовки:");
        if (!title) return;
        const arr = getCurrentTemplatesArray();
        const id = generateId();
        arr.push({
          id,
          title,
          content: "Новая заготовка. Отредактируйте текст и нажмите «Сохранить изменения»."
        });
        selectedTemplateId = id;
        saveData();
        renderCurrentTemplate();
      });

      document.getElementById("saveTemplateBtn").addEventListener("click", () => {
        if (currentUser.role !== "admin") return;
        const arr = getCurrentTemplatesArray();
        if (!arr) return;
        const idx = findCurrentTemplateIndex();
        if (idx < 0) return;
        arr[idx].content = document.getElementById("templateTextarea").value;
        saveData();
        alert("Заготовка сохранена.");
      });

      document.getElementById("deleteTemplateBtn").addEventListener("click", () => {
        if (currentUser.role !== "admin") return;
        const arr = getCurrentTemplatesArray();
        if (!arr) return;
        const idx = findCurrentTemplateIndex();
        if (idx < 0) return;
        if (!confirm("Удалить текущую заготовку?")) return;
        arr.splice(idx, 1);
        selectedTemplateId = arr[0] ? arr[0].id : null;
        saveData();
        renderCurrentTemplate();
      });

      document.getElementById("refreshBtn").addEventListener("click", () => {
        loadData();
        renderSidebar();
        renderCurrentTemplate();
      });

      document.getElementById("searchInput").addEventListener("input", () => {
        renderSidebar();
      });

      // Вход по Enter
      document.addEventListener("keydown", (e) => {
        if (document.getElementById("loginOverlay").style.display !== "none" && e.key === "Enter") {
          handleLogin();
        }
      });
    }

    // ---------- ИНИЦИАЛИЗАЦИЯ ----------

    function init() {
      loadData();
      renderSidebar();
      updateUserIndicator();
      renderCurrentTemplate();
      initEvents();
      initAdminPanelEvents();
    }

    init();
  </script>
</body>
</html>
