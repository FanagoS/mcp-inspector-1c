# MCP Inspector для 1С

[![Версия 1.10.0](https://img.shields.io/badge/version-1.10.0-6554D9)](https://github.com/FanagoS/mcp-inspector-1c/releases) ![Windows x64](https://img.shields.io/badge/Windows-x64-155B80) [![Нейро 1С](https://img.shields.io/badge/Neuro-1C-00856B)](https://github.com/FanagoS/neuro-1c)

MCP Inspector подключает ИИ-ассистента к локальной выгрузке XML и BSL и к опубликованной базе 1С. Через MCP доступны поиск по коду, анализ метаданных, запросы к данным и диагностика отчётов.

[![Инфостарт](assets/infostart-logo.svg)](https://infostart.ru/1c/articles/2896820/)

[Как я учу ИИ разбираться в самописной 1С с 1,5 млн строк кода](https://infostart.ru/1c/articles/2896820/) · Материал готовится к публикации.

**[Открыть на сайте](https://neuro-1c.ru/products/7) · [Быстрый старт](docs/start.md) · [Скачать примеры ZIP](https://github.com/FanagoS/mcp-inspector-1c/releases/download/v1.10.0/mcp-inspector-1c-starter.zip) · [Вопросы и ошибки](https://github.com/FanagoS/mcp-inspector-1c/issues/new/choose)**

## [Что нового в 1.10.0](https://github.com/FanagoS/mcp-inspector-1c/releases/tag/v1.10.0)

**Условие задачи.** При смене способа доставки в заказе нужно напомнить проверить адрес. При смене перевозчика напоминания быть не должно. Оба поля могут вызывать один обработчик. Как понять, куда добавить условие и как проверить обе ветви?

1. Найдите поля, обработчик и вызов сервера через `task_analysis`. Сверьте последствия в `impact_analysis` и получите подтверждённые правила проекта через `atlas_context`.
2. Проверьте имена и параметры с помощью `bsl_check`. Выберите готовый проект расширения и разрешённые тесты для `extension_trial`.
3. Через `debug_session` сравните остановки в управляемом клиенте и ServerEmulation на изолированной файловой копии.

[Пройти пример по шагам](docs/development.md) · [Примеры MCP в JSON](examples/development.example.json) · [Все 37 инструментов](docs/tools.md)

**Проверка данных.** Исправлены пять операций. Если журнал или таблица пришли в повреждённом виде, это больше не выглядит как отсутствие записей. Сведения о конфигурации и типе формы зависят от подтверждённого источника. [Как читать ошибки и ограничения выборки](docs/development.md#limits).

**Обновление.** Сохраните `config.json` и служебное расширение `NI_Inspector` 1.0.1. Inspector можно использовать самостоятельно. Для контекста по графу, правил, проверки BSL и точек отладки нужен отдельно активированный [Атлас 1.9.0](https://neuro-1c.ru/products/16). С 1.8.0 остаются доступны прежние поиск, граф и карточки.

[Переход с 1.9.1 и возврат](docs/start.md#upgrade) · [Проверки Excel, СКД и YAxUnit](docs/checks.md) · [История версий](CHANGELOG.md)

[![Видео о разборе отчёта 1С](assets/cover.jpg)](https://neuro-1c.ru/products/7#product-video)

[Демонстрация предыдущей версии](https://neuro-1c.ru/products/7#product-video) · [Сценарии работы](docs/cases.md) · [Условия и стоимость](https://neuro-1c.ru/products/7#price) · [Личный кабинет](https://account.neuro-1c.ru/licenses)

## Подключение

1. [Подготовьте тестовую базу](docs/start.md) и отдельную учётную запись с правами чтения. В [config.example.json](settings/config.example.json) замените вымышленный адрес.
2. Выберите клиент и добавьте секцию в его настройки. [Как передать переменные окружения](docs/clients.md).
3. Сверьте список подключений и доступность сервиса базы по [инструкции](docs/start.md).

| Codex | Claude Code | Cursor |
|:---:|:---:|:---:|
| [Настройки TOML](settings/codex.example.toml) | [Настройки JSON](settings/claude-code.example.json) | [Настройки JSON](settings/cursor.example.json) |

<details>
<summary>Какие данные доступны помощнику?</summary>

Для поиска по модулям нужна локальная выгрузка. Сервис 1С обрабатывает запросы с правами указанного пользователя. В шаблоне отключено выполнение произвольного кода BSL. Ограничьте чтение в самой 1С и проверьте, какие сведения разрешено передавать выбранной модели. [Подробнее о данных](https://neuro-1c.ru/products/7#privacy)

</details>

## Как продолжить разбор в новом чате

[«Атлас кода»](https://github.com/FanagoS/atlas-code-1c) хранит проверенные решения рядом с графом конфигурации. После [настройки связи](https://neuro-1c.ru/products/7#atlas-context) попросите `atlas_context` найти прошлое расследование и сверьте найденную карточку с текущей выгрузкой. Для интеграции нужны обе программы. Inspector можно использовать отдельно.

## Обновления и помощь

[История версий](CHANGELOG.md) · [Выпуски на GitHub](https://github.com/FanagoS/mcp-inspector-1c/releases) · [Все обращения](https://github.com/FanagoS/mcp-inspector-1c/issues)

[Сообщить об ошибке](https://github.com/FanagoS/mcp-inspector-1c/issues/new?template=01-bug.yml) · [Помощь с настройкой](https://github.com/FanagoS/mcp-inspector-1c/issues/new?template=02-setup.yml) · [Предложить улучшение](https://github.com/FanagoS/mcp-inspector-1c/issues/new?template=03-idea.yml)

Чтобы узнавать о новых выпусках, выберите **Watch → Custom → Releases**. В открытых обсуждениях используйте только учебные данные. Вопрос по заказу на сайте отправьте в [закрытую поддержку](https://account.neuro-1c.ru/contact?topic=support). Для заказа на Инфостарте используйте поддержку площадки.

Здесь доступны документация и учебные материалы. Программа коммерческая. Исходный код, лицензии и установочные файлы в этот репозиторий не входят. [Все проекты Нейро 1С](https://github.com/FanagoS/neuro-1c)
