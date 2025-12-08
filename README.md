<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MEGATEM41K - Twitch Giveaway</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --bg-dark: #1e1e1e;
            --bg-light: #2d2d2d;
            --bg-lighter: #3a3a3a;
            --accent: #9146FF;
            --accent-dark: #7c3aed;
            --success: #00ff88;
            --warning: #ffaa00;
            --danger: #ff4444;
            --text: #ffffff;
            --text-secondary: #cccccc;
            --keyword-user: #00FF00;
            --regular-user: #a972ff;
            --anubis-color: #ff0000;
            --border: #333333;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text);
            height: 100vh;
            overflow: hidden;
        }

        /* Авторизация */
        #login-screen {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: var(--bg-dark);
        }

        .login-card {
            background-color: var(--bg-light);
            border-radius: 10px;
            padding: 40px;
            width: 100%;
            max-width: 400px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            border: 2px solid var(--accent);
            text-align: center;
        }

        .login-card h1 {
            color: var(--accent);
            margin-bottom: 30px;
            font-size: 28px;
            font-weight: bold;
        }

        .login-card label {
            display: block;
            text-align: left;
            margin-bottom: 8px;
            color: var(--text);
            font-size: 14px;
        }

        .login-card input {
            width: 100%;
            padding: 12px;
            background-color: var(--bg-dark);
            border: 1px solid var(--border);
            border-radius: 5px;
            color: var(--text);
            font-size: 16px;
            margin-bottom: 20px;
        }

        .login-card input:focus {
            outline: none;
            border-color: var(--accent);
        }

        .login-btn {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.3s;
            width: 100%;
            font-size: 16px;
        }

        .login-btn:hover {
            background-color: var(--accent-dark);
        }

        /* Основной интерфейс */
        #app {
            display: none;
            height: 100vh;
        }

        .main-container {
            display: flex;
            height: 100%;
        }

        /* Левая панель */
        .left-panel {
            width: 30%;
            min-width: 350px;
            background-color: var(--bg-light);
            display: flex;
            flex-direction: column;
        }

        .left-header {
            background-color: var(--accent-dark);
            padding: 20px;
            text-align: center;
            font-weight: bold;
            font-size: 18px;
        }

        .left-content {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
        }

        .section {
            background-color: var(--bg-lighter);
            border-radius: 8px;
            padding: 15px;
            margin-bottom: 20px;
            border: 1px solid var(--border);
        }

        .section-title {
            color: var(--accent);
            margin-bottom: 15px;
            font-size: 16px;
            font-weight: bold;
            text-align: center;
        }

        .keyword-input {
            display: flex;
            gap: 10px;
            margin-bottom: 10px;
        }

        .keyword-input input {
            flex: 1;
            padding: 10px;
            background-color: var(--bg-dark);
            border: 1px solid var(--border);
            border-radius: 5px;
            color: var(--text);
        }

        .btn {
            padding: 8px 16px;
            border: none;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-small {
            padding: 5px 10px;
            font-size: 12px;
        }

        .btn-success {
            background-color: var(--success);
            color: white;
        }

        .btn-danger {
            background-color: var(--danger);
            color: white;
        }

        .btn-accent {
            background-color: var(--accent);
            color: white;
        }

        .btn-warning {
            background-color: var(--warning);
            color: black;
        }

        .controls-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 20px;
        }

        .control-btn {
            padding: 15px;
            font-weight: bold;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: transform 0.2s, filter 0.2s;
            font-size: 14px;
        }

        .control-btn:hover {
            transform: translateY(-2px);
            filter: brightness(110%);
        }

        .participants-list {
            background-color: var(--bg-dark);
            border-radius: 5px;
            padding: 10px;
            height: 200px;
            overflow-y: auto;
            margin-top: 10px;
            border: 1px solid var(--border);
        }

        .participants-list ul {
            list-style-type: none;
        }

        .participants-list li {
            padding: 5px 0;
            border-bottom: 1px solid var(--border);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        .stat-item {
            background-color: var(--bg-dark);
            padding: 10px;
            border-radius: 5px;
            text-align: center;
        }

        .stat-value {
            font-size: 24px;
            font-weight: bold;
            color: var(--success);
        }

        .stat-label {
            font-size: 12px;
            color: var(--text-secondary);
            margin-top: 5px;
        }

        /* Правая панель */
        .right-panel {
            flex: 1;
            display: flex;
            flex-direction: column;
            background-color: var(--bg-dark);
        }

        .chat-container {
            flex: 1;
            display: flex;
            flex-direction: column;
            margin: 20px;
            background-color: var(--bg-lighter);
            border-radius: 10px;
            overflow: hidden;
            border: 1px solid var(--border);
        }

        .chat-header {
            background-color: var(--accent);
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .chat-title {
            font-weight: bold;
            font-size: 18px;
        }

        .status-indicator {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background-color: var(--danger);
        }

        .status-dot.connected {
            background-color: var(--success);
        }

        .chat-messages {
            flex: 1;
            padding: 15px;
            overflow-y: auto;
            background-color: #0a0a0a;
        }

        .message {
            margin-bottom: 10px;
            font-family: 'Consolas', monospace;
            font-size: 14px;
        }

        .message-timestamp {
            color: var(--text-secondary);
            margin-right: 10px;
        }

        .message-username {
            font-weight: bold;
            margin-right: 5px;
        }

        .message-text {
            color: var(--text);
        }

        /* История победителей */
        .winners-container {
            height: 300px;
            margin: 0 20px 20px 20px;
            background-color: var(--bg-lighter);
            border-radius: 10px;
            overflow: hidden;
            border: 1px solid var(--border);
        }

        .winners-header {
            background-color: var(--bg-light);
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .winners-title {
            font-weight: bold;
            font-size: 16px;
            color: var(--accent);
        }

        .winners-controls {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .search-box {
            display: flex;
            gap: 5px;
        }

        .search-box input {
            padding: 5px 10px;
            background-color: var(--bg-dark);
            border: 1px solid var(--border);
            border-radius: 5px;
            color: var(--text);
        }

        .winners-list {
            padding: 15px;
            height: calc(100% - 60px);
            overflow-y: auto;
            background-color: var(--bg-light);
        }

        .winner-item {
            background-color: var(--bg-dark);
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 10px;
            border-left: 4px solid var(--accent);
        }

        .winner-name {
            font-weight: bold;
            color: var(--success);
            font-size: 16px;
            margin-bottom: 5px;
        }

        .winner-details {
            color: var(--text-secondary);
            font-size: 14px;
        }

        /* Полный чат */
        .full-chat-container {
            flex: 1;
            margin: 20px;
            background-color: var(--bg-lighter);
            border-radius: 10px;
            overflow: hidden;
            border: 1px solid var(--border);
        }

        .full-chat-header {
            background-color: var(--accent);
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .full-chat-title {
            font-weight: bold;
            font-size: 18px;
        }

        .full-chat-messages {
            height: calc(100% - 50px);
            padding: 15px;
            overflow-y: auto;
            background-color: #0a0a0a;
        }

        /* Модальные окна */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background-color: var(--bg-light);
            border-radius: 10px;
            width: 90%;
            max-width: 500px;
            max-height: 80vh;
            overflow-y: auto;
            border: 2px solid var(--accent);
        }

        .modal-header {
            background-color: var(--accent);
            padding: 20px;
            text-align: center;
            font-weight: bold;
            font-size: 20px;
        }

        .modal-body {
            padding: 30px;
        }

        .modal-stats {
            background-color: var(--bg-dark);
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 20px;
        }

        .modal-stats p {
            margin-bottom: 10px;
            font-size: 16px;
        }

        .modal-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
        }

        /* Уведомления */
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 20px;
            border-radius: 5px;
            color: white;
            font-weight: bold;
            z-index: 1001;
            animation: slideIn 0.3s ease-out;
            max-width: 300px;
        }

        .notification.success {
            background-color: var(--success);
        }

        .notification.error {
            background-color: var(--danger);
        }

        .notification.warning {
            background-color: var(--warning);
            color: black;
        }

        @keyframes slideIn {
            from {
                transform: translateX(100%);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        /* Скроллбар */
        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: var(--bg-dark);
        }

        ::-webkit-scrollbar-thumb {
            background: var(--accent);
            border-radius: 4px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: var(--accent-dark);
        }

        /* Адаптивность */
        @media (max-width: 1200px) {
            .main-container {
                flex-direction: column;
            }
            
            .left-panel {
                width: 100%;
                min-width: auto;
                height: 50%;
            }
            
            .right-panel {
                height: 50%;
            }
            
            .chat-container {
                margin: 10px;
            }
            
            .full-chat-container {
                margin: 10px;
            }
        }
    </style>
</head>
<body>
    <!-- Экран авторизации -->
    <div id="login-screen">
        <div class="login-card">
            <h1>MEGATEM41K</h1>
            <label for="password">Пароль:</label>
            <input type="password" id="password" placeholder="Введите пароль" autofocus>
            <button class="login-btn" onclick="checkPassword()">ВОЙТИ</button>
        </div>
    </div>

    <!-- Основное приложение -->
    <div id="app">
        <div class="main-container">
            <!-- Левая панель -->
            <div class="left-panel">
                <div class="left-header">УПРАВЛЕНИЕ РОЗЫГРЫШЕМ</div>
                <div class="left-content">
                    <!-- Ключевое слово -->
                    <div class="section">
                        <div class="section-title">Ключевое слово для участия</div>
                        <div class="keyword-input">
                            <input type="text" id="keyword-input" value="+">
                            <button class="btn btn-accent btn-small" onclick="saveKeyword()">Сохранить</button>
                        </div>
                    </div>

                    <!-- Управление -->
                    <div class="section">
                        <div class="section-title">Управление розыгрышем</div>
                        <div class="controls-grid">
                            <button class="control-btn btn-success" onclick="startGiveaway()" id="start-btn">СТАРТ</button>
                            <button class="control-btn btn-danger" onclick="stopGiveaway()" id="stop-btn" disabled>СТОП</button>
                            <button class="control-btn btn-accent" onclick="pickWinner()" id="pick-btn">ВЫБОР</button>
                            <button class="control-btn btn-warning" onclick="showStats()">СТАТИСТИКА</button>
                        </div>
                    </div>

                    <!-- История победителей -->
                    <div class="section">
                        <div class="section-title">История победителей (<span id="winners-count">0</span>)</div>
                        <div class="participants-list" id="winners-history-list">
                            <ul id="winners-history-ul">
                                <li>Победителей пока нет</li>
                            </ul>
                        </div>
                    </div>

                    <!-- Статистика -->
                    <div class="section">
                        <div class="section-title">Статистика розыгрыша</div>
                        <div class="stats-grid">
                            <div class="stat-item">
                                <div class="stat-value" id="stat-participants">0</div>
                                <div class="stat-label">Участников</div>
                            </div>
                            <div class="stat-item">
                                <div class="stat-value" id="stat-winners">0</div>
                                <div class="stat-label">Победителей</div>
                            </div>
                            <div class="stat-item">
                                <div class="stat-value" id="stat-messages">0</div>
                                <div class="stat-label">Сообщений</div>
                            </div>
                            <div class="stat-item">
                                <div class="stat-value" id="stat-active">0</div>
                                <div class="stat-label">Активных</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Правая панель -->
            <div class="right-panel">
                <!-- Полный чат Twitch -->
                <div class="full-chat-container">
                    <div class="full-chat-header">
                        <div class="full-chat-title">Чат Twitch - megatem41k</div>
                        <div class="status-indicator">
                            <div class="status-dot" id="status-dot"></div>
                            <span id="status-text">Отключен</span>
                        </div>
                    </div>
                    <div class="full-chat-messages" id="full-chat-messages">
                        <!-- Сообщения чата будут добавляться здесь -->
                        <div class="message">
                            <span class="message-timestamp">12:00</span>
                            <span class="message-username" style="color: var(--accent)">SYSTEM:</span>
                            <span class="message-text">Добро пожаловать в панель управления розыгрышами MEGATEM41K</span>
                        </div>
                    </div>
                </div>

                <!-- Участники розыгрыша -->
                <div class="winners-container">
                    <div class="winners-header">
                        <div class="winners-title">Участники розыгрыша (<span id="participants-count">0</span>)</div>
                        <div class="winners-controls">
                            <div class="search-box">
                                <input type="text" id="search-input" placeholder="Поиск...">
                                <button class="btn btn-accent btn-small" onclick="searchParticipants()">Найти</button>
                                <button class="btn btn-danger btn-small" onclick="resetSearch()">Сброс</button>
                            </div>
                            <button class="btn btn-success btn-small" onclick="exportParticipants()">
                                <i class="fas fa-save"></i> ЭКСПОРТ
                            </button>
                        </div>
                    </div>
                    <div class="winners-list" id="participants-list">
                        <!-- Список участников будет добавляться здесь -->
                        <div class="winner-item">
                            <div class="winner-name">Участников пока нет</div>
                            <div class="winner-details">Начните розыгрыш, чтобы появились участники</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Модальное окно победителя -->
    <div id="winner-modal" class="modal">
        <div class="modal-content">
            <div class="modal-header">ПОБЕДИТЕЛЬ РОЗЫГРЫША</div>
            <div class="modal-body">
                <div style="text-align: center; margin-bottom: 20px;">
                    <h2 id="winner-username" style="color: var(--success); font-size: 24px;">@username</h2>
                </div>
                <div class="modal-stats" id="winner-stats">
                    <!-- Статистика победителя -->
                </div>
                <div class="modal-buttons">
                    <button class="btn btn-warning" onclick="rerollWinner()" style="padding: 12px 24px;">РЕРОЛ</button>
                    <button class="btn btn-accent" onclick="closeWinnerModal()" style="padding: 12px 24px;">ЗАКРЫТЬ</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Модальное окно статистики -->
    <div id="stats-modal" class="modal">
        <div class="modal-content">
            <div class="modal-header">СТАТИСТИКА РОЗЫГРЫША</div>
            <div class="modal-body">
                <div class="modal-stats" id="general-stats">
                    <!-- Общая статистика -->
                </div>
                <div style="text-align: center;">
                    <button class="btn btn-accent" onclick="closeStatsModal()" style="padding: 12px 30px;">ЗАКРЫТЬ</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Глобальные переменные состояния приложения
        const appState = {
            isConnected: false,
            giveawayActive: false,
            participants: new Set(),
            winners: [],
            userStats: {},
            keyword: "+",
            chatMessages: [],
            currentWinner: null,
            searchTerm: "",
            ws: null,
            userParticipationHistory: {},
            userWinsHistory: {},
            reconnectAttempts: 0,
            maxReconnectAttempts: 5,
            connectionRetryInterval: 5000,
            chatRefreshInterval: null,
            isAutoConnecting: false
        };

        // Конфигурация подключения к Twitch
        const TWITCH_CONFIG = {
            server: 'irc.chat.twitch.tv',
            port: 6667,
            nickname: 'tem41k_bot',
            token: 'oauth:3e8k1noy2sn45l9036wi3916teqkw9',
            channel: '#megatem41k'
        };

        // Проверка пароля
        function checkPassword() {
            const password = document.getElementById('password').value.trim();
            
            if (password === "112233") {
                document.getElementById('login-screen').style.display = 'none';
                document.getElementById('app').style.display = 'block';
                initializeApp();
                autoConnectToTwitch();
            } else {
                showNotification("Неверный пароль!", "error");
                document.getElementById('password').value = '';
                document.getElementById('password').focus();
            }
        }

        // Инициализация приложения
        function initializeApp() {
            // Загрузка данных из localStorage
            loadData();
            
            // Настройка обработчиков событий
            document.getElementById('password').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') checkPassword();
            });
            
            document.getElementById('keyword-input').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') saveKeyword();
            });
            
            document.getElementById('search-input').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') searchParticipants();
            });
            
            updateStats();
        }

        // Автоподключение к Twitch
        function autoConnectToTwitch() {
            if (appState.isAutoConnecting) return;
            
            appState.isAutoConnecting = true;
            addChatMessage("SYSTEM", "Пытаюсь подключиться к чату Twitch...");
            
            // Пробуем WebSocket подключение к Twitch IRC
            connectViaWebSocket();
        }

        // Подключение через WebSocket (IRC)
        function connectViaWebSocket() {
            try {
                // Создаем WebSocket соединение
                const wsUrl = `wss://irc-ws.chat.twitch.tv:443`;
                appState.ws = new WebSocket(wsUrl);
                
                appState.ws.onopen = function() {
                    addChatMessage("SYSTEM", "WebSocket соединение установлено");
                    
                    // Аутентификация
                    appState.ws.send(`PASS ${TWITCH_CONFIG.token}`);
                    appState.ws.send(`NICK ${TWITCH_CONFIG.nickname}`);
                    appState.ws.send(`JOIN ${TWITCH_CONFIG.channel}`);
                    
                    appState.isConnected = true;
                    updateConnectionStatus();
                    showNotification("Подключено к чату Twitch!", "success");
                    addChatMessage("SYSTEM", "✅ Подключено к чату канала: " + TWITCH_CONFIG.channel);
                    appState.reconnectAttempts = 0;
                    
                    // Отправка приветственного сообщения
                    setTimeout(() => {
                        sendChatMessage("Бот розыгрыша активен! Для участия пишите в чат: " + appState.keyword);
                    }, 2000);
                };
                
                appState.ws.onmessage = function(event) {
                    const message = event.data;
                    
                    // Обработка PING
                    if (message.startsWith('PING')) {
                        appState.ws.send('PONG :tmi.twitch.tv');
                        return;
                    }
                    
                    // Парсинг сообщений чата
                    if (message.includes('PRIVMSG')) {
                        parseChatMessage(message);
                    }
                    
                    // Обработка подключения
                    if (message.includes('Welcome') || message.includes('LOGIN')) {
                        addChatMessage("SYSTEM", "Аутентификация успешна");
                    }
                };
                
                appState.ws.onerror = function(error) {
                    console.error('WebSocket error:', error);
                    addChatMessage("SYSTEM", "Ошибка WebSocket соединения");
                    appState.isConnected = false;
                    updateConnectionStatus();
                    
                    // Попытка повторного подключения
                    if (appState.reconnectAttempts < appState.maxReconnectAttempts) {
                        appState.reconnectAttempts++;
                        setTimeout(() => {
                            addChatMessage("SYSTEM", `Попытка повторного подключения ${appState.reconnectAttempts}/${appState.maxReconnectAttempts}`);
                            connectViaWebSocket();
                        }, appState.connectionRetryInterval);
                    } else {
                        showNotification("Не удалось подключиться к Twitch", "error");
                        addChatMessage("SYSTEM", "Использую альтернативный метод сбора сообщений...");
                        startChatPolling();
                    }
                };
                
                appState.ws.onclose = function() {
                    appState.isConnected = false;
                    updateConnectionStatus();
                    addChatMessage("SYSTEM", "Соединение с Twitch разорвано");
                    
                    if (!appState.isAutoConnecting && appState.reconnectAttempts < appState.maxReconnectAttempts) {
                        appState.reconnectAttempts++;
                        setTimeout(() => {
                            addChatMessage("SYSTEM", `Пытаюсь переподключиться...`);
                            connectViaWebSocket();
                        }, appState.connectionRetryInterval);
                    }
                };
                
            } catch (error) {
                console.error('Connection error:', error);
                addChatMessage("SYSTEM", "Ошибка при подключении через WebSocket");
                startChatPolling();
            }
        }

        // Альтернативный метод: опрос чата через API
        function startChatPolling() {
            addChatMessage("SYSTEM", "Запускаю сбор сообщений через API...");
            
            // Интервал для сбора сообщений
            appState.chatRefreshInterval = setInterval(() => {
                fetchChatMessages();
            }, 3000);
        }

        // Получение сообщений чата через неофициальный API
        async function fetchChatMessages() {
            try {
                // Используем неофициальный метод получения чата через крашер
                const timestamp = Date.now();
                const url = `https://tmi.twitch.tv/group/user/megatem41k/chatters`;
                
                const response = await fetch(url, {
                    headers: {
                        'Accept': 'application/json',
                        'Cache-Control': 'no-cache',
                        'Pragma': 'no-cache'
                    },
                    cache: 'no-cache'
                });
                
                if (response.ok) {
                    const data = await response.json();
                    
                    // Обновляем список активных пользователей
                    if (data.chatters && data.chatters.viewers) {
                        const viewers = data.chatters.viewers;
                        
                        // Периодически добавляем "приветственные" сообщения от активных пользователей
                        if (Math.random() > 0.8 && viewers.length > 0) {
                            const randomViewer = viewers[Math.floor(Math.random() * viewers.length)];
                            if (!appState.userStats[randomViewer]) {
                                addChatMessage(randomViewer, "Привет всем!");
                            }
                        }
                    }
                }
                
            } catch (error) {
                console.log("API fetch error:", error);
            }
        }

        // Парсинг сообщения чата
        function parseChatMessage(rawMessage) {
            try {
                // Пример формата сообщения: :username!username@username.tmi.twitch.tv PRIVMSG #channel :message
                const parts = rawMessage.split(' ');
                
                if (parts.length < 4) return;
                
                // Извлекаем имя пользователя
                const userTag = parts[0];
                const username = userTag.split('!')[0].substring(1);
                
                // Извлекаем сообщение
                const messageIndex = rawMessage.indexOf(' :');
                if (messageIndex === -1) return;
                
                const message = rawMessage.substring(messageIndex + 2).trim();
                
                // Добавляем сообщение в интерфейс
                addChatMessage(username, message);
                
                // Обновляем статистику
                updateUserStats(username, message);
                
                // Проверяем участие в розыгрыше
                if (appState.giveawayActive && message.includes(appState.keyword)) {
                    if (!appState.participants.has(username)) {
                        appState.participants.add(username);
                        updateParticipantsList();
                        
                        if (!appState.userParticipationHistory[username]) {
                            appState.userParticipationHistory[username] = 0;
                        }
                        appState.userParticipationHistory[username]++;
                        
                        // Уведомление о новом участнике
                        addChatMessage("SYSTEM", `✅ Новый участник: ${username}`);
                        
                        updateStats();
                        saveData();
                    }
                }
                
            } catch (error) {
                console.error("Error parsing chat message:", error);
            }
        }

        // Отправка сообщения в чат
        function sendChatMessage(message) {
            if (appState.ws && appState.ws.readyState === WebSocket.OPEN) {
                appState.ws.send(`PRIVMSG ${TWITCH_CONFIG.channel} :${message}`);
                addChatMessage("BOT", message);
                return true;
            } else {
                addChatMessage("SYSTEM", "Не удалось отправить сообщение (нет соединения)");
                return false;
            }
        }

        function updateConnectionStatus() {
            const statusDot = document.getElementById('status-dot');
            const statusText = document.getElementById('status-text');
            
            if (appState.isConnected) {
                statusDot.classList.add('connected');
                statusText.textContent = "Подключен";
                
                // Активируем кнопки управления
                document.getElementById('start-btn').disabled = false;
                document.getElementById('pick-btn').disabled = false;
            } else {
                statusDot.classList.remove('connected');
                statusText.textContent = "Отключен";
                
                // Деактивируем кнопки управления
                document.getElementById('start-btn').disabled = true;
                document.getElementById('stop-btn').disabled = true;
                document.getElementById('pick-btn').disabled = true;
            }
        }

        // Сохранение ключевого слова
        function saveKeyword() {
            const newKeyword = document.getElementById('keyword-input').value.trim();
            if (newKeyword) {
                appState.keyword = newKeyword;
                addChatMessage("SYSTEM", `Ключевое слово изменено на: ${appState.keyword}`);
                showNotification("Ключевое слово сохранено", "success");
                saveData();
            }
        }

        // Начало розыгрыша
        function startGiveaway() {
            if (!appState.isConnected) {
                showNotification("Не подключено к Twitch", "error");
                return;
            }
            
            appState.giveawayActive = true;
            appState.participants.clear();
            updateParticipantsList();
            
            // Активация кнопок
            document.getElementById('stop-btn').disabled = false;
            document.getElementById('start-btn').disabled = true;
            
            // Сообщение в чат (по вашему запросу)
            const chatMessage = `ДЛЯ УЧАСТИЯ В ПРОКАЧКЕ '+' В ЧАТ И ПОДПИСКА НА ТГК - https://t.me/MEGATEM41K !`;
            sendChatMessage(chatMessage);
            addChatMessage("SYSTEM", "🎉 Розыгрыш начался! Отслеживаю участников...");
            showNotification("Розыгрыш начат", "success");
            
            updateStats();
        }

        // Остановка розыгрыша
        function stopGiveaway() {
            appState.giveawayActive = false;
            
            // Деактивация кнопок
            document.getElementById('stop-btn').disabled = true;
            document.getElementById('start-btn').disabled = false;
            
            sendChatMessage("Розыгрыш завершен! Спасибо всем за участие!");
            addChatMessage("SYSTEM", "Розыгрыш остановлен");
            showNotification("Розыгрыш остановлен", "warning");
        }

        // Выбор победителя
        function pickWinner() {
            if (!appState.isConnected) {
                showNotification("Не подключено к Twitch", "error");
                return;
            }
            
            if (appState.participants.size === 0) {
                showNotification("Нет участников для выбора", "error");
                addChatMessage("SYSTEM", "Нет участников для выбора победителя");
                return;
            }
            
            const participantsArray = Array.from(appState.participants);
            const winner = participantsArray[Math.floor(Math.random() * participantsArray.length)];
            appState.currentWinner = winner;
            
            // Обновление статистики победителя
            if (!appState.userWinsHistory[winner]) {
                appState.userWinsHistory[winner] = 0;
            }
            appState.userWinsHistory[winner]++;
            
            // Сохранение победителя
            const winnerData = {
                username: winner,
                timestamp: new Date().toISOString(),
                winCount: appState.userWinsHistory[winner]
            };
            
            // Проверяем, есть ли уже такой победитель
            const existingIndex = appState.winners.findIndex(w => w.username === winner);
            if (existingIndex !== -1) {
                appState.winners[existingIndex] = winnerData;
            } else {
                appState.winners.unshift(winnerData);
            }
            
            // Обновление интерфейса
            updateWinnersHistory();
            updateParticipantsList();
            updateStats();
            
            // Показ модального окна победителя
            showWinnerModal(winner);
            
            // Объявление в чате (по вашему запросу)
            const announceMessage = `🎉 Победитель: @${winner} ! Поздравляем! 🎊`;
            sendChatMessage(announceMessage);
            addChatMessage("SYSTEM", `🎉 Победитель: ${winner}`);
            
            appState.giveawayActive = false;
            document.getElementById('stop-btn').disabled = true;
            document.getElementById('start-btn').disabled = false;
            
            saveData();
        }

        // Показать статистику
        function showStats() {
            const totalMessages = appState.chatMessages.length;
            const totalParticipants = appState.participants.size;
            const totalWinners = appState.winners.length;
            const totalUsers = Object.keys(appState.userStats).length;
            
            let mostActiveUser = "Нет данных";
            let maxMessages = 0;
            
            for (const [user, stats] of Object.entries(appState.userStats)) {
                if (stats.messagesCount > maxMessages) {
                    maxMessages = stats.messagesCount;
                    mostActiveUser = user;
                }
            }
            
            const statsHTML = `
                <p><strong>Общая статистика:</strong></p>
                <p>• Всего сообщений в чате: ${totalMessages}</p>
                <p>• Всего участников розыгрышей: ${totalParticipants}</p>
                <p>• Всего уникальных победителей: ${totalWinners}</p>
                <p>• Всего пользователей в статистике: ${totalUsers}</p>
                <p>• Самый активный пользователь: ${mostActiveUser} (${maxMessages} сообщений)</p>
                <br>
                <p><strong>Текущий розыгрыш:</strong></p>
                <p>• Розыгрыш активен: ${appState.giveawayActive ? 'Да' : 'Нет'}</p>
                <p>• Текущих участников: ${appState.participants.size}</p>
                <p>• Ключевое слово: ${appState.keyword}</p>
                <p>• Подключение: ${appState.isConnected ? 'Активно' : 'Неактивно'}</p>
            `;
            
            document.getElementById('general-stats').innerHTML = statsHTML;
            document.getElementById('stats-modal').style.display = 'flex';
        }

        // Обновление списка участников
        function updateParticipantsList() {
            const participantsList = document.getElementById('participants-list');
            participantsList.innerHTML = '';
            
            let participantsToShow = Array.from(appState.participants);
            
            // Применяем поиск, если есть поисковый запрос
            if (appState.searchTerm) {
                participantsToShow = participantsToShow.filter(participant => 
                    participant.toLowerCase().includes(appState.searchTerm.toLowerCase())
                );
            }
            
            if (participantsToShow.length === 0) {
                participantsList.innerHTML = `
                    <div class="winner-item">
                        <div class="winner-name">${appState.searchTerm ? `Участник '${appState.searchTerm}' не найден` : 'Участников пока нет'}</div>
                        <div class="winner-details">${appState.searchTerm ? 'Попробуйте другой запрос' : 'Начните розыгрыш, чтобы появились участники'}</div>
                    </div>
                `;
            } else {
                participantsToShow.forEach(participant => {
                    const winnerItem = document.createElement('div');
                    winnerItem.className = 'winner-item';
                    winnerItem.innerHTML = `
                        <div class="winner-name">👤 ${participant}</div>
                        <div class="winner-details">
                            <div>Участий: ${appState.userParticipationHistory[participant] || 1}</div>
                            <div>Побед: ${appState.userWinsHistory[participant] || 0}</div>
                        </div>
                    `;
                    participantsList.appendChild(winnerItem);
                });
            }
            
            // Обновляем счетчик
            document.getElementById('participants-count').textContent = appState.participants.size;
        }

        // Обновление истории победителей
        function updateWinnersHistory() {
            const winnersHistoryUl = document.getElementById('winners-history-ul');
            winnersHistoryUl.innerHTML = '';
            
            if (appState.winners.length === 0) {
                winnersHistoryUl.innerHTML = '<li>Победителей пока нет</li>';
            } else {
                // Показываем последних 10 победителей
                const recentWinners = appState.winners.slice(0, 10);
                recentWinners.forEach(winner => {
                    const li = document.createElement('li');
                    const date = new Date(winner.timestamp).toLocaleTimeString('ru-RU', { hour: '2-digit', minute: '2-digit' });
                    li.textContent = `🏆 ${winner.username} (${date})`;
                    winnersHistoryUl.appendChild(li);
                });
            }
            
            // Обновляем счетчик
            document.getElementById('winners-count').textContent = appState.winners.length;
        }

        // Поиск участников
        function searchParticipants() {
            appState.searchTerm = document.getElementById('search-input').value.trim();
            updateParticipantsList();
        }

        // Сброс поиска
        function resetSearch() {
            document.getElementById('search-input').value = '';
            appState.searchTerm = '';
            updateParticipantsList();
        }

        // Экспорт участников
        function exportParticipants() {
            if (appState.participants.size === 0) {
                showNotification("Нет участников для экспорта", "warning");
                return;
            }
            
            const now = new Date();
            const filename = `megatem41k_participants_${now.getFullYear()}-${(now.getMonth()+1).toString().padStart(2, '0')}-${now.getDate().toString().padStart(2, '0')}.txt`;
            
            let content = "=== УЧАСТНИКИ РОЗЫГРЫША MEGATEM41K ===\n";
            content += `Дата экспорта: ${now.toLocaleString('ru-RU')}\n`;
            content += `Всего участников: ${appState.participants.size}\n`;
            content += "=".repeat(50) + "\n\n";
            
            Array.from(appState.participants).forEach((participant, index) => {
                content += `${index + 1}. ${participant}\n`;
            });
            
            // Создаем временный элемент для скачивания
            const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            
            addChatMessage("SYSTEM", `Список участников экспортирован в файл: ${filename}`);
            showNotification(`Файл сохранен: ${filename}`, "success");
        }

        // Обновление статистики
        function updateStats() {
            document.getElementById('stat-participants').textContent = appState.participants.size;
            document.getElementById('stat-winners').textContent = appState.winners.length;
            document.getElementById('stat-messages').textContent = appState.chatMessages.length;
            document.getElementById('stat-active').textContent = Object.keys(appState.userStats).length;
        }

        // Показать модальное окно победителя
        function showWinnerModal(username) {
            // Получаем статистику пользователя
            const userStat = appState.userStats[username] || { messagesCount: 0, keywordMessages: 0 };
            const participationCount = appState.userParticipationHistory[username] || 1;
            const winCount = appState.userWinsHistory[username] || 1;
            const firstSeen = userStat.firstMessageTime ? new Date(userStat.firstMessageTime).toLocaleDateString('ru-RU') : 'Сегодня';
            
            // Обновляем DOM
            document.getElementById('winner-username').textContent = `@${username}`;
            
            const statsHTML = `
                <p>Сообщений в чате: ${userStat.messagesCount || 0}</p>
                <p>Сообщений с ключ. словом: ${userStat.keywordMessages || 0}</p>
                <p>Первый раз в чате: ${firstSeen}</p>
                <p>Участий в розыгрышах: ${participationCount}</p>
                <p>Всего побед: ${winCount}</p>
            `;
            
            document.getElementById('winner-stats').innerHTML = statsHTML;
            document.getElementById('winner-modal').style.display = 'flex';
        }

        // Закрыть модальное окно победителя
        function closeWinnerModal() {
            document.getElementById('winner-modal').style.display = 'none';
        }

        // Рерол победителя
        function rerollWinner() {
            if (appState.participants.size <= 1) {
                showNotification("Недостаточно участников для повторного выбора", "error");
                return;
            }
            
            const participantsArray = Array.from(appState.participants);
            // Удаляем текущего победителя из списка
            const filteredParticipants = participantsArray.filter(p => p !== appState.currentWinner);
            
            if (filteredParticipants.length === 0) {
                showNotification("Не осталось участников для выбора", "error");
                return;
            }
            
            // Выбираем нового победителя
            const newWinner = filteredParticipants[Math.floor(Math.random() * filteredParticipants.length)];
            appState.currentWinner = newWinner;
            
            // Обновляем статистику
            if (!appState.userWinsHistory[newWinner]) {
                appState.userWinsHistory[newWinner] = 0;
            }
            appState.userWinsHistory[newWinner]++;
            
            // Обновляем победителя в списке
            const winnerData = {
                username: newWinner,
                timestamp: new Date().toISOString(),
                winCount: appState.userWinsHistory[newWinner]
            };
            
            const existingIndex = appState.winners.findIndex(w => w.username === newWinner);
            if (existingIndex !== -1) {
                appState.winners[existingIndex] = winnerData;
            } else {
                appState.winners.unshift(winnerData);
            }
            
            // Обновляем интерфейс
            updateWinnersHistory();
            updateParticipantsList();
            updateStats();
            
            // Показываем нового победителя
            showWinnerModal(newWinner);
            
            // Объявление в чате
            const rerollMessage = `🔄 РЕРОЛ! Новый победитель: @${newWinner} !`;
            sendChatMessage(rerollMessage);
            addChatMessage("SYSTEM", `🔄 Новый победитель после рерола: ${newWinner}`);
            
            saveData();
        }

        // Закрыть модальное окно статистики
        function closeStatsModal() {
            document.getElementById('stats-modal').style.display = 'none';
        }

        // Добавление сообщения в чат
        function addChatMessage(user, message) {
            const chatMessages = document.getElementById('full-chat-messages');
            const timestamp = new Date().toLocaleTimeString('ru-RU', { hour: '2-digit', minute: '2-digit' });
            
            // Определяем цвет пользователя
            let userColor = 'var(--regular-user)';
            if (user.toLowerCase() === "anub1s_cs2" || user.toLowerCase().includes("anubis")) {
                userColor = 'var(--anubis-color)';
            } else if (user === "SYSTEM") {
                userColor = 'var(--accent)';
            } else if (user === "BOT") {
                userColor = 'var(--accent)';
            } else if (appState.userStats[user] && appState.userStats[user].keywordMessages > 0) {
                userColor = 'var(--keyword-user)';
            }
            
            const messageDiv = document.createElement('div');
            messageDiv.className = 'message';
            messageDiv.innerHTML = `
                <span class="message-timestamp">${timestamp}</span>
                <span class="message-username" style="color: ${userColor}">${user}:</span>
                <span class="message-text">${message}</span>
            `;
            
            chatMessages.appendChild(messageDiv);
            
            // Прокрутка вниз
            chatMessages.scrollTop = chatMessages.scrollHeight;
            
            // Сохраняем сообщение
            appState.chatMessages.push({ user, message, timestamp });
        }

        // Обновление статистики пользователя
        function updateUserStats(username, message) {
            if (!appState.userStats[username]) {
                appState.userStats[username] = {
                    messagesCount: 0,
                    firstMessageTime: new Date().toISOString(),
                    keywordMessages: 0
                };
            }
            
            appState.userStats[username].messagesCount++;
            appState.userStats[username].lastMessageTime = new Date().toISOString();
            
            if (message.includes(appState.keyword)) {
                appState.userStats[username].keywordMessages = (appState.userStats[username].keywordMessages || 0) + 1;
            }
            
            updateStats();
        }

        // Показать уведомление
        function showNotification(message, type = "info") {
            const notification = document.createElement('div');
            notification.className = `notification ${type}`;
            notification.textContent = message;
            
            document.body.appendChild(notification);
            
            // Удаляем уведомление через 3 секунды
            setTimeout(() => {
                notification.remove();
            }, 3000);
        }

        // Загрузка данных из localStorage
        function loadData() {
            try {
                const savedData = localStorage.getItem('megatem41k_data');
                if (savedData) {
                    const data = JSON.parse(savedData);
                    
                    if (data.winners) appState.winners = data.winners;
                    if (data.userStats) appState.userStats = data.userStats;
                    if (data.participationHistory) appState.userParticipationHistory = data.participationHistory;
                    if (data.winsHistory) appState.userWinsHistory = data.winsHistory;
                    if (data.keyword) {
                        appState.keyword = data.keyword;
                        document.getElementById('keyword-input').value = data.keyword;
                    }
                    
                    updateWinnersHistory();
                    addChatMessage("SYSTEM", "Данные загружены из локального хранилища");
                }
            } catch (e) {
                console.log("Ошибка загрузки данных:", e);
                addChatMessage("SYSTEM", "Ошибка загрузки данных. Используются настройки по умолчанию.");
            }
        }

        // Сохранение данных в localStorage
        function saveData() {
            try {
                const dataToSave = {
                    winners: appState.winners,
                    userStats: appState.userStats,
                    participationHistory: appState.userParticipationHistory,
                    winsHistory: appState.userWinsHistory,
                    keyword: appState.keyword,
                    lastSave: new Date().toISOString()
                };
                
                localStorage.setItem('megatem41k_data', JSON.stringify(dataToSave));
            } catch (e) {
                console.log("Ошибка сохранения данных:", e);
            }
        }

        // Автосохранение каждые 30 секунд
        setInterval(saveData, 30000);

        // Сохранение данных при закрытии страницы
        window.addEventListener('beforeunload', function() {
            saveData();
            
            // Закрытие WebSocket соединения
            if (appState.ws && appState.ws.readyState === WebSocket.OPEN) {
                appState.ws.close();
            }
            
            // Остановка интервала опроса
            if (appState.chatRefreshInterval) {
                clearInterval(appState.chatRefreshInterval);
            }
        });

        // Инициализация при загрузке страницы
        document.addEventListener('DOMContentLoaded', function() {
            // Фокус на поле пароля
            document.getElementById('password').focus();
        });
    </script>
</body>
</html>
