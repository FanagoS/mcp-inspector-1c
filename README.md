# MCP Inspector для 1С

[![Версия 1.1.0](https://img.shields.io/badge/version-1.1.0-6554D9)](https://github.com/FanagoS/mcp-inspector-1c/releases) ![Windows x64](https://img.shields.io/badge/Windows-x64-155B80) [![Нейро 1С](https://img.shields.io/badge/Neuro-1C-00856B)](https://github.com/FanagoS/neuro-1c)

**Проверьте ответ ИИ по исходникам и данным 1С.** Inspector подключает помощника к выгрузке XML и BSL и к опубликованной базе через MCP (Model Context Protocol). Из чата можно открыть запрос отчёта, найти место расчёта и сверить итог с записями за выбранный день.

**[Открыть на сайте](https://neuro-1c.ru/products/7) · [Быстрый старт](docs/start.md) · [Скачать примеры ZIP](https://github.com/FanagoS/mcp-inspector-1c/releases/download/v1.1.0/mcp-inspector-1c-starter.zip) · [Вопросы и ошибки](https://github.com/FanagoS/mcp-inspector-1c/issues/new/choose)**

[![Откуда лишние шесть часов в отчёте — открыть видео](assets/cover.jpg)](https://neuro-1c.ru/products/7#product-video)

[▶ Смотреть демонстрацию](https://neuro-1c.ru/products/7#product-video) · [Условия и стоимость](https://neuro-1c.ru/products/7#price) · [Личный кабинет](https://account.neuro-1c.ru/licenses)

## Из обращения в проверяемый результат

> В табеле 32 часа, а в отчёте 38. Найди запрос, покажи условие соединения и предложи проверку по ключам строк.

| Шаг | Инструмент | Результат |
|---|---|---|
| Найти отчёт | `code_search`, `code_read` | Имя объекта, модуль и макет в выгрузке |
| Разобрать расчёт | `report_explain` | Выражение ресурса и поля соединения |
| Сверить данные | `code_execute` в режиме запроса | Одна запись на шесть часов встретилась в выборке дважды |
| Проверить исправление | `regression_plan` | Случаи для сотрудника без проекта, с одним и несколькими проектами |

<details>
<summary>Показать учебный разбор с таблицей до и после соединения</summary>

![Сверка строки Т-86](assets/report.png)

</details>

[Все 26 инструментов](docs/tools.md) · [Три сценария для чата](docs/cases.md) · [Задача с самопроверкой без установки](https://github.com/FanagoS/neuro-1c/blob/main/examples/hours.md)

## Подключение

1. [Подготовьте тестовую базу](docs/start.md) и отдельную учётную запись с правами чтения. В [config.example.json](settings/config.example.json) замените вымышленный адрес.
2. Выберите клиент и добавьте секцию в его настройки. [Как передать переменные окружения](docs/clients.md).
3. Попросите показать список баз, затем выполнить в учебной базе `ВЫБРАТЬ 1 КАК Проверка`. Появление базы в списке подтверждает только чтение настроек.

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
