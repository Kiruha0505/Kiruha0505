<img src="./assets/header.svg" width="100%" alt="Kiruha0505 — Full-stack developer. Python, TypeScript, React, FastAPI">

Я **фулстек-разработчик**. Отвечаю за полный цикл разработки веб-приложений — от выбора архитектуры до запуска и сопровождения.

Проектирую базы данных и API, пишу серверную логику на **Python** и разрабатываю интерфейсы на **React и TypeScript**. Автоматизирую тестирование и сборку, настраиваю развёртывание в **Docker** и мониторинг сервисов.

## [LogVision 3D](https://github.com/Kiruha0505/LogVision3D) · Анализ логов

Когда сразу несколько сервисов сообщают об ошибках, с чего начать проверку? В LogVision 3D можно выбрать группу с высоким приоритетом на 3D-карте, увидеть затронутые сервисы и проследить один запрос по журналу событий.

[![Карта инцидентов в LogVision 3D на синтетических данных](https://raw.githubusercontent.com/Kiruha0505/LogVision3D/main/docs/map.jpg)](https://github.com/Kiruha0505/LogVision3D)

- **Обработка данных.** MiniLM строит векторы русских и английских сообщений, HDBSCAN объединяет похожие ошибки. Модель работает локально на CPU.
- **Интерфейс.** React и Three.js отображают группы ошибок. Через WebSocket приходят уведомления об обновлении карты.
- **Проверка нагрузки.** В трёх 30-секундных сериях система приняла 63 000 синтетических событий. Все идентификаторы сверены с записями в ClickHouse.

[Запустить локально](https://github.com/Kiruha0505/LogVision3D#запуск-за-несколько-шагов) · [Попробовать тестовые логи](https://github.com/Kiruha0505/LogVision3D/blob/main/docs/sources.md#тестовый-набор-live) · [Методика тестирования](https://github.com/Kiruha0505/LogVision3D/blob/main/docs/load.md) · [CI](https://github.com/Kiruha0505/LogVision3D/actions/workflows/ci.yml)

## Технологии

**Сервер** · Python, FastAPI, Flask, REST, WebSocket<br>
**Интерфейс** · TypeScript, JavaScript, React, Three.js, Leaflet<br>
**Данные** · PostgreSQL, ClickHouse, Redis, scikit-learn, ONNX Runtime<br>
**Развёртывание** · Docker Compose, Nginx, GitHub Actions
