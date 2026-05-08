<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Нейросети в учёбе: помощник или угроза?</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #f5f7fa;
            color: #2c3e50;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            color: white;
            padding: 40px 20px;
            text-align: center;
        }
        header h1 {
            font-size: 2.4em;
            margin-bottom: 10px;
        }
        header p {
            font-size: 1.2em;
            opacity: 0.9;
        }
        nav {
            background: white;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
        }
        nav a {
            display: block;
            padding: 15px 25px;
            text-decoration: none;
            color: #2c3e50;
            font-weight: 500;
            transition: 0.3s;
        }
        nav a:hover {
            background: #eef2f7;
            color: #1e3c72;
        }
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 30px 20px;
        }
        section {
            margin-bottom: 50px;
        }
        h2 {
            font-size: 2em;
            margin-bottom: 20px;
            color: #1e3c72;
            border-bottom: 3px solid #2a5298;
            padding-bottom: 10px;
            display: inline-block;
        }
        .card {
            background: white;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            padding: 25px;
            margin: 20px 0;
        }
        .flex-row {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }
        .flex-col {
            flex: 1;
            min-width: 250px;
        }
        .chart-bar {
            background: #eef2f7;
            border-radius: 8px;
            margin: 10px 0;
            overflow: hidden;
            height: 30px;
            position: relative;
        }
        .chart-fill {
            height: 100%;
            background: #2a5298;
            text-align: right;
            padding-right: 8px;
            color: white;
            font-weight: bold;
            line-height: 30px;
            border-radius: 8px;
        }
        .chart-label {
            margin-bottom: 4px;
            font-weight: 500;
        }
        .tip {
            background: #e8f0fe;
            border-left: 5px solid #2a5298;
            padding: 15px 20px;
            margin: 15px 0;
            border-radius: 6px;
        }
        footer {
            text-align: center;
            padding: 20px;
            background: #1e3c72;
            color: white;
            margin-top: 40px;
        }
        @media (max-width: 600px) {
            header h1 {
                font-size: 1.8em;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>🧠 Нейросети в учёбе</h1>
        <p>Помощник или угроза образованию? Исследовательский проект, 10 класс</p>
    </header>
    <nav>
        <a href="#about">О проекте</a>
        <a href="#poll">Результаты опроса</a>
        <a href="#guide">Как использовать с умом</a>
        <a href="#risks">Риски</a>
    </nav>

    <div class="container">
        <!-- О проекте -->
        <section id="about">
            <h2>📌 О проекте</h2>
            <div class="card">
                <p><strong>Цель исследования:</strong> выяснить, как нейросети (ChatGPT, GigaChat, YandexGPT) влияют на учёбу старшеклассников, и разработать рекомендации по их эффективному использованию.</p>
                <p><strong>Методы:</strong> анализ литературы, анонимный онлайн-опрос 20 учеников 10 класса, обработка данных.</p>
                <p><strong>Итог:</strong> создан этот сайт-памятка, который поможет школьникам учиться с нейросетями, не теряя самостоятельности.</p>
            </div>
        </section>

        <!-- Результаты опроса -->
        <section id="poll">
            <h2>📊 Результаты опроса (20 респондентов)</h2>
            <div class="flex-row">
                <div class="card flex-col">
                    <h3>Как часто используешь нейросети в учёбе?</h3>
                    <div class="chart-label">Регулярно (несколько раз в неделю)</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:85%">85%</div></div>
                    <div class="chart-label">Периодически</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:10%">10%</div></div>
                    <div class="chart-label">Не использую</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:5%">5%</div></div>
                </div>
                <div class="card flex-col">
                    <h3>Для каких задач?</h3>
                    <div class="chart-label">Поиск информации и источников</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:45%">45%</div></div>
                    <div class="chart-label">Решение задач по математике/физике</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:20%">20%</div></div>
                    <div class="chart-label">Написание сочинений и эссе</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:15%">15%</div></div>
                    <div class="chart-label">Объяснение сложных тем</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:15%">15%</div></div>
                    <div class="chart-label">Другое</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:5%">5%</div></div>
                </div>
            </div>
            <div class="flex-row">
                <div class="card flex-col">
                    <h3>Что делаешь с ответом нейросети?</h3>
                    <div class="chart-label">Переделываю, дополняю своими мыслями</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:85%">85%</div></div>
                    <div class="chart-label">Проверяю по другим источникам</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:10%">10%</div></div>
                    <div class="chart-label">Копирую без изменений</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:5%">5%</div></div>
                </div>
                <div class="card flex-col">
                    <h3>Влияние на оценки</h3>
                    <div class="chart-label">Оценки стали выше</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:55%">55%</div></div>
                    <div class="chart-label">Не изменились</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:20%">20%</div></div>
                    <div class="chart-label">Сложно оценить</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:20%">20%</div></div>
                    <div class="chart-label">Не использую нейросети</div>
                    <div class="chart-bar"><div class="chart-fill" style="width:5%">5%</div></div>
                </div>
            </div>
            <div class="card">
                <h3>Общее отношение: нейросети в учёбе — это...</h3>
                <p>🔹 <strong>35%</strong> — полезный инструмент, если использовать грамотно</p>
                <p>🔹 <strong>35%</strong> — удобно, но есть риск потери знаний</p>
                <p>🔹 <strong>30%</strong> — нейтрально, зависит от ситуации</p>
                <p><em>0% опрошенных считают это списыванием — школьники видят в ИИ рабочий инструмент, но осознают риски.</em></p>
            </div>
        </section>

        <!-- Как использовать нейросети с умом -->
        <section id="guide">
            <h2>✅ Как грамотно использовать нейросети в учёбе</h2>
            <div class="tip">
                <strong>1. Всегда перерабатывай информацию.</strong> Не копируй готовый ответ дословно. Прочитай, осмысли и напиши своими словами.
            </div>
            <div class="tip">
                <strong>2. Проверяй факты.</strong> Нейросети могут «галлюцинировать» — придумывать несуществующие данные. Сравни с учебником или проверенным сайтом.
            </div>
            <div class="tip">
                <strong>3. Используй как репетитора, а не как шпаргалку.</strong> Попроси объяснить тему, задай уточняющие вопросы, но решение задачи найди сам.
            </div>
            <div class="tip">
                <strong>4. Тренируй навык письма без ИИ.</strong> Регулярно пиши сочинения и эссе самостоятельно — нейросеть потом может помочь проверить ошибки.
            </div>
            <div class="tip">
                <strong>5. Помни о конфиденциальности.</strong> Не загружай личные данные, паспортные данные или целые работы — всё, что попадает в чат, может использоваться для обучения модели.
            </div>
        </section>

        <!-- Риски -->
        <section id="risks">
            <h2>⚠️ Основные риски (о чём нужно помнить)</h2>
            <div class="flex-row">
                <div class="card flex-col">
                    <h3>🔻 Академическая честность</h3>
                    <p>Выдавать сгенерированный текст за свой — это форма списывания. В некоторых школах за этим следят.</p>
                </div>
                <div class="card flex-col">
                    <h3>🔻 Потеря навыков мышления</h3>
                    <p>Если постоянно перекладывать умственную работу на ИИ, собственные способности к анализу и письму ослабевают.</p>
                </div>
                <div class="card flex-col">
                    <h3>🔻 Некритическое доверие</h3>
                    <p>Ответ нейросети может быть логичным, но неверным. Всегда нужно перепроверять ключевые факты.</p>
                </div>
            </div>
        </section>
        <p style="text-align:center; margin-top:30px;"><em>Нейросеть — это инструмент, как калькулятор: помогает, если уметь считать самому. Пользуйся с умом!</em></p>
    </div>
    <footer>
        <p>© 2026 Исследовательский проект, МОУ ИРМО «Пивоваровская СОШ»</p>
    </footer>
</body>
</html>
