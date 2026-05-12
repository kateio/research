# Рекомендации: план работы с Figma и AI-автоматизацией

> Конкретный план действий, основанный на выводах из частей [1](01-remote-vs-local.md), [2](02-figma-api-mcp-ecosystem.md) и [3](03-design-system-with-ai.md).

## Типичное состояние после html-to-design

Импорт через `html-to-design` (Figma MCP) создаёт **плоскую растеризацию HTML** в Figma-фреймы. Все элементы (кнопки, карточки, поля ввода) — обычные фреймы и текстовые слои, **не компоненты**. При изменении кнопки на одном экране остальные не обновляются.

Это нормальный стартовый результат — `html-to-design` конвертирует DOM в Figma-слои, но не создаёт компоненты и переменные.

## Целевое состояние

1. **Дизайн-система** с переиспользуемыми компонентами (Button, Card, Input, Navigation, Header и т.д.)
2. **Variables Collection** для цветов, отступов и радиусов — единое место для изменения токенов
3. **Экраны собраны из instances** — изменение master-компонента обновляет все экраны
4. **Программатическое обновление** компонентов из кода через AI-агент

## План перехода

### Этап A: Создание дизайн-системы (ручная работа в Figma)

Одноразовая работа — автоматизация на этом этапе создаст больше проблем, чем решит.

**Шаг 1 — Идентификация повторяющихся элементов.** Открыть импортированный фрейм, выписать все элементы, встречающиеся более одного раза: кнопки, карточки, строки списков, поля ввода, навигация, заголовки.

**Шаг 2 — Создание Variables Collection.** Определить палитру цветов, шкалу отступов (4/8/12/16/24/32), радиусы. Создать коллекцию с семантическими именами (`primary`, `surface`, `text-primary`, `danger`). При необходимости — добавить два mode (Light/Dark).

**Шаг 3 — Создание компонентов.** Для каждого повторяющегося элемента: выбрать лучший экземпляр, Create Component, настроить Auto-layout, привязать цвета к Variables, добавить variant properties (Type, State, Size).

**Шаг 4 — Замена копий на instances.** На каждом экране: удалить старый плоский элемент, перетащить instance из Assets, настроить overrides (текст, иконку).

**Шаг 5 — Проверка.** Изменить переменную цвета — убедиться что все компоненты на всех экранах обновились.

> **Оценка:** 2-4 часа для 6-8 базовых компонентов и ~10 экранов.

---

### Этап B: Настройка AI-автоматизации

После создания дизайн-системы — настройка инструментов для программатической работы.

#### Подключение Figma MCP к Claude Code

```bash
# Рекомендуемый способ
claude mcp add --transport http figma https://mcp.figma.com/mcp

# Для глобальной установки (все проекты)
claude mcp add --transport http --scope user figma https://mcp.figma.com/mcp
```

Авторизация: запустить Claude Code, `/mcp`, выбрать figma, Authenticate, подтвердить в браузере. PAT не нужен — используется OAuth.

**Доступные инструменты:**

| Tool | Что делает | Тип |
|------|-----------|-----|
| `get_design_context` | React + Tailwind представление фрейма | Read |
| `get_screenshot` | Скриншот выбранного фрейма | Read |
| `get_metadata` | XML-представление слоёв и свойств | Read |
| `get_variable_defs` | Переменные, цвета, отступы | Read |
| `search_design_system` | Поиск компонентов и стилей | Read |
| `use_figma` | Создание/редактирование компонентов и переменных | **Write** |
| `generate_figma_design` | Импорт HTML в Figma | **Write** |
| `get_code_connect_map` | Маппинг Figma-код | Read |

> `use_figma` — write-инструмент в бета-версии, сейчас бесплатен. Ключевой инструмент для программатического обновления.

#### Требования к Figma-плану

| Возможность | Pro | Organization | Enterprise |
|------------|-----|-------------|------------|
| Figma MCP (read/write tools) | Да | Да | Да |
| Variables (в интерфейсе) | Да | Да | Да |
| Variables REST API | Нет | Нет | Да |
| Code Connect | Нет | Да | Да |

Pro достаточен для базовой AI-автоматизации.

#### Workflow: код в Figma

```
Разработчик изменил компонент в коде
         |
AI-агент анализирует diff
         |
AI вызывает use_figma: обновляет master-компонент
         |
Все instances автоматически обновляются
```

Пример промпта:
```
Посмотри изменения в src/components/Button.tsx (git diff).
Найди master-компонент Button через search_design_system.
Обнови его стили через use_figma чтобы соответствовали коду.
```

#### Workflow: Figma в код

```
Дизайнер обновил макет
         |
AI через get_design_context читает изменения
         |
AI сравнивает с текущим кодом и обновляет компоненты
```

Пример промпта:
```
Прочитай экран "Главная" из Figma файла FILE_KEY.
Сравни с текущей реализацией в src/screens/HomeScreen.tsx.
Обнови код чтобы соответствовал макету.
```

#### Работа с удалённой VM

| Задача | Где выполнять | Почему |
|--------|--------------|--------|
| `generate_figma_design` | Только локально | Требует GUI-браузер |
| Чтение дизайна (get_design_context) | Где угодно | API, не требует браузер |
| Запись (`use_figma`) | Где угодно | API через remote MCP server |
| cursor-talk-to-figma-mcp | Только локально | WebSocket на localhost |

`use_figma` через remote MCP server — API-вызов без GUI. Начальная OAuth-авторизация требует браузер, далее можно работать с любой машины.

> Проверить: сохраняется ли OAuth-токен Figma MCP между сессиями Claude Code и можно ли перенести его на удалённую VM.

---

### Этап C: Продвинутая интеграция (будущее)

#### Code Connect (Organization/Enterprise)

Привязка кодовых компонентов к Figma-компонентам. AI-агент при кодогенерации будет использовать существующие компоненты вместо создания новых.

```bash
npx figma connect init
npx figma connect publish
```

#### Кастомный Figma Plugin

Для задач, которые не покрывает `use_figma`: TypeScript-плагин с полным доступом через Plugin API. Связь с внешним сервером через WebSocket. Работает только при открытом Figma.

> На старте кастомный плагин не нужен — `use_figma` покрывает базовые потребности.

---

## Быстрый старт (30 минут)

1. Подключить Figma MCP: `claude mcp add --transport http figma https://mcp.figma.com/mcp`
2. Пройти OAuth-авторизацию через `/mcp` в Claude Code
3. Проверить read: `"Покажи структуру файла FILE_KEY"`
4. Проверить write: `"Создай тестовый фрейм 100x100 через use_figma"`

После создания дизайн-системы (Этап A):

5. Протестировать обновление: `"Найди компонент Button через search_design_system. Измени border-radius на 16px через use_figma."`
6. Убедиться что instances обновились в Figma.

Для удалённой VM:

7. Настроить remote MCP: `claude mcp add --transport http figma https://mcp.figma.com/mcp`
8. OAuth-авторизация потребует браузер (проброс через SSH tunnel или настройка Xvfb).
9. Проверить что read/write работает с VM.

## Риски и ограничения

| Риск | Вероятность | Митигация |
|------|-------------|-----------|
| `use_figma` станет платным после бета | Высокая | Использовать пока бесплатно, заложить бюджет |
| OAuth-токен Figma MCP истечёт | Средняя | Периодическая реавторизация |
| `use_figma` не справится со сложным компонентом | Средняя | Fallback на ручное редактирование |
| Rate limits при массовом обновлении | Низкая | Batching запросов, паузы между вызовами |
| Figma изменит MCP API | Низкая | Следить за [changelog](https://help.figma.com/hc/en-us/articles/40219873508247) |

## Итоги

| Вопрос | Ответ |
|--------|-------|
| Можно ли программно обновлять компоненты? | Да, через `use_figma` (бета) |
| Нужен ли Enterprise план? | Нет для базовой работы. Нужен для Variables REST API и Code Connect |
| Можно ли работать с удалённой VM? | Частично — read и `use_figma` через remote MCP server. `generate_figma_design` только локально |
| Сколько времени на настройку? | 30 минут на MCP + 2-4 часа на дизайн-систему вручную |
| Главный bottleneck? | Ручное создание компонентов из плоского импорта |

---

## Источники

- [Figma MCP Server Guide](https://github.com/figma/mcp-server-guide)
- [Claude Code + Figma: настройка MCP](https://help.figma.com/hc/en-us/articles/39888612464151)
- [Figma Developer Docs: Remote Server](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)
- [Code Connect — Figma Developer Docs](https://developers.figma.com/docs/code-connect/)
- [Figma Plans & Pricing](https://www.figma.com/pricing/)
- [Figma Release Notes](https://help.figma.com/hc/en-us/articles/40219873508247)
