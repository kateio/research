# Дизайн-система в Figma: от плоского импорта к переиспользуемым компонентам

> Контекст: приложение kopeika (финансовый трекер). В Figma файле один фрейм 2118x5881 с импортированным HTML (UI Kit + 10 экранов) через Figma MCP `html-to-design`. Это плоский импорт без компонентов. Цель — перейти к полноценной дизайн-системе.

---

## 1. Основы дизайн-системы в Figma

### Component vs Frame vs Group — критическое различие

| Сущность | Переиспользование | Автообновление | Когда использовать |
|----------|-------------------|----------------|-------------------|
| **Group** | Нет | Нет | Временная группировка элементов для перемещения |
| **Frame** | Нет (только копирование) | Нет | Контейнер с auto-layout, обёртка для секций |
| **Component** | Да (instances) | Да (master -> instances) | Любой повторяющийся элемент UI |

**Component — единственный путь к реюзу.** Когда вы создаёте Component, Figma регистрирует его как master-элемент. Каждое размещение на холсте создаёт instance — лёгкую ссылку на master. Изменения в master автоматически распространяются на все instances во всём файле (и в подключённых файлах через библиотеку).

Frame и Group — это просто контейнеры. Если вы дублируете Frame с кнопкой 10 раз, у вас 10 независимых копий. Изменение одной не затронет остальные.

### Component Set с вариантами (Variant Properties)

Component Set — это контейнер, объединяющий несколько вариантов одного компонента. Пример: кнопка с вариантами.

```
Button (Component Set)
├── Type = Primary, State = Default
├── Type = Primary, State = Hover
├── Type = Primary, State = Disabled
├── Type = Secondary, State = Default
├── Type = Secondary, State = Hover
├── Type = Secondary, State = Disabled
├── Type = Ghost, State = Default
├── Type = Ghost, State = Hover
└── Type = Ghost, State = Disabled
```

**Типы свойств компонентов:**

- **Variant** — переключает между визуально разными вариантами (Type: primary/secondary)
- **Boolean** — показать/скрыть слой (Has Icon: true/false)
- **Text** — переопределить текстовое содержимое (Label: "Сохранить")
- **Instance Swap** — заменить вложенный instance (Icon: arrow-left / close / check)

**Лучшие практики:**
- Создавайте отдельные свойства для каждого независимого измерения (Type и State — отдельно), а не комбинированные значения
- Продумайте все состояния ДО начала дизайна, а не добавляйте hover/disabled как afterthought
- Тестируйте base component перед созданием вариантов — меняйте иконки, цвета, проверяйте constraints
- Используйте slash-нейминг для организации: `Button/Primary`, `Button/Secondary`

### Variables (Collections, Modes, Scoping)

Variables в Figma — это реализация design tokens. Каждая переменная хранит значение (цвет, число, строку, boolean) и может быть привязана к свойствам любого элемента.

**Рекомендованная структура коллекций:**

```
1. Primitives (Collection)
   ├── Colors
   │   ├── blue-500: #3B82F6
   │   ├── blue-600: #2563EB
   │   ├── green-500: #22C55E
   │   ├── red-500: #EF4444
   │   ├── gray-50: #F9FAFB
   │   ├── gray-100: #F3F4F6
   │   ├── gray-900: #111827
   │   └── ...
   ├── Spacing
   │   ├── space-2: 2
   │   ├── space-4: 4
   │   ├── space-8: 8
   │   ├── space-12: 12
   │   ├── space-16: 16
   │   ├── space-24: 24
   │   └── space-32: 32
   └── Radius
       ├── radius-sm: 4
       ├── radius-md: 8
       ├── radius-lg: 12
       └── radius-full: 9999

2. Semantic (Collection) — ссылается на Primitives
   ├── text-primary → gray-900 (Light) / white (Dark)
   ├── text-secondary → gray-600 (Light) / gray-300 (Dark)
   ├── surface-primary → white (Light) / gray-900 (Dark)
   ├── surface-success → green-500
   ├── surface-error → red-500
   ├── border-default → gray-200 (Light) / gray-700 (Dark)
   └── accent-primary → blue-600

3. Component (Collection) — ссылается на Semantic
   ├── button-bg-primary → accent-primary
   ├── button-text-primary → white
   ├── button-radius → radius-md
   ├── card-padding → space-16
   ├── card-radius → radius-lg
   └── input-border → border-default
```

**Modes** — переключение контекста (Light/Dark тема) на уровне коллекции. Одна переменная `text-primary` имеет значение `#111827` в Light mode и `#FFFFFF` в Dark mode. Переключение mode на родительском фрейме каскадно меняет все дочерние элементы.

**Scoping** — ограничивает, где переменная может быть применена:
- Color variable scoped to "Fill" — не появится в списке для stroke
- Number variable scoped to "Gap" — не появится для width/height

### Auto-layout — flexbox-аналог в Figma

Auto-layout превращает Frame в контейнер, который автоматически выстраивает дочерние элементы.

**Основные свойства:**
- **Direction** — горизонтальный (row) или вертикальный (column)
- **Spacing (Gap)** — расстояние между дочерними элементами
- **Padding** — внутренние отступы (top, right, bottom, left — можно по-отдельности)
- **Alignment** — выравнивание по главной и поперечной осям
- **Resizing** — Fixed, Hug contents, Fill container
- **Wrap** (с 2024) — перенос элементов на новую строку при переполнении

**Аналогия с CSS Flexbox:**

| Figma Auto-layout | CSS Flexbox |
|---|---|
| Direction: Horizontal | flex-direction: row |
| Direction: Vertical | flex-direction: column |
| Gap: 8 | gap: 8px |
| Padding: 16 | padding: 16px |
| Fill container | flex: 1 |
| Hug contents | width: fit-content |
| Wrap | flex-wrap: wrap |

**Каждый компонент должен использовать auto-layout.** Это гарантирует, что при изменении текста или содержимого компонент корректно растянется/сожмётся.

### Styles vs Variables — когда что использовать

| Аспект | Styles | Variables |
|--------|--------|-----------|
| Типы | Color, Text, Effect, Grid | Color, Number, String, Boolean |
| Modes (темы) | Нет | Да |
| Алиасы (ссылки на другие) | Нет | Да |
| Typography | Да (Text Styles) | Нет (пока) |
| Effects (тени, blur) | Да (Effect Styles) | Частично (через composite) |
| Использование в коде | Ограниченное | Экспорт как design tokens |

**Рекомендация на 2025-2026:**
- **Variables** — для цветов, spacing, border-radius, boolean-флагов. Это основа системы.
- **Styles** — для типографики (Text Styles) и эффектов (shadows, blurs), пока Variables не поддерживают эти типы полностью.

По данным исследований, 69.8% команд уже мигрировали на Figma Variables для управления токенами — это индустриальный стандарт.

---

## 2. Паттерн обновления: "Меняю Button -> отражается на 10 экранах"

### Если Button — Component (правильный подход)

```
[Master Component: Button]
      │
      ├── [Instance на экране "Главная"]
      ├── [Instance на экране "Транзакции"]
      ├── [Instance на экране "Добавить расход"]
      ├── [Instance на экране "Категории"]
      └── ... (ещё 6 экранов)
```

**Что происходит при изменении master:**
1. Вы меняете border-radius в master Button с 8px на 12px
2. Figma автоматически обновляет ВСЕ instances этого компонента
3. Overrides (переопределения), сделанные на конкретных instances, сохраняются
4. Обновление мгновенное, откат через Ctrl+Z

### Если Button — просто Frame, продублированный 10 раз (текущая ситуация после html-to-design)

```
[Frame: Button (копия 1)] — экран "Главная"
[Frame: Button (копия 2)] — экран "Транзакции"  
[Frame: Button (копия 3)] — экран "Добавить расход"
... (7 независимых копий)
```

**Что происходит при необходимости изменения:**
1. Вы меняете border-radius на одной копии
2. Остальные 9 копий остаются без изменений
3. Нужно вручную найти и обновить каждую
4. Легко пропустить копию, получить inconsistency
5. Нет возможности валидировать, что все копии идентичны

### Detach Instance — что это и почему избегать

**Detach** — операция, которая разрывает связь instance с master component. Instance превращается в обычный Frame.

**Что происходит при detach:**
- Instance теряет связь с master навсегда
- Будущие изменения master НЕ будут отражаться на этом элементе
- Все overrides "вплавляются" — становятся обычными свойствами
- Невозможно "re-attach" обратно (только заменить на новый instance)

**Когда detach допустим (редко):**
- Элемент стал уникальным и больше никогда не будет повторяться
- Нужна структура, невозможная через overrides
- Создание нового компонента на базе существующего

**Когда detach — ошибка:**
- "Мне нужно поменять текст" — используйте text override
- "Мне нужна другая иконка" — используйте instance swap
- "Мне нужен другой цвет" — используйте variable mode или variant

### Instance Overrides — что можно переопределить без потери связи

| Override | Пример | Связь сохраняется? |
|----------|--------|-------------------|
| Text content | "Добавить" -> "Сохранить" | Да |
| Fill color | blue -> green | Да |
| Visibility слоя | Скрыть иконку | Да |
| Instance swap | Иконка plus -> check | Да |
| Resize | Ширина 120 -> 200 | Да |
| Auto-layout overrides | Padding 16 -> 24 | Да |
| Добавление нового слоя | — | Нет (detach) |
| Удаление слоя | — | Нет (detach) |
| Изменение структуры | — | Нет (detach) |

**Правило:** Если override не требует изменения структуры (добавление/удаление слоёв), связь с master сохраняется.

---

## 3. Программатическое обновление компонентов

Ключевой вопрос: можно ли обновлять компоненты в Figma программно (из кода/AI-агента)?

### Через REST API — НЕВОЗМОЖНО

Figma REST API — **read-only** для содержимого файлов. Доступно:
- GET файла и его узлов
- GET метаданных компонентов
- GET/POST комментариев
- GET экспортированных изображений
- POST для создания dev resources и webhooks

**НЕ доступно через REST API:**
- Создание/изменение узлов
- Обновление свойств компонентов
- Изменение стилей или variables
- Любая write-операция на содержимое файла

Это архитектурное ограничение. Figma не предоставляет write endpoints для узлов через REST.

### Через html-to-design (Figma MCP) — ОГРАНИЧЕННО

`html-to-design` конвертирует HTML/CSS в Figma-геометрию (frames, rectangles, text nodes).

**Критическое ограничение:** при повторном вызове `generate_figma_design` инструмент **создаёт НОВЫЙ фрейм каждый раз**. Он не обновляет существующие элементы и не знает о ранее созданных компонентах.

Последствия:
- Каждый повторный импорт = новый фрейм рядом с существующим
- Импортированные элементы — это плоские frames, НЕ компоненты
- Нет механизма "обновить существующий component"
- Нет маппинга HTML-элементов на существующие library components

Известный feature request в сообществе: [Figma MCP: generate_figma_design should resolve HTML elements to existing library components instead of raw frames](https://forum.figma.com/suggest-a-feature-11/figma-mcp-generate-figma-design-should-resolve-html-elements-to-existing-library-components-instead-of-raw-frames-51286).

### Через cursor-talk-to-figma-mcp — ВОЗМОЖНО

[cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) — это MCP-сервер, соединяющий AI-агент (Cursor, Claude Code) с Figma через Plugin API.

**Доступные операции:**
- Создание элементов (rectangles, frames, text, ellipses)
- Изменение стилей (fill, stroke, corner radius)
- Манипуляция layout (position, size, auto-layout)
- Работа с компонентами (создание instances, чтение свойств)
- Batch-обновление текстовых узлов
- Propagation overrides — распространение overrides с одного instance на множество других
- Экспорт узлов как изображений

**Применение для обновления компонентов:**
```
Сценарий: Изменить border-radius всех кнопок с 8 на 12

1. AI-агент через MCP находит master component "Button"
2. Вызывает set_corner_radius на master component node
3. Все instances автоматически обновляются (это делает Figma)
```

**Ограничения:**
- Требует запущенный Figma Desktop с установленным плагином
- Работает через WebSocket, нужна связь плагин <-> MCP сервер
- Не все операции Plugin API пробросаны через MCP (зависит от версии)

### Через Code Connect — НЕ ТОТ ИНСТРУМЕНТ

Code Connect — это мост между компонентами Figma и компонентами в коде. Работает **в одном направлении: Figma -> Code**.

Что делает:
- Связывает Figma-компонент с реальным React/SwiftUI/Compose-компонентом
- В Dev Mode показывает актуальный код вместо auto-generated snippets
- При использовании с Figma MCP — передаёт контекст кода AI-агенту

Что НЕ делает:
- Не обновляет Figma-компоненты из кода
- Не синхронизирует изменения code -> Figma
- Не создаёт/модифицирует дизайн

**Вывод:** Code Connect полезен для разработчиков, но не решает задачу программного обновления дизайн-системы.

### Через кастомный Figma Plugin — ПОЛНЫЙ КОНТРОЛЬ

Figma Plugin API предоставляет полный доступ к документу:

**Доступные операции (ComponentNode API):**
- Чтение и изменение ВСЕХ свойств узлов (цвет, размер, позиция, эффекты)
- Создание и модификация компонентов
- Добавление/изменение/удаление component properties (variant, boolean, text, instance swap)
- Работа с variables — привязка переменных к свойствам
- Batch-операции на множестве узлов
- Чтение/запись plugin data для хранения метаданных

**Архитектура решения:**
```
JSON-конфигурация дизайн-системы
        │
        ▼
[Кастомный Figma Plugin]
        │
        ▼
Plugin API: figma.currentPage.findAll(...)
        │
        ▼
Обновление master components
        │
        ▼
Figma автоматически обновляет все instances
```

**Пример: плагин принимает JSON и обновляет компоненты**
```javascript
// Получить component по имени
const button = figma.currentPage
  .findAll(node => node.type === "COMPONENT" && node.name === "Button")

// Изменить свойства
button.cornerRadius = config.button.borderRadius
button.fills = [{ type: 'SOLID', color: hexToRgb(config.button.bgColor) }]

// Добавить новое component property
button.addComponentProperty("hasIcon", "BOOLEAN", true)
```

**Плюсы:**
- Полный контроль над любым аспектом файла
- Можно автоматизировать создание всей дизайн-системы из JSON/кода
- Можно вызывать из AI-агента через MCP (cursor-talk-to-figma-mcp использует этот подход)

**Минусы:**
- Нужно разработать и поддерживать плагин
- Работает только с открытым Figma Desktop
- Нет headless-режима (нельзя запустить на CI/CD без UI)

### Сводная таблица

| Метод | Write-доступ | Обновляет components | Headless | Сложность |
|-------|-------------|---------------------|----------|-----------|
| REST API | Нет | Нет | Да | - |
| html-to-design MCP | Создаёт новое | Нет | Нет | Низкая |
| cursor-talk-to-figma-mcp | Да | Да | Нет | Средняя |
| Code Connect | Нет (только read) | Нет | Да | Низкая |
| Кастомный Plugin | Да (полный) | Да | Нет | Высокая |

---

## 4. Workflow создания дизайн-системы из плоского импорта

Пошаговый процесс трансформации текущего фрейма 2118x5881 в полноценную дизайн-систему.

### Шаг 1. Идентификация повторяющихся элементов

Просмотрите все 10 экранов и составьте список:

```
Повторяющиеся элементы в kopeika:
├── Buttons (primary, secondary, ghost) — ~15-20 instance'ов
├── CategoryCards (иконка + название + сумма) — ~8-12
├── TransactionRows (иконка + описание + сумма + дата) — ~20+
├── Input fields (текстовые поля) — ~5-8
├── Bottom Navigation — на каждом экране
├── Header (заголовок + back button) — на каждом экране
├── Icons (повторяющийся набор) — ~10-15 уникальных
└── Chart containers — 2-3
```

### Шаг 2. Создание Component из выделенного элемента

Для каждого уникального элемента:

1. Выделите лучший экземпляр элемента (самый чистый)
2. Нажмите `Ctrl+Alt+K` (Create Component) или правой кнопкой -> Create Component
3. Figma превратит Frame в Component (фиолетовая иконка ромба)
4. Переименуйте по конвенции: `Button/Primary`, `Card/Category`, `Input/Default`
5. Вынесите master components на отдельную страницу "Components" или "Design System"

### Шаг 3. Добавление Variant Properties

Для Button (пример):

1. Выделите master component Button
2. Дублируйте для каждого варианта (primary, secondary, ghost, disabled)
3. Выделите все варианты -> правой кнопкой -> "Combine as Variants"
4. Figma создаст Component Set с дефолтным property "Property 1"
5. Переименуйте property: "Type" со значениями primary, secondary, ghost
6. Добавьте property "State": default, hover, pressed, disabled
7. Добавьте boolean property "Has Icon": true/false
8. Добавьте text property "Label"

### Шаг 4. Создание Variables Collection

1. Откройте панель Variables (иконка в правой панели или через меню)
2. Создайте Collection "Primitives":
   - Добавьте color variables: `blue-500`, `gray-100`, `gray-900`, `green-500`, `red-500`
   - Добавьте number variables: `space-4`, `space-8`, `space-12`, `space-16`, `space-24`
   - Добавьте number variables: `radius-sm: 4`, `radius-md: 8`, `radius-lg: 12`
3. Создайте Collection "Semantic":
   - Добавьте 2 modes: Light, Dark
   - `text-primary` = gray-900 (Light) / white (Dark)
   - `surface-primary` = white (Light) / gray-900 (Dark)
   - `accent` = blue-500 (оба modes)
4. Создайте Collection "Component":
   - `button-bg` -> accent
   - `button-radius` -> radius-md
   - `card-padding` -> space-16

### Шаг 5. Привязка стилей компонентов к Variables

Для каждого master component:

1. Выделите master component "Button/Primary"
2. В панели Fill: нажмите на цвет -> иконка переменной (шестигранник) -> выберите `button-bg`
3. В Corner Radius: нажмите на значение -> иконка переменной -> выберите `button-radius`
4. В Auto-Layout Padding: привяжите к `space-12` (vertical) и `space-24` (horizontal)
5. Для текста внутри: привяжите fill к `button-text-primary`

Теперь изменение переменной `button-bg` автоматически обновит цвет ВСЕХ кнопок.

### Шаг 6. Замена копий на Instances

Это самый трудоёмкий шаг:

1. На каждом экране найдите элемент, соответствующий вашему component
2. Запомните позицию и размер
3. Удалите старый Frame
4. Из Assets panel перетащите instance нужного component
5. Расположите на том же месте
6. Примените необходимые overrides (текст, иконка)

**Совет:** Используйте `cursor-talk-to-figma-mcp` для автоматизации этого шага — AI-агент может программно заменить frames на instances.

### Шаг 7. Проверка: изменение master -> все instances обновились

Тест:
1. Перейдите к master component "Button"
2. Измените corner-radius с 8 на 16
3. Переключитесь на любой экран
4. Убедитесь, что все кнопки обновились
5. Откатите изменение (Ctrl+Z)

Дополнительная проверка:
- Переключите mode с Light на Dark на корневом фрейме экрана
- Все цвета должны переключиться через variables

---

## 5. Типичные компоненты для финансового приложения

### Button

```
Component Set: Button
├── Properties:
│   ├── Type: primary | secondary | ghost
│   ├── State: default | hover | pressed | disabled
│   ├── Size: large | medium | small
│   ├── Has Icon: boolean
│   └── Label: text
├── Structure:
│   └── [Auto-Layout: Horizontal, gap=8, padding=12/24]
│       ├── [Icon] (conditional visibility)
│       └── [Label Text]
└── Variables:
    ├── Fill → button-bg-{type}
    ├── Text → button-text-{type}
    ├── Radius → button-radius
    └── Padding → button-padding-{size}
```

### CategoryCard

```
Component Set: CategoryCard
├── Properties:
│   ├── Selected: boolean
│   └── Category: text (instance swap для иконки)
├── Structure:
│   └── [Auto-Layout: Vertical, gap=8, padding=16, align=center]
│       ├── [Icon Container: 48x48, rounded]
│       │   └── [Category Icon] (instance swap)
│       ├── [Category Label]
│       └── [Amount] (optional)
└── Variables:
    ├── Container Fill → card-surface
    ├── Icon Container Fill → category-icon-bg
    ├── Border Radius → card-radius
    └── Shadow → card-elevation
```

### TransactionRow

```
Component Set: TransactionRow
├── Properties:
│   ├── Type: expense | income
│   └── Has Date Separator: boolean
├── Structure:
│   └── [Auto-Layout: Horizontal, gap=12, padding=16/0]
│       ├── [Category Icon: 40x40]
│       ├── [Auto-Layout: Vertical, fill]
│       │   ├── [Description Text]
│       │   └── [Category + Time]
│       └── [Amount Text] (красный для expense, зелёный для income)
└── Variables:
    ├── Amount Color (expense) → text-expense
    ├── Amount Color (income) → text-income
    ├── Description → text-primary
    └── Secondary text → text-secondary
```

### Input

```
Component Set: Input
├── Properties:
│   ├── State: default | focused | error | disabled
│   ├── Has Label: boolean
│   ├── Has Helper Text: boolean
│   ├── Label: text
│   ├── Placeholder: text
│   └── Helper Text: text
├── Structure:
│   └── [Auto-Layout: Vertical, gap=4]
│       ├── [Label Text] (conditional)
│       ├── [Input Container: Auto-Layout Horizontal, padding=12/16]
│       │   ├── [Leading Icon] (optional)
│       │   ├── [Input Text / Placeholder]
│       │   └── [Trailing Icon] (optional)
│       └── [Helper Text] (conditional, red for error)
└── Variables:
    ├── Border → input-border-{state}
    ├── Background → input-surface
    ├── Text → text-primary
    ├── Placeholder → text-tertiary
    └── Error → text-error
```

### BottomNavigation

```
Component: BottomNavigation
├── Properties:
│   └── Active Tab: home | transactions | add | analytics | settings
├── Structure:
│   └── [Auto-Layout: Horizontal, space-between, padding=8/0]
│       ├── [NavItem: Home]
│       ├── [NavItem: Transactions]
│       ├── [NavItem: Add (FAB)]
│       ├── [NavItem: Analytics]
│       └── [NavItem: Settings]
└── Sub-component: NavItem
    ├── Properties:
    │   ├── Active: boolean
    │   ├── Icon: instance swap
    │   └── Label: text
    └── Variables:
        ├── Icon Color (active) → accent-primary
        ├── Icon Color (inactive) → text-tertiary
        └── Label Color → same as icon
```

### Header

```
Component Set: Header
├── Properties:
│   ├── Type: default | with-back | transparent
│   ├── Has Right Action: boolean
│   ├── Title: text
│   └── Right Icon: instance swap
├── Structure:
│   └── [Auto-Layout: Horizontal, space-between, padding=16]
│       ├── [Back Button] (conditional)
│       ├── [Title Text]
│       └── [Right Action] (conditional)
└── Variables:
    ├── Background → header-surface
    ├── Title → text-primary
    └── Icon → icon-primary
```

### Chart/Graph Container

```
Component: ChartContainer
├── Properties:
│   ├── Type: pie | bar | line
│   ├── Has Legend: boolean
│   └── Title: text
├── Structure:
│   └── [Auto-Layout: Vertical, gap=16, padding=20]
│       ├── [Header: Title + Period Selector]
│       ├── [Chart Area: Fixed Height 200]
│       └── [Legend] (conditional)
└── Notes:
    - Chart Area — placeholder frame
    - Реальная визуализация рендерится в коде
    - В Figma — статичное представление для прототипа
```

---

## Источники

- [Design System Mastery with Figma Variables: The 2025/2026 Best-Practice Playbook](https://www.designsystemscollective.com/design-system-mastery-with-figma-variables-the-2025-2026-best-practice-playbook-da0500ca0e66)
- [How to Build a Design System in Figma: A Practical Guide (2026)](https://muz.li/blog/how-to-build-a-design-system-in-figma-a-practical-guide-2026/)
- [Figma Design Systems in 2026: 26 Scalable Features & Tips](https://zeroheight.com/blog/building-scalable-design-systems-with-figma-26-tips-for-2026/)
- [Create and use variants — Figma Learn](https://help.figma.com/hc/en-us/articles/360056440594-Create-and-use-variants)
- [Creating and organizing Variants — Figma Best Practices](https://www.figma.com/best-practices/creating-and-organizing-variants/)
- [Explore component properties — Figma Learn](https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties)
- [Guide to variables in Figma — Figma Learn](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma)
- [Update 1: Tokens, variables, and styles — Figma Learn](https://help.figma.com/hc/en-us/articles/18490793776023-Update-1-Tokens-variables-and-styles)
- [Understanding Variables, Styles and Tokens in Design Systems](https://figr.design/blog/figma-tokens-in-design-systems)
- [ComponentNode — Figma Plugin API](https://www.figma.com/plugin-docs/api/ComponentNode/)
- [Editing Properties — Figma Plugin API](https://www.figma.com/plugin-docs/editing-properties/)
- [Introduction — Figma Plugin Docs](https://developers.figma.com/docs/plugins/)
- [Figma REST API Introduction](https://developers.figma.com/docs/rest-api/)
- [cursor-talk-to-figma-mcp — GitHub (Grab)](https://github.com/grab/cursor-talk-to-figma-mcp)
- [Code Connect — Figma Learn](https://help.figma.com/hc/en-us/articles/23920389749655-Code-Connect)
- [Code Connect Introduction — Figma Developer Docs](https://developers.figma.com/docs/code-connect/)
- [Figma MCP: generate_figma_design should resolve HTML elements to existing library components — Figma Forum](https://forum.figma.com/suggest-a-feature-11/figma-mcp-generate-figma-design-should-resolve-html-elements-to-existing-library-components-instead-of-raw-frames-51286)
- [Guide to the Figma MCP server — Figma Learn](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)
