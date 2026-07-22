# Ashstone Claude Code Marketplace

Приватный маркетплейс плагинов Claude Code для Ashstone Studios. Через него студия
раздаёт разработчикам общий инструментарий Claude Code и держит его в актуальном
состоянии — без ручной настройки на каждой машине.

Ведёт AI-команда. Обычно вы получаете его **автоматически** (через managed settings
организации): при первом запуске Claude Code маркетплейс уже зарегистрирован, а нужные
плагины включены.

## Плагины

| Плагин | Назначение |
| --- | --- |
| [`ashstone-hub`](plugins/ashstone-hub) | Подключает Ashstone Hub (MCP): документы, промпты, Work Kits, поиск. |

## Ручная установка (если не пришло автоматически)

```
/plugin marketplace add ashstonestudios/claude-marketplace
/plugin install ashstone-hub@ashstone
```

## Обновления

У плагинов проставлена явная версия — вы получаете обновление, когда мы её поднимаем.
Освежить каталог вручную: `/plugin marketplace update ashstone`.

## Раскатка на организацию

Блок для админ-консоли — в [`MANAGED-SETTINGS.md`](MANAGED-SETTINGS.md).
