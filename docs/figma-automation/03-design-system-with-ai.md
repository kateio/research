# Дизайн-система и AI-автоматизация: что возможно через Figma MCP

## 1. Какие задачи дизайн-системы можно автоматизировать через AI

### Доступно сегодня

| Задача | Инструмент | Как |
|--------|------------|-----|
| Чтение структуры компонентов | Figma MCP `get_design_context` | AI получает React+Tailwind представление фрейма |
| Чтение переменных и стилей | Figma MCP `get_variables_and_styles` | AI извлекает дизайн-токены |
| Создание/обновление узлов, компонентов, переменных | Figma MCP `use_figma` (бета) | AI создаёт и модифицирует элементы через remote server |
| Импорт HTML в Figma | Figma MCP `generate_figma_design` | AI генерирует HTML, MCP конвертирует в нативные слои |
| Полный CRUD через Plugin API | cursor-talk-to-figma-mcp | AI управляет Figma через WebSocket-мост к плагину |
| Генерация кода из дизайна | `get_design_context` + кодогенерация | AI читает дизайн и пишет React/Vue/SwiftUI код |
| Извлечение дизайн-токенов | `get_variable_defs` + парсинг | AI конвертирует переменные в Tailwind config / JSON |
| Маппинг компонентов Figma-код | Code Connect (Organization+) | Dev Mode показывает реальный import и props |

### Невозможно или ограничено

| Задача | Почему | Обходной путь |
|--------|--------|---------------|
| Headless Plugin API | Plugin API работает только внутри Figma UI (браузер/desktop) | cursor-talk-to-figma-mcp: держать Figma открытой с плагином |
| Создание узлов через REST API | REST API — read-only для дизайн-контента | `use_figma` через MCP или Plugin API |
| Обновление компонентов через html-to-design | Каждый вызов создаёт НОВЫЙ фрейм, не обновляет существующие | `use_figma` для обновления |
| Variables REST API на Pro-плане | Endpoint доступен только Enterprise | `use_figma` (MCP) или Plugin API |
| CI/CD пайплайн для дизайна | Нет headless Figma | Remote MCP Server для read/write без GUI |
| `generate_figma_design` с удалённой VM | Требует залогиненный GUI-браузер на той же машине | Только локально или Xvfb + headed Chrome |
| Маппинг HTML на library components | html-to-design создаёт плоские фреймы, не instances | [Feature request в Figma](https://forum.figma.com/suggest-a-feature-11/figma-mcp-generate-figma-design-should-resolve-html-elements-to-existing-library-components-instead-of-raw-frames-51286) |

---

## 2. Методы программатического обновления компонентов

### Через REST API — невозможно

REST API — read-only для содержимого файлов. Можно читать структуру, компоненты, стили, рендерить изображения. Нельзя создать или изменить ни один узел. Это архитектурное ограничение — Figma не предоставляет write endpoints для узлов.

### Через html-to-design (Figma MCP) — ограниченно

`generate_figma_design` конвертирует HTML/CSS в Figma-геометрию, но при каждом вызове **создаёт новый фрейм**. Не обновляет существующие элементы, не знает о ранее созданных компонентах. Результат — плоские фреймы, не компоненты.

### Через `use_figma` (Figma MCP, бета) — рекомендуемый

Write-инструмент в официальном MCP. Позволяет создавать и обновлять компоненты, переменные, фреймы. Работает через remote MCP server **без локального браузера** — можно вызывать с удалённой VM.

### Через cursor-talk-to-figma-mcp — полный CRUD

MCP-сервер, соединяющий AI-агент с Figma через Plugin API и WebSocket. Полный доступ: создание/изменение/удаление узлов, компонентов, auto-layout, instances. Требует запущенный Figma Desktop с установленным плагином и WebSocket на localhost.

### Через Code Connect — только read

Мост Figma-код: связывает Figma-компоненты с React/SwiftUI/Compose-компонентами. В Dev Mode показывает реальный код вместо auto-generated snippets. Не обновляет Figma из кода. Требует Organization/Enterprise.

### Через кастомный Plugin — полный контроль

Plugin API даёт полный CRUD на все элементы документа. Можно автоматизировать создание дизайн-системы из JSON-конфигурации. Минус: нужно разработать и поддерживать плагин, работает только с открытым Figma.

### Сводная таблица

| Метод | Write | Обновляет components | Без GUI | Сложность |
|-------|-------|---------------------|---------|-----------|
| REST API | Нет | Нет | Да | — |
| html-to-design MCP | Создаёт новое | Нет | Нет | Низкая |
| `use_figma` MCP | Да | Да | Да (remote server) | Низкая |
| cursor-talk-to-figma-mcp | Да | Да | Нет | Средняя |
| Code Connect | Нет | Нет | Да | Низкая |
| Кастомный Plugin | Да (полный) | Да | Нет | Высокая |

---

## 3. Workflow: дизайнер + AI-агент

### Figma в код

```
Дизайнер обновляет компонент в Figma
         |
AI-агент через get_design_context читает изменения
         |
AI сравнивает с текущим кодом
         |
AI обновляет код компонентов (React/Vue/etc.)
```

**Пример промпта:**
```
Прочитай экран "Главная" из Figma файла FILE_KEY.
Сравни с текущей реализацией в src/screens/HomeScreen.tsx.
Обнови код чтобы соответствовал макету.
```

### Код в Figma

```
Разработчик изменил компонент в коде
         |
AI-агент анализирует diff
         |
AI через use_figma обновляет master-компонент в Figma
         |
Все instances автоматически обновляются
```

**Пример промпта:**
```
Посмотри изменения в src/components/Button.tsx (git diff).
Найди master-компонент Button через search_design_system.
Обнови его стили через use_figma чтобы соответствовали коду.
```

### Создание Variants программно

Через `use_figma` и cursor-talk-to-figma-mcp можно создавать Variants:
- `use_figma`: передать описание компонента с вариантами, MCP создаст Component Set
- cursor-talk-to-figma-mcp: `create_component_set` + настройка свойств через `update_node_properties`

Ограничение: сложные Variants с вложенными overrides лучше создавать вручную — AI может не учесть все edge cases структуры.

### Обновление Variables программно

| Метод | Доступность | Что может |
|-------|-------------|-----------|
| `use_figma` (MCP) | Pro+ (бета) | Создание/обновление/удаление переменных и коллекций |
| Variables REST API | Enterprise only | Bulk CRUD через POST endpoint |
| cursor-talk-to-figma-mcp | Все планы | Чтение через `get_local_variables`, модификация через Plugin API |
| Plugin API напрямую | Все планы | Полный CRUD, bind variables к свойствам |

---

## 4. Code Connect и AI-агенты

Code Connect связывает Figma-компоненты с реальными компонентами в коде. При использовании с Figma MCP это даёт AI-агенту контекст маппинга:

1. **`get_code_connect_suggestions`** — AI находит маппинги между Figma-компонентами и кодовыми компонентами
2. **`confirm_code_connect_mappings`** — AI подтверждает найденные маппинги
3. В Dev Mode разработчик видит **реальный import и props** вместо auto-generated snippets

**Workflow с Code Connect:**
```
Figma-компонент Button  <-->  React <Button /> (Code Connect)
         |
AI через get_code_connect_map знает маппинг
         |
При кодогенерации AI использует <Button variant="primary" />
а не генерирует новый <div className="...">
```

**Ограничения:**
- Требует Organization или Enterprise план
- Настройка: `npx figma connect init` + `npx figma connect publish`
- Однонаправленный: Figma в код, не код в Figma

---

## 5. Best practices для AI-friendly дизайн-системы

### Именование слоёв и фреймов

AI-агент (через MCP) получает имена слоёв как основной контекст. Плохие имена = плохая кодогенерация.

| Плохо | Хорошо | Почему |
|-------|--------|--------|
| `Frame 437` | `Header/Navigation` | AI понимает семантику |
| `Rectangle 12` | `Button/Primary/Background` | AI соотносит с кодовым компонентом |
| `Group 5` | `TransactionRow` | AI может найти по имени через search |
| `Vector` | `Icon/ArrowLeft` | AI подберёт правильную иконку в коде |

**Правила:**
- Slash-нейминг для иерархии: `Component/Variant/Element`
- Семантические имена вместо дефолтных (`Frame 1`, `Group 2`)
- Консистентность с кодом: если в React это `<CategoryCard />`, в Figma — `CategoryCard`
- Английские имена слоёв — AI лучше работает с английским контекстом

### Структура файла для MCP

MCP-серверы читают структуру через API. Чем организованнее файл, тем точнее контекст для AI.

- **Отдельная страница для компонентов** — AI находит master-компоненты через `search_design_system`
- **Отдельная страница для каждого flow** — AI читает один экран без загрузки всего файла
- **Группировка компонентов** по типу (Buttons, Cards, Inputs) — AI ориентируется в библиотеке
- **Избегать deep nesting** (>5 уровней) — MCP обрезает глубокие деревья для экономии токенов

### Промпты, которые хорошо работают

**Извлечение дизайн-токенов:**
```
Извлеки все Variables из Figma файла FILE_KEY через get_variable_defs.
Преобразуй в Tailwind config (tailwind.config.ts):
- Colors -> theme.colors
- Spacing -> theme.spacing
- Border radius -> theme.borderRadius
```

**Кодогенерация из дизайна:**
```
Прочитай фрейм "Экран транзакций" через get_design_context.
Сгенерируй React-компонент с Tailwind CSS.
Используй существующие компоненты из src/components/ где возможно.
```

**Обновление компонента в Figma:**
```
Измени master-компонент Button в файле FILE_KEY через use_figma:
- border-radius: 12px -> 16px
- primary цвет: #3B82F6 -> #2563EB
Убедись что это master, а не instance.
```

**Batch-обновление текстов:**
```
Через cursor-talk-to-figma-mcp найди все текстовые узлы на экране "Главная".
Замени "Добавить расход" на "Новая запись" через set_multiple_text_contents.
```

---

## 6. Примеры AI-автоматизации Figma в практике

### Figma + Claude Code / Cursor

Официальный Figma MCP Server ([анонс](https://www.figma.com/blog/introducing-figma-mcp-server/)) используется для двустороннего workflow:
- **Design-to-code**: AI читает дизайн через `get_design_context` и генерирует код с точным соответствием стилей
- **Code-to-design**: AI отправляет HTML через `generate_figma_design`, получая нативные слои
- **Обновление компонентов**: `use_figma` позволяет AI программно менять свойства master-компонентов

### cursor-talk-to-figma (Grab)

[cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) (6000+ stars) — WebSocket-мост для полного управления Figma из AI-агента:
- Batch-создание компонентов из спецификации
- Программное обновление стилей и layouts
- Автоматическая замена текстов через `set_multiple_text_contents`

### html.to.design (divriots)

[html.to.design](https://html.to.design/docs/mcp-tab/) — конвертация веб-страниц в Figma-слои через MCP. Лежит в основе `generate_figma_design` в официальном Figma MCP.

### Figma-Context-MCP (community)

[Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) (4000+ stars) — оптимизированный read-only MCP для передачи дизайн-контекста в AI. Упрощает JSON из Figma REST API, снижает количество токенов.

---

## Источники

- [Figma MCP Server — Tools and Prompts](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/)
- [Figma Blog — Introducing our Dev Mode MCP server](https://www.figma.com/blog/introducing-figma-mcp-server/)
- [cursor-talk-to-figma-mcp — GitHub](https://github.com/grab/cursor-talk-to-figma-mcp)
- [Figma-Context-MCP — GitHub](https://github.com/GLips/Figma-Context-MCP)
- [html.to.design MCP Documentation](https://html.to.design/docs/mcp-tab/)
- [Code Connect — Figma Developer Docs](https://developers.figma.com/docs/code-connect/)
- [Code Connect — Figma Learn](https://help.figma.com/hc/en-us/articles/23920389749655-Code-Connect)
- [Figma MCP: generate_figma_design should resolve to library components — Feature Request](https://forum.figma.com/suggest-a-feature-11/figma-mcp-generate-figma-design-should-resolve-html-elements-to-existing-library-components-instead-of-raw-frames-51286)
- [Figma Plugin API — Introduction](https://developers.figma.com/docs/plugins/)
- [Figma REST API — Variables Endpoints](https://developers.figma.com/docs/rest-api/variables-endpoints/)
- [Guide to the Figma MCP server — Figma Learn](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)
