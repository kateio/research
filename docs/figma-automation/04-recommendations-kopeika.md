# Рекомендации для проекта Kopeika

> Конкретный план работы с Figma для проекта kopeika, основанный на выводах из частей [1](01-remote-vs-local.md), [2](02-figma-api-mcp-ecosystem.md) и [3](03-design-system-best-practices.md).

## Текущее состояние Figma-файла

**Файл:** `G6uJMia6jzgTEDJbjQiCVW` («Копейка»)

| Параметр | Значение |
|----------|----------|
| Page 1 | Один фрейм 2118×5881 — импортированный HTML (UI Kit + 10 экранов) |
| Page 2 | «Референсы» — пользовательские изображения и iPhone mockups |
| Способ импорта | `html-to-design` через официальный Figma MCP |
| Импорт выполнял | Локальный Claude Code на macOS |

### Что это значит

Текущий импорт — это **плоская растеризация HTML** в Figma-фреймы. Все элементы (кнопки, карточки, поля ввода) — это обычные фреймы и текстовые слои, **не компоненты**. При изменении кнопки в одном экране остальные 9 экранов не обновляются.

Это нормальный стартовый результат `html-to-design` — инструмент конвертирует DOM в Figma-слои, но не создаёт компоненты и переменные автоматически.

## Что хочется в идеале

1. **Дизайн-система** с переиспользуемыми компонентами (Button, CategoryCard, TransactionRow, Input, BottomNav, Header)
2. **Variables Collection** для всех цветов, отступов и типографики — единое место для изменения токенов
3. **10 экранов собраны из instances** этих компонентов — изменение master-компонента мгновенно обновляет все экраны
4. **Программатическое обновление** компонентов из кода → изменения отражаются в Figma

## План перехода

### Этап A: Создание дизайн-системы (ручная работа в Figma)

Это **одноразовая работа**, которую лучше сделать руками в Figma. Автоматизация на этом этапе создаст больше проблем, чем решит.

**Шаг 1 — Идентификация повторяющихся элементов**

Открыть импортированный фрейм и выписать все элементы, которые встречаются более одного раза:

| Компонент | Где встречается | Варианты |
|-----------|----------------|----------|
| Button | Почти все экраны | primary, secondary, ghost, disabled |
| CategoryCard | Главный экран, экран категорий | с иконкой, с суммой |
| TransactionRow | Список транзакций | доход, расход, перевод |
| Input | Формы добавления | default, focused, error, disabled |
| BottomNavigation | Все основные экраны | 4-5 табов, активный/неактивный |
| Header | Все экраны | с back-кнопкой, без, с действием |
| AmountDisplay | Баланс, детали | большой, маленький |
| ChipTag | Категории, фильтры | выбран / не выбран |

**Шаг 2 — Создание Variables Collection**

В Figma: правая панель → Local variables → Create collection `Kopeika Tokens`:

```
Colors/
  ├── primary          → #... (основной акцент)
  ├── primary-light    → #...
  ├── background       → #...
  ├── surface          → #...
  ├── text-primary     → #...
  ├── text-secondary   → #...
  ├── success          → #... (доход)
  ├── danger           → #... (расход)
  └── border           → #...

Spacing/
  ├── xs               → 4
  ├── sm               → 8
  ├── md               → 16
  ├── lg               → 24
  └── xl               → 32

Radius/
  ├── sm               → 8
  ├── md               → 12
  └── lg               → 16
```

**Шаг 3 — Создание компонентов**

Для каждого повторяющегося элемента:

1. Выбрать лучший экземпляр в импортированном фрейме
2. Выделить → правый клик → **Create component** (или `⌥⌘K`)
3. Настроить Auto-layout (горизонтальный/вертикальный, padding, gap)
4. Привязать цвета к Variables (клик по цвету → переменная из коллекции)
5. Добавить variant properties если нужно (Property → Add variant)

**Шаг 4 — Создание Component Set для элементов с вариантами**

Пример для Button:
1. Создать 4 варианта кнопки (primary, secondary, ghost, disabled)
2. Выделить все 4 → правый клик → **Combine as variants**
3. В панели свойств: добавить property `Type` со значениями primary/secondary/ghost/disabled
4. Опционально: property `Size` (sm/md/lg), property `Icon` (boolean)

**Шаг 5 — Замена всех копий на instances**

На каждом экране:
1. Удалить старый плоский элемент
2. Из Assets panel перетащить instance нужного компонента
3. Настроить overrides (текст, иконку) не отсоединяя от master

**Шаг 6 — Проверка**

Изменить цвет primary в Variables → убедиться что все кнопки на всех экранах обновились.

> **Оценка времени:** 2-4 часа для 8 базовых компонентов и 10 экранов.

---

### Этап B: Настройка автоматизации для последующих изменений

После того как дизайн-система создана, настраиваем инструменты для программатической работы.

#### Что нужно на MacBook

**1. Claude Code + Figma MCP (официальный remote server)**

```bash
# Установка плагина (рекомендуемый способ)
claude plugin install figma@claude-plugins-official

# Или ручная установка MCP
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

Авторизация:
1. Запустить Claude Code
2. `/mcp` → выбрать figma → Authenticate
3. Подтвердить в браузере → «Allow Access»

PAT не нужен — используется OAuth через браузер.

**Доступные инструменты после подключения:**

| Tool | Что делает | Read/Write |
|------|-----------|------------|
| `get_design_context` | Извлекает дизайн-информацию (React + Tailwind) | Read |
| `get_screenshot` | Скриншот выбранного фрейма | Read |
| `get_metadata` | XML-представление слоёв и свойств | Read |
| `get_variable_defs` | Переменные, цвета, отступы, типографика | Read |
| `search_design_system` | Поиск компонентов и стилей в библиотеках | Read |
| `use_figma` | Создание/редактирование дизайна, компонентов, переменных | **Write** |
| `generate_figma_design` | Импорт веб-страницы в Figma | **Write** |
| `get_code_connect_map` | Маппинг Figma → код | Read |

> **Важно:** `use_figma` — write-инструмент, сейчас бесплатен в бета-версии. В будущем станет платным (usage-based). Это **ключевой инструмент** для программатического обновления компонентов.

**2. Figma Pro подписка**

Текущая подписка пользователя (Figma Pro) достаточна для:
- ✅ Figma MCP (remote server) — все read/write tools
- ✅ Variables (в интерфейсе Figma)
- ✅ Components, Auto-layout, Libraries
- ✅ `use_figma` и `generate_figma_design`
- ❌ Variables REST API (только Enterprise)
- ❌ Code Connect (только Organization/Enterprise)

#### Workflow: код → Figma

Когда нужно обновить дизайн в Figma после изменений в коде:

```
Разработчик изменил Button в коде
         ↓
Claude Code (локально) анализирует diff
         ↓
Claude вызывает use_figma:
  "Обнови master-компонент Button:
   - border-radius: 12px → 16px
   - цвет hover: #E8F5E9 → #C8E6C9"
         ↓
Figma MCP обновляет master-компонент
         ↓
Все instances Button на всех экранах обновляются автоматически
```

Пример промпта для Claude Code:

```
Посмотри изменения в src/components/Button.tsx (git diff).
Открой Figma файл G6uJMia6jzgTEDJbjQiCVW.
Найди master-компонент Button через search_design_system.
Обнови его стили через use_figma чтобы соответствовали коду.
```

#### Workflow: Figma → код

Когда дизайнер обновил макет и нужно перенести в код:

```
Дизайнер изменил макет в Figma
         ↓
Claude Code читает дизайн через get_design_context
         ↓
Claude анализирует различия с текущим кодом
         ↓
Claude обновляет компоненты в коде
```

Пример промпта:

```
Прочитай экран "Главная" из Figma файла G6uJMia6jzgTEDJbjQiCVW.
Сравни с текущей реализацией в src/screens/HomeScreen.tsx.
Обнови код чтобы соответствовал макету.
```

#### Что делать с удалённой VM

На основе [анализа из части 1](01-remote-vs-local.md), рекомендуемый подход:

| Задача | Где выполнять | Почему |
|--------|--------------|--------|
| Генерация дизайна (`generate_figma_design`) | Только локально на Mac | Требует открытие URL в залогиненном браузере |
| Чтение дизайна (get_design_context, get_metadata) | Удалённо ИЛИ локально | Работает через API, не требует браузер |
| Запись в Figma (`use_figma`) | Удалённо ИЛИ локально | Работает через API (MCP remote server) |
| Работа с cursor-talk-to-figma-mcp | Только локально | Требует WebSocket на localhost |

**Ключевое открытие:** `use_figma` через remote MCP server (`https://mcp.figma.com/mcp`) — это API-вызов, который **не требует локального браузера**. Если настроить OAuth-авторизацию один раз (через локальный браузер), последующие API-вызовы могут идти с любой машины. Это означает, что **большинство write-операций можно выполнять с удалённой VM** через remote MCP server — нужно только пройти начальную авторизацию локально.

> Проверить: сохраняется ли OAuth-токен Figma MCP между сессиями Claude Code и можно ли перенести его на удалённую VM.

---

### Этап C: Продвинутая интеграция (будущее)

#### Code Connect (требует Organization/Enterprise план)

Если проект дорастёт до Organization-плана:

1. **Code Connect CLI** — привязка React-компонентов к Figma-компонентам
2. Figma MCP будет показывать **реальный код** вместо сгенерированного
3. AI-агент при генерации кода будет использовать **существующие компоненты** а не создавать новые

```bash
# Будущая настройка
npx figma connect init
npx figma connect publish
```

#### Кастомный Figma Plugin

Если потребуется глубокая автоматизация, которую не покрывает `use_figma`:

1. Написать плагин на TypeScript с Figma Plugin API
2. Плагин может: менять любые узлы, создавать компоненты, обновлять стили, работать с переменными
3. Связь с внешним сервером через `figma.ui.postMessage` + WebSocket
4. Ограничение: работает только при открытом Figma (нельзя headless)

> На текущем этапе проекта кастомный плагин **не нужен** — `use_figma` покрывает базовые потребности.

---

## Что настроить прямо сейчас

### Минимальный набор (30 минут)

1. **Установить Figma MCP в Claude Code на MacBook:**
   ```bash
   claude plugin install figma@claude-plugins-official
   ```
2. **Пройти авторизацию** через `/mcp` → figma → Authenticate
3. **Проверить подключение:**
   ```
   → Claude Code: "Кто я в Figma? Используй whoami."
   ```
4. **Проверить read:**
   ```
   → Claude Code: "Покажи структуру файла G6uJMia6jzgTEDJbjQiCVW"
   ```
5. **Проверить write (осторожно):**
   ```
   → Claude Code: "Создай тестовый фрейм 100x100 на новой странице файла G6uJMia6jzgTEDJbjQiCVW через use_figma"
   ```

### После создания дизайн-системы (Этап A)

6. **Протестировать программатическое обновление компонента:**
   ```
   → Claude Code: "Найди компонент Button в файле G6uJMia6jzgTEDJbjQiCVW 
     через search_design_system. Покажи его свойства."
   ```
   ```
   → Claude Code: "Измени border-radius компонента Button на 16px 
     через use_figma."
   ```
7. **Проверить что instances обновились** — открыть экраны в Figma.

### Для удалённой VM

8. **Настроить remote MCP server:**
   ```bash
   # На удалённой VM
   claude mcp add --transport http figma https://mcp.figma.com/mcp
   ```
9. **Пройти авторизацию** — потребуется браузер на VM (или проброс через SSH tunnel):
   ```bash
   # На Mac: проброс порта для OAuth callback
   ssh -R 8080:localhost:8080 user@vm
   ```
10. **Проверить что read/write работает с VM** через `use_figma`.

---

## Риски и ограничения

| Риск | Вероятность | Митигация |
|------|-------------|-----------|
| `use_figma` станет платным после бета | Высокая | Использовать пока бесплатно, заложить бюджет |
| OAuth-токен Figma MCP истечёт | Средняя | Периодическая реавторизация |
| `use_figma` не сможет обновить сложный компонент | Средняя | Fallback на ручное редактирование |
| Rate limits при массовом обновлении | Низкая | Batching запросов, паузы между вызовами |
| Figma изменит API MCP | Низкая | Следить за [changelog](https://help.figma.com/hc/en-us/articles/40219873508247) |

## Итоги

| Вопрос | Ответ |
|--------|-------|
| Можно ли программно обновлять компоненты? | **Да**, через `use_figma` (бета, бесплатно) |
| Нужен ли Enterprise план? | **Нет** для базовой работы. Нужен для Variables API и Code Connect |
| Можно ли работать с удалённой VM? | **Частично** — read и `use_figma` через remote MCP server. `generate_figma_design` только локально |
| Сколько времени на настройку? | 30 минут на MCP + 2-4 часа на создание дизайн-системы вручную |
| Какой главный bottleneck? | Этап A — ручное создание компонентов из плоского импорта |

---

## Источники

- [Figma MCP Server Guide](https://github.com/figma/mcp-server-guide) — официальная документация по tools и настройке
- [Claude Code + Figma: настройка MCP](https://help.figma.com/hc/en-us/articles/39888612464151) — пошаговая инструкция
- [Figma Developer Docs: Remote Server](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/) — установка remote MCP
- [Figma Developer Docs: Code Connect](https://developers.figma.com/docs/code-connect/) — интеграция с кодовой базой
- [Figma Plans & Pricing](https://www.figma.com/pricing/) — сравнение тарифов
- [Figma Release Notes May 2026](https://help.figma.com/hc/en-us/articles/40219873508247) — последние обновления
