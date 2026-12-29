# Подключение через MCP

Сначала пройдите [установку и активацию](start.md) и заполните [настройки учебной базы](../settings/config.example.json). Нужна локальная версия клиента с поддержкой stdio. Клиент запускает `mcp-inspector.exe` и передаёт ему путь к файлу подключения. В примерах каталог программы — `C:\MCPInspector`.

| Клиент | Скачать шаблон | Куда добавить настройки |
|---|---|---|
| [Codex](https://developers.openai.com/codex/mcp/) | [codex.example.toml](../settings/codex.example.toml) | В секцию `[mcp_servers.inspector]` файла `%USERPROFILE%\.codex\config.toml` |
| [Claude Code](https://code.claude.com/docs/en/mcp) | [claude-code.example.json](../settings/claude-code.example.json) | В `.mcp.json` в корне доверенного учебного проекта |
| Cursor | [cursor.example.json](../settings/cursor.example.json) | В `.cursor/mcp.json` учебного проекта |

### Если уже есть другие серверы

Сохраните резервную копию. Для JSON добавьте только свойство `inspector` внутрь существующего `mcpServers`. В TOML каждая секция должна встречаться один раз. Укажите реальные пути к EXE и JSON в настройках клиента. Если меняете каталог, сохраните двойные обратные косые черты в JSON.

### Где указать пароль

Задайте `INSPECTOR_USER` и `INSPECTOR_PASSWORD` в защищённом окружении процесса клиента. В приложенных файлах хранятся только ссылки на переменные. Не заменяйте их значениями. В Claude Code используется подстановка `${INSPECTOR_USER}`, в Cursor — `${env:INSPECTOR_USER}`, в Codex — список `env_vars`.

### Как проверить

Полностью перезапустите клиент. Если он попросит подтвердить запуск локального сервера, сначала проверьте путь, аргументы и источник программы. Попросите помощника вызвать `system` с `action=list_bases`, затем отдельно проверьте связь с учебной базой [контрольным запросом](start.md).

<details>
<summary>Сервер не появился или завершился сразу</summary>

Проверьте команду версии в PowerShell, наличие файла `config.json` и профиль Windows, под которым активировали программу. Убедитесь, что клиент читает настройки именно открытого проекта. В Claude Code список подключений можно посмотреть через `/mcp`.

</details>

<details>
<summary>Имя базы видно, запрос не проходит</summary>

Список баз читается локально. Проверьте публикацию сервиса, окончание адреса `/hs/mcp-inspector`, передачу переменных и права пользователя в 1С. Если проверочный запрос работает, но нет кода, проверьте поле `dump` и наличие `Configuration.xml`.

</details>

[К программам](../README.md) · [Задать вопрос](https://github.com/FanagoS/mcp-inspector-1c/issues/new?template=02-setup.yml)
