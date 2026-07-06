<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Премиум Платформа: Системный Крипто-Трейдинг</title>
    <style>
        :root {
            /* Роскошный глубокий фон с мягким радиальным свечением */
            --bg-color: #0b0f19;
            --main-gradient: radial-gradient(circle at 50% 0%, #17243c 0%, #0b0f19 75%);
            --card-bg: rgba(22, 35, 59, 0.65);
            --sidebar-bg: #0e1624;
            --accent-color: #00f2fe;
            --text-main: #f3f4f6; /* Предельно контрастный, чистый светлый текст */
            --text-muted: #9ca3af;
            --border: rgba(255, 255, 255, 0.08);
            --success: #38ef7d;
            --danger: #ff4e50;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            background: var(--bg-color);
            background-image: var(--main-gradient);
            background-attachment: fixed;
            color: var(--text-main);
            line-height: 1.8; /* Увеличенный шаг строки для легкого чтения */
            display: flex;
            min-height: 100vh;
            -webkit-font-smoothing: antialiased;
        }

        /* --- SIDEBAR NAVIGATION --- */
        .sidebar {
            width: 340px;
            background-color: var(--sidebar-bg);
            border-right: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            position: fixed;
            top: 0;
            bottom: 0;
            left: 0;
            overflow-y: auto;
            z-index: 10;
            box-shadow: 10px 0 30px rgba(0,0,0,0.4);
        }

        .sidebar-header {
            padding: 35px 25px;
            border-bottom: 1px solid var(--border);
        }

        .sidebar-header h2 {
            font-size: 20px;
            font-weight: 800;
            background: linear-gradient(135deg, #00f2fe, #4facfe);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .sidebar-header p {
            font-size: 13px;
            color: var(--text-muted);
            margin-top: 6px;
        }

        .nav-list {
            list-style: none;
            padding: 25px 0;
        }

        .nav-item a {
            display: block;
            padding: 14px 25px;
            color: #bcbcbc;
            text-decoration: none;
            font-size: 15px;
            border-left: 4px solid transparent;
            transition: all 0.25s ease;
        }

        .nav-item a:hover {
            background: rgba(255, 255, 255, 0.03);
            color: #fff;
            padding-left: 28px;
        }

        .nav-item.active a {
            background: rgba(0, 242, 254, 0.06);
            color: var(--accent-color);
            border-left-color: var(--accent-color);
            font-weight: 700;
        }

        .nav-category {
            padding: 20px 25px 8px 25px;
            font-size: 12px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: #6b7280;
        }

        /* --- MAIN CONTENT AREA --- */
        .main-container {
            margin-left: 340px;
            flex: 1;
            padding: 60px 50px;
            max-width: 1100px;
        }

        .lesson-section {
            display: none;
            backdrop-filter: blur(10px);
            animation: fadeIn 0.4s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .lesson-section.active {
            display: block;
        }

        .lesson-header {
            margin-bottom: 40px;
            border-bottom: 1px solid var(--border);
            padding-bottom: 25px;
        }

        .lesson-header span {
            color: var(--accent-color);
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1.5px;
        }

        .lesson-header h1 {
            font-size: 38px; /* Крупный выразительный заголовок */
            margin-top: 10px;
            font-weight: 800;
            color: #ffffff;
            letter-spacing: -0.5px;
        }

        p {
            color: #e5e7eb;
            margin-bottom: 25px;
            font-size: 19px; /* Крупный, идеально читаемый текст лекций */
            font-weight: 400;
        }

        h2 {
            font-size: 26px;
            margin: 50px 0 25px 0;
            color: #ffffff;
            font-weight: 700;
        }

        h3 {
            font-size: 21px;
            margin: 35px 0 20px 0;
            color: var(--accent-color);
            font-weight: 600;
        }

        ul, ol {
            margin-bottom: 30px;
            padding-left: 30px;
            color: #e5e7eb;
            font-size: 19px;
        }

        li {
            margin-bottom: 12px;
        }

        li strong {
            color: #ffffff;
        }

        /* --- UI COMPONENTS --- */
        .callout-box {
            background: var(--card-bg);
            border-left: 5px solid var(--accent-color);
            padding: 25px;
            border-radius: 0 16px 16px 0;
            margin: 40px 0;
            border-top: 1px solid var(--border);
            border-right: 1px solid var(--border);
            border-bottom: 1px solid var(--border);
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .callout-box strong {
            color: #fff;
            display: block;
            font-size: 20px;
            margin-bottom: 8px;
        }

        .alert-box {
            background: rgba(255, 78, 80, 0.07);
            border-left: 5px solid var(--danger);
            padding: 25px;
            border-radius: 0 16px 16px 0;
            margin: 40px 0;
            border-top: 1px solid rgba(255, 78, 80, 0.15);
            border-right: 1px solid rgba(255, 78, 80, 0.15);
            border-bottom: 1px solid rgba(255, 78, 80, 0.15);
            box-shadow: 0 10px 30px rgba(255, 78, 80, 0.05);
        }

        .alert-box strong {
            color: var(--danger);
            display: block;
            font-size: 20px;
            margin-bottom: 8px;
        }

        .formula-box {
            background: #060913;
            border: 1px dashed rgba(255,255,255,0.15);
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            font-family: monospace;
            font-size: 22px;
            color: #38ef7d;
            margin: 30px 0;
            font-weight: bold;
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
            margin: 35px 0;
        }

        .grid-card {
            background: var(--card-bg);
            padding: 28px;
            border-radius: 16px;
            border: 1px solid var(--border);
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
        }

        .grid-card p {
            font-size: 18px;
        }

        /* --- INTERACTIVE SIMULATION FORM --- */
        .sim-form {
            background: linear-gradient(145deg, rgba(22, 35, 59, 0.9), rgba(14, 22, 36, 0.9));
            padding: 35px;
            border-radius: 24px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            margin: 40px 0;
            box-shadow: 0 20px 50px rgba(0,0,0,0.4);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            font-size: 15px;
            color: var(--text-muted);
            margin-bottom: 8px;
            font-weight: 600;
            text-transform: uppercase;
        }

        .form-group input {
            width: 100%;
            padding: 15px;
            background: #060913;
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 12px;
            color: #fff;
            font-size: 18px;
            transition: all 0.3s;
        }

        .form-group input:focus {
            border-color: var(--accent-color);
            outline: none;
            box-shadow: 0 0 12px rgba(0, 242, 254, 0.25);
        }

        .btn-calc {
            background: linear-gradient(135deg, #00f2fe, #4facfe);
            color: #040814;
            border: none;
            padding: 16px 30px;
            border-radius: 12px;
            font-weight: 800;
            cursor: pointer;
            width: 100%;
            font-size: 18px;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s;
            box-shadow: 0 5px 20px rgba(0, 242, 254, 0.3);
        }

        .btn-calc:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(0, 242, 254, 0.4);
        }

        .sim-result {
            margin-top: 25px;
            padding: 20px;
            background: rgba(56, 239, 125, 0.08);
            border: 1px solid var(--success);
            border-radius: 12px;
            display: none;
            font-size: 19px;
            line-height: 1.8;
        }

        @media (max-width: 1000px) {
            body { flex-direction: column; }
            .sidebar { width: 100%; position: relative; height: auto; border-right: none; border-bottom: 1px solid var(--border); }
            .main-container { margin-left: 0; padding: 30px 20px; }
            .grid-2 { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <!-- SIDEBAR NAVIGATION -->
    <div class="sidebar">
        <div class="sidebar-header">
            <h2>Системный Крипто-Трейдинг</h2>
            <p>Панель ученика • Премиум Версия</p>
        </div>
        <ul class="nav-list">
            <div class="nav-category">Модуль 1: Фундамент</div>
            <li class="nav-item active" onclick="switchLesson('m1-l1', this)"><a href="#">1.1. Настройка терминала и Безопасность</a></li>
            <li class="nav-item" onclick="switchLesson('m1-l2', this)"><a href="#">1.2. Спот против Фьючерсов. Ордера</a></li>
            
            <div class="nav-category">Модуль 2: Логика Smart Money</div>
            <li class="nav-item" onclick="switchLesson('m2-l1', this)"><a href="#">2.1. Крупный игрок и Ликвидность</a></li>
            <li class="nav-item" onclick="switchLesson('m2-l2', this)"><a href="#">2.2. Структура рынка: BOS, ChoCh, FVG</a></li>
            
            <div class="nav-category">Модуль 3: Риск-Менеджмент</div>
            <li class="nav-item" onclick="switchLesson('m3-l1', this)"><a href="#">3.1. Математика выживания: Правило 1%</a></li>
            <li class="nav-item" onclick="switchLesson('m3-l2', this)"><a href="#">3.2. Калькулятор позиции и Дневник</a></li>
            
            <div class="nav-category">Модуль 4: Психология</div>
            <li class="nav-item" onclick="switchLesson('m4-l1', this)"><a href="#">4.1. Гормоны и Тильт. Чек-лист профи</a></li>
        </ul>
    </div>

    <!-- MAIN CONTAINER -->
    <div class="main-container">

        <!-- М1 Л1 -->
        <div id="m1-l1" class="lesson-section active">
            <div class="lesson-header">
                <span>Модуль 1 • Урок 1</span>
                <h1>Настройка рабочего пространства и Безопасность</h1>
            </div>
            <p>Добро пожаловать на первый практический шаг вашего обучения. Трейдинг начинается не с графиков, а с выстраивания цифровой крепости. Если ваш торговый аккаунт уязвим — все дальнейшие заработки не имеют смысла.</p>
            
            <h2>1. Выбор и диверсификация бирж</h2>
            <p>Для безопасной работы мы рекомендуем использовать крупнейшие ликвидные платформы с подтвержденными резервами (Proof of Reserves). Не храните все деньги на одной бирже. Оптимальное разделение капитала: 70% на холодном кошельке (инвестиции), 30% на бирже для активной торговли.</p>
            
            <h2>2. Чек-лист безопасности аккаунта</h2>
            <ul>
                <li><strong>Уникальный Email:</strong> Создайте отдельный почтовый ящик (желательно на защищенном сервисе вроде ProtonMail), который вы больше нигде не используете.</li>
                <li><strong>Сложный пароль:</strong> Пароль от 16 символов, сгенерированный в менеджере паролей. Никаких дат рождений и простых слов.</li>
                <li><strong>Двухфакторная аутентификация (2FA):</strong> Используйте исключительно Google Authenticator или аппаратный ключ YubiKey. <u>Никогда не используйте SMS-подтверждение</u>, так как сим-карту легко клонировать.</li>
                <li><strong>Белый список адресов (Whitelisting):</strong> Включите функцию вывода средств только на заранее одобренные кошельки. Если ваш аккаунт взломают, хакеры не смогут моментально вывести деньги на случайный адрес.</li>
            </ul>

            <div class="callout-box">
                <strong>Важное домашнее задание:</strong>
                Зарегистрируйте аккаунт на выбранной бирже, пройдите верификацию (KYC) и активируйте 2FA через Google Authenticator. Без выполнения этого шага переходить к фьючерсам запрещено.
            </div>
        </div>

        <!-- М1 Л2 -->
        <div id="m1-l2" class="lesson-section">
            <div class="lesson-header">
                <span>Модуль 1 • Урок 2</span>
                <h1>Спот против Фьючерсов. Типы рыночных ордеров</h1>
            </div>
            <p>Понимание механики исполнения ордеров и разделения рынков избавляет новичка от 50% глупых технических потерь капитала.</p>
            
            <div class="grid-2">
                <div class="grid-card">
                    <h3>Спотовый рынок (Spot)</h3>
                    <p>Рынок реального обмена активами. Вы покупаете Биткоин, и он становится вашей физической собственностью. Здесь нет кредитных плеч и риска ликвидации. Если цена упадет на 50%, у вас останется то же количество монет, просто они будут временно дешевле стоить.</p>
                </div>
                <div class="grid-card">
                    <h3>Фьючерсный рынок (Futures)</h3>
                    <p>Рынок контрактов на цену актива. Вы торгуете не самой монетой, а обязательством. Позволяет зарабатывать как на росте (Long), так и на падении (Short). Здесь используется кредитное плечо, которое увеличивает риск полной ликвидации позиции.</p>
                </div>
            </div>

            <h2>Основные типы ордеров на бирже</h2>
            <ol>
                <li><strong>Маркет-ордер (Market):</strong> Покупка или продажа по текущей доступной рыночной цене прямо сейчас. Исполняется мгновенно. Минус: берется повышенная комиссия биржи за сбор ликвидности.</li>
                <li><strong>Лимитный ордер (Limit):</strong> Заявка на покупку по цене ниже текущей, либо на продажу по цене выше текущей. Помещается в "стакан" ордеров. Исполняется только тогда, когда цена дойдет до указанного вами уровня. Комиссия ниже.</li>
                <li><strong>Стоп-Лосс (Stop-Loss):</strong> Защитный ордер. Если вы купили актив по $60,000, а цена пошла вниз, Стоп-Лосс автоматически закроет вашу сделку, например, на $59,000, ограничив ваш убыток.</li>
                <li><strong>Тейк-Профит (Take-Profit):</strong> Ордер на фиксацию прибыли. Автоматически закрывает сделку в плюс при достижении целевой отметки.</li>
            </ol>

            <div class="alert-box">
                <strong>Критическая ошибка:</strong>
                Никогда не открывайте сделку на фьючерсах без одновременного выставления Stop-Loss. Торговля без стопа гарантированно ведет к ликвидации всего счета при первой же рыночной аномалии.
            </div>
        </div>

        <!-- М2 Л1 -->
        <div id="m2-l1" class="lesson-section">
            <div class="lesson-header">
                <span>Модуль 2 • Урок 1</span>
                <h1>Логика Smart Money: Кто такой крупный игрок?</h1>
            </div>
            <p>Классический технический анализ (линии тренда, треугольники, индикаторы вроде RSI) был придуман в прошлом веке для фондового рынка. На современном высоколиквидном крипторынке классические фигуры служат лишь одной цели — заманить толпу в ловушку для сбора ликвидности.</p>
            
            <h2>Концепция умного капитала (Smart Money)</h2>
            <p>Крупные игроки (институциональные фонды, маркетмейкеры, банки) обладают огромными объемами капитала. Они не могут просто взять и купить Биткоин на $500 млн по текущей цене — они вызовут вертикальный взлет цены и купят невыгодно. Чтобы набрать свою позицию, крупному игроку нужно найти продавцов. Иными словами, ему нужна <strong>ликвидность</strong>.</p>
            
            <h2>Где прячется ликвидность толпы?</h2>
            <p>Ликвидность — это скопление защитных стоп-лоссов розничных трейдеров. Розничные трейдеры обучены книжками прятать свои стопы за явные уровни поддержки и сопротивления. Крупный игрок умышленно толкает цену за этот уровень, активирует тысячи стоп-лоссов (которые превращаются в рыночные заявки на продажу/покупку), выкупает этот объем у паникующей толпы и уводит цену в противоположную сторону.</p>

            <div class="callout-box">
                <strong>Смена парадигмы:</strong>
                Профессиональный трейдер не ищет точку входа "как все". Он ищет, где стоят стоп-лоссы толпы, ждет, пока крупный игрок их снимет (манипуляция), и только после этого заходит в рынок вместе с Умными Деньгами.
            </div>
        </div>

        <!-- М2 Л2 -->
        <div id="m2-l2" class="lesson-section">
            <div class="lesson-header">
                <span>Модуль 2 • Урок 2</span>
                <h1>Структура рынка: Механика BOS, ChoCh и Имбаланс (FVG)</h1>
            </div>
            <p>Чтобы понимать контекст графика без индикаторов, мы используем три фундаментальных элемента структуры Smart Money.</p>
            
            <h3>1. Направление тренда и слом структуры (BOS и ChoCh)</h3>
            <ul>
                <li><strong>BOS (Break of Structure):</strong> Продолжение текущего тренда. На восходящем тренде каждый новый пик (High) и каждый спад (Low) выше предыдущего. Когда цена пробивает предыдущий пик и закрепляется — это BOS.</li>
                <li><strong>ChoCh (Change of Character):</strong> Слом тренда. Происходит, когда цена на восходящем тренде разворачивается и пробивает вниз самый последний защитный уровень (минимум), который дал импульс. Это первый сигнал того, что инициативу перехватил крупный продавец.</li>
            </ul>

            <h3>2. Имбаланс или Дисбаланс цены (FVG — Fair Value Gap)</h3>
            <p>Когда крупный игрок совершает мощный, импульсный рывок цены вверх или вниз, на графике образуется полнотелая свеча с очень маленькими тенями (фитилями). Это означает, что рынок двигался слишком быстро, и алгоритмы исполняли ордера только в одну сторону.</p>
            <p>Такая зона называется <strong>Имбалансом (FVG)</strong>. Рынок всегда стремится к балансу и эффективности, поэтому цена с вероятностью более 80% вернется назад, чтобы перекрыть этот разрыв (хотя бы на 50%) перед продолжением истинного движения. Это идеальная зона для поиска наших лимитных ордеров на вход.</p>

            <div class="grid-2">
                <div class="grid-card">
                    <h4>Как искать точку входа по шагам:</h4>
                    <ol>
                        <li>Ждем слома структуры (ChoCh) на рабочем таймфрейме.</li>
                        <li>Находим на импульсной свече зону FVG (Имбаланс).</li>
                        <li>Выставляем лимитный ордер на перекрытие этой неэффективности.</li>
                        <li>Прячем Стоп-Лосс за точку начала разворотного импульса.</li>
                    </ol>
                </div>
            </div>
        </div>

        <!-- М3 Л1 -->
        <div id="m3-l1" class="lesson-section">
            <div class="lesson-header">
                <span>Модуль 3 • Урок 1</span>
                <h1>Математика выживания: Жесткое правило 1%</h1>
            </div>
            <p>Вы можете идеально знать концепцию Smart Money, но если вы некорректно управляете объемами — вы сольете свой депозит. Трейдинг — это бизнес управления рисками, а не угадывания прибыли.</p>
            
            <h2>Закон сохранения капитала</h2>
            <p>В любой сделке ваш риск должен быть фиксированным. Профессиональный стандарт: <strong>не более 1% от общего депозита на одну сделку.</strong></p>
            
            <div class="formula-box">
                Ваш Риск = Депозит × 0.01
            </div>

            <p>Если ваш торговый баланс равен $1,000, то при срабатывании вашего ордера Стоп-Лосс вы должны потерять ровно $10. Не $50, не $100 и тем более не весь депозит. Сколько бы монет вы ни купили, с каким бы кредитным плечом вы ни зашли — сумма потери всегда статична.</p>

            <h2>Соотношение Риска и Прибыли (Risk to Reward — R:R)</h2>
            <p>Мы заходим в сделки только тогда, когда потенциальная прибыль превышает наш контролируемый риск минимум в 3 раза. То есть соотношение <strong>R:R = 1:3</strong>.</p>
            
            <div class="callout-box">
                <strong>Сила математического ожидания:</strong>
                Представьте, что вы сделали 10 сделок. Из них 7 оказались убыточными (-7%), и только 3 закрылись по Тейк-Профиту в соотношении 1:3 (+9%).
                <br><br>
                Итог: 9% - 7% = <strong>+2% чистой прибыли к депозиту</strong>, несмотря на то, что 70% ваших решений были ошибочными! Это и есть секрет профессионального трейдинга.
            </div>
        </div>

        <!-- М3 Л2 -->
        <div id="m3-l2" class="lesson-section">
            <div class="lesson-header">
                <span>Модуль 3 • Урок 2</span>
                <h1>Калькулятор объема позиции и Дневник Трейдера</h1>
            </div>
            <p>Как рассчитать, на какую сумму открыть сделку, чтобы риск оставался ровно 1%? Для этого используется простая математическая формула, интегрированная в наш интерактивный калькулятор.</p>
            
            <!-- INTERACTIVE SIMULATOR -->
            <div class="sim-form">
                <h3>Интерактивный симулятор объема позиции</h3>
                <p>Заполните параметры, чтобы узнать точный объем сделки под риск 1%.</p>
                
                <div class="form-group">
                    <label>Ваш общий депозит ($)</label>
                    <input type="number" id="sim-dep" value="1000">
                </div>
                <div class="form-group">
                    <label>Цена входа в сделку ($)</label>
                    <input type="number" id="sim-entry" value="60000">
                </div>
                <div class="form-group">
                    <label>Цена вашего Стоп-Лосса ($)</label>
                    <input type="number" id="sim-stop" value="59000">
                </div>
                
                <button class="btn-calc" onclick="calculatePosition()">Рассчитать позицию</button>
                
                <div id="sim-result" class="sim-result"></div>
            </div>

            <h2>Ведение Дневника Трейдера</h2>
            <p>Дневник — это зеркало вашей дисциплины. Каждая сделка должна быть зафиксирована по следующим параметрам:</p>
            <ul>
                <li>Дата и торговая пара (например, BTC/USDT).</li>
                <li>Скриншот графика ДО входа (логика: почему я вхожу).</li>
                <li>Скриншот графика ПОСЛЕ закрытия сделки.</li>
                <li>Эмоциональное состояние (спокоен, взволнован, спешу).</li>
                <li>Итоговый результат в $ и процентах риска (например, +3R или -1R).</li>
            </ul>
        </div>

        <!-- М4 Л1 -->
        <div id="m4-l1" class="lesson-section">
            <div class="lesson-header">
                <span>Модуль 4 • Урок 1</span>
                <h1>Биохимия трейдинга: Борьба с Тильтом и FOMO</h1>
            </div>
            <p>Главный враг трейдера находится не по ту сторону монитора. Он сидит в вашей голове. Биржа — это идеальный триггер для выработки дофамина, кортизола и адреналина.</p>
            
            <h2>Что такое Тильт и как он убивает счета</h2>
            <p>Тильт — это состояние эмоционального шока, вызванное серией убытков или крупной потерей. В этот момент у человека отключается неокортекс (рациональное мышление) и включается лимбическая система (древний мозг: бей или беги). Трейдер начинает неосознанно завышать лоты, открывать хаотичные сделки, чтобы "отыграться у рынка", что за считанные минуты приводит к полному уничтожению депозита.</p>

            <h2>Жесткие правила борьбы с эмоциями</h2>
            <ol>
                <li><strong>Правило двух стопов:</strong> Если вы получили 2 убыточные сделки подряд за один день — вы закрываете торговый терминал и выключаете компьютер до следующего утра. Рынок никуда не убежит, а ваш мозг должен остыть.</li>
                <li><strong>Чек-лист перед сделкой:</strong> Вы не имеете права нажать кнопку "Купить" или "Продать", пока не поставите галочки напротив каждого пункта вашей торговой стратегии. Нет системного совпадения факторов — нет сделки.</li>
                <li><strong>Физическая разрядка:</strong> Почувствовали злость или сильное возбуждение от прибыли? Сделайте 20 приседаний или выйдите на прогулку. Верните тело в нейтральное состояние.</li>
            </ol>

            <div class="alert-box">
                <strong>Поздравляем с прохождением теоретической части курса!</strong>
                <br>
                Вы освоили базу системного подхода. Ваша следующая задача — открыть демо-счет (Paper Trading) или завести минимальные $50, чтобы начать отработку концепта Smart Money со строгим риском в $0.5 (1%) на одну сделку. Дисциплина бьет класс!
            </div>
        </div>

    </div>

    <!-- SCRIPTS -->
    <script>
        function switchLesson(lessonId, element) {
            const lessons = document.querySelectorAll('.lesson-section');
            lessons.forEach(lesson => lesson.classList.remove('active'));
            
            document.getElementById(lessonId).classList.add('active');
            
            const navItems = document.querySelectorAll('.nav-item');
            navItems.forEach(item => item.classList.remove('active'));
            element.classList.add('active');
            
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function calculatePosition() {
            const deposit = parseFloat(document.getElementById('sim-dep').value);
            const entry = parseFloat(document.getElementById('sim-entry').value);
            const stop = parseFloat(document.getElementById('sim-stop').value);
            
            if (isNaN(deposit) || isNaN(entry) || isNaN(stop) || entry === stop) {
                alert('Пожалуйста, введите корректные числовые значения.');
                return;
            }

            const riskAmount = deposit * 0.01;
            const priceDistancePercent = Math.abs(entry - stop) / entry;
            const positionSizeValue = riskAmount / priceDistancePercent;
            const cryptoAmount = positionSizeValue / entry;

            const resultBox = document.getElementById('sim-result');
            resultBox.style.display = 'block';
            resultBox.innerHTML = `
                <strong>Результаты расчета (Риск 1% = $${riskAmount.toFixed(2)}):</strong><br>
                • Потеря при стопе: <b>$${riskAmount.toFixed(2)}</b><br>
                • Объем позиции (с плечом): <b>$${positionSizeValue.toFixed(2)}</b><br>
                • Объем в монетах: <b>${cryptoAmount.toFixed(5)}</b>
            `;
        }
    </script>
</body>
</html>
