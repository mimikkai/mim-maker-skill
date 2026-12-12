# mim-maker-skill

[![skills.sh](https://img.shields.io/endpoint?url=https://www.skills.sh/api/badge/mimikkai/mim-maker-skill)](https://www.skills.sh/mimikkai/mim-maker-skill)

Генератор конфигурационных файлов `mim.lua` для [MimikkAi](https://MimikkAi.com).

## Установка

Установить глобально:

```bash
npx skills add mimikkai/mim-maker-skill -g
```

Установить в проект:

```bash
npx skills add mimikkai/mim-maker-skill
```

## Удалённое использование

Скилл можно подключить без клонирования — по прямой ссылке на `SKILL.md`:

```
https://raw.githubusercontent.com/mimikkai/mim-maker-skill/refs/heads/main/SKILL.md
```

Ссылка всегда отдаёт актуальную версию из `main`.

## Что делает скилл

Помогает создавать и редактировать `mim.lua` — конфигурационные файлы ("мимы") для сценариев MimikkAi:

- Создаёт новые `mim.lua` с нуля по описанию пользователя
- Генерирует структуру колонок (columns) и YAML-промпт (mim.prompt)
- Редактирует существующие конфиги через сессионные инструменты
- Валидирует данные: форматы полей, обязательность, regex-проверки
- Поддерживает веб-инструменты (playwright_mcp) для задач с поиском в интернете
