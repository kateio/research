# 02. Экосистема Figma API и MCP-серверов

> Исследовательский документ проекта kopeika
> Дата: 2026-05-09

---

## 1. Figma REST API

Базовый URL: `https://api.figma.com`

Полная OpenAPI-спецификация: [figma/rest-api-spec](https://github.com/figma/rest-api-spec)

---

### 1.1 Read endpoints (только чтение)

| Endpoint | Описание | Scope |
|----------|----------|-------|
| `GET /v1/files/:file_key` | JSON-представление всего файла (узлы, структура, стили) | `file_content:read` |
| `GET /v1/files/:file_key/nodes` | Получить конкретные узлы по `ids` параметру | `file_content:read` |
| `GET /v1/files/:file_key/metadata` | Метаданные файла без контента (лёгкий запрос) | `file_metadata:read` |
| `GET /v1/images/:file_key` | Рендер узлов в PNG/SVG/PDF (по node IDs) | `file_content:read` |
| `GET /v1/files/:file_key/images` | Все image fills (пользовательские изображения) в файле | `file_content:read` |
| `GET /v1/files/:file_key/comments` | Все комментарии к файлу | `file_comments:read` |
| `GET /v1/files/:file_key/versions` | История версий файла | `file_content:read` |
| `GET /v1/teams/:team_id/components` | Опубликованные компоненты команды (paginated) | `team_library_content:read` |
| `GET /v1/teams/:team_id/styles` | Опубликованные стили команды (paginated) | `team_library_content:read` |
| `GET /v1/teams/:team_id/component_sets` | Наборы компонентов (variants) команды | `team_library_content:read` |
| `GET /v1/components/:key` | Метаданные конкретного компонента по ключу | `library_assets:read` |
| `GET /v1/component_sets/:key` | Метаданные набора компонентов по ключу | `library_assets:read` |
| `GET /v1/styles/:key` | Метаданные конкретного стиля | `library_assets:read` |
| `GET /v1/files/:file_key/dev_resources` | Dev resources, привязанные к узлам | `dev_resources:read` |

**Примечания:**
- Рендеренные изображения (images endpoint) истекают через 30 дней
- Image fills URL истекают через 14 дней
- Endpoint `/v1/files/:file_key` возвращает полное дерево документа — может быть очень тяжёлым для больших файлов

---

### 1.2 Write endpoints (запись/изменение)

| Endpoint | Метод | Описание | Scope |
|----------|-------|----------|-------|
| `/v1/files/:file_key/comments` | POST | Создать комментарий | `file_comments:write` |
| `/v1/files/:file_key/comments/:comment_id` | DELETE | Удалить свой комментарий | `file_comments:write` |
| `/v1/files/:file_key/comments/:comment_id/reactions` | POST | Добавить реакцию на комментарий | `file_comments:write` |
| `/v1/files/:file_key/comments/:comment_id/reactions` | DELETE | Удалить реакцию | `file_comments:write` |
| `/v1/files/:file_key/dev_resources` | POST | Создать dev resource (ссылку) | `dev_resources:write` |
| `/v1/files/:file_key/dev_resources` | PUT | Обновить dev resource | `dev_resources:write` |
| `/v1/files/:file_key/dev_resources` | DELETE | Удалить dev resource | `dev_resources:write` |
| `/v1/files/:file_key/variables` | POST | Bulk create/update/delete переменных (Enterprise) | `variables:write` |
| `/v1/webhooks` | POST | Создать webhook | `webhooks:write` |
| `/v1/webhooks/:webhook_id` | PUT | Обновить webhook | `webhooks:write` |
| `/v1/webhooks/:webhook_id` | DELETE | Удалить webhook | `webhooks:write` |

**Что можно записывать через REST API:**
- Комментарии и реакции
- Dev resources (URL-ссылки для разработчиков, привязанные к узлам)
- Переменные (Variables) — только Enterprise
- Webhooks (подписки на события)

---

### 1.3 Variables API (Enterprise only)

**Доступно только для full members Enterprise организации + edit access к файлу.**

Три эндпоинта:

1. **GET /v1/files/:file_key/variables/local** — Локальные переменные файла + remote переменные, используемые в файле
2. **GET /v1/files/:file_key/variables/published** — Опубликованные переменные из этого файла
3. **POST /v1/files/:file_key/variables** — Bulk-операции (create/update/delete)

POST endpoint принимает 4 массива в body (применяются в порядке):
- `variableCollections` — создание/обновление/удаление коллекций и extended collections
- `variableModes` — создание/обновление/удаление режимов (modes)
- `variables` — создание/обновление/удаление самих переменных
- `variableModeValues` — значения переменных по режимам

**Что даёт Variables API:**
- Полная синхронизация дизайн-токенов между кодом и Figma
- CI/CD pipeline для обновления переменных (цвета, spacing, typography)
- Генерация переменных из JSON/YAML спецификаций
- Миграция дизайн-системы программатически

**Почему Enterprise only:** Figma объясняет это сложностью инфраструктуры и необходимостью обеспечить стабильность для больших команд. Сообщество активно критикует это ограничение.

---

### 1.4 Component Set / Library API

**Доступно на всех платных планах (Pro+).**

Read-only операции:
- `GET /v1/teams/:team_id/components` — список всех опубликованных компонентов команды (paginated)
- `GET /v1/teams/:team_id/styles` — список стилей команды
- `GET /v1/teams/:team_id/component_sets` — наборы компонентов (variants)
- `GET /v1/components/:key` — метаданные компонента (key, file_key, node_id, thumbnail_url, name, description, containing_frame)
- `GET /v1/component_sets/:key` — метаданные набора вариантов

**Ограничения:**
- Только read — нельзя создать/обновить/удалить компоненты и стили через REST API
- Нельзя получить содержимое (дочерние узлы) компонента из библиотеки без запроса файла целиком
- Tier 3 endpoints — самые строгие rate limits

---

### 1.5 Что точно НЕЛЬЗЯ через REST API

| Операция | Статус |
|----------|--------|
| Создать/изменить/удалить узлы (frame, rectangle, text, etc.) | НЕЛЬЗЯ |
| Создать/изменить компоненты | НЕЛЬЗЯ |
| Создать/изменить стили (paint, text, effect styles) | НЕЛЬЗЯ |
| Менять свойства узлов (position, size, fills, strokes) | НЕЛЬЗЯ |
| Менять структуру дерева (перемещать/вложить узлы) | НЕЛЬЗЯ |
| Создать страницы (pages) | НЕЛЬЗЯ |
| Auto Layout настройки | НЕЛЬЗЯ |
| Instances — создать/detach/swap | НЕЛЬЗЯ |
| Экспортировать в реальном времени (streaming) | НЕЛЬЗЯ |

**Вывод:** REST API по сути read-only для дизайн-контента. Писать можно только мета-данные (comments, dev resources, variables на Enterprise).

---

### 1.6 Rate Limits

Figma использует **leaky bucket** алгоритм. При превышении лимита — HTTP 429 с `Retry-After` header.

С **17 ноября 2025** действуют обновлённые лимиты:

| Tier | Starter (Free) | Pro | Organization | Enterprise |
|------|----------------|-----|--------------|------------|
| Tier 1 (лёгкие GET) | ~30 req/min | ~120 req/min | ~120 req/min | ~120 req/min |
| Tier 2 (средние GET) | ~20 req/min | ~60 req/min | ~60 req/min | ~60 req/min |
| Tier 3 (тяжёлые/library) | ~10 req/min | ~50 req/min | ~50 req/min | ~50 req/min |

*Точные значения — см. [официальную таблицу](https://developers.figma.com/docs/rest-api/rate-limits/)*

**Факторы:**
- Rate limits per-user, per-plan, per-app (для OAuth)
- Для PAT — per-user, per-plan
- Файлы на Free плане имеют самые строгие лимиты, даже если запрос делает Enterprise пользователь

---

### 1.7 Аутентификация

#### Personal Access Token (PAT)
- Генерируется в Settings -> Personal Access Tokens
- С 2025: **максимальный срок жизни 90 дней** (non-expiring больше нельзя создать)
- Header: `X-Figma-Token: <token>` или `Authorization: Bearer <token>`
- Привязан к пользователю — наследует его права доступа
- Новые гранулярные scopes (вместо устаревших `files:read`)

#### OAuth 2.0
- Authorization Code flow
- Для публичных приложений (плагинов, интеграций)
- С ноября 2025: обязательный review перед публикацией OAuth-приложений
- Требуются конкретные scopes: `file_content:read`, `file_metadata:read`, `file_comments:write` и т.д.
- Refresh tokens для долгоживущего доступа

**Рекомендация для автоматизации:** PAT для личного использования, OAuth для shared-инструментов.

---

## 2. Figma Plugin API (внутри plugins)

### 2.1 Что может плагин, чего не может REST API

Plugin API предоставляет **полный CRUD на все элементы дизайна**:

| Возможность | Plugin API | REST API |
|-------------|-----------|----------|
| Создать узлы (frame, rect, text, ellipse, line, polygon, star, vector, etc.) | ДА | НЕТ |
| Изменить свойства узлов (fills, strokes, effects, position, size, rotation) | ДА | НЕТ |
| Создать/редактировать компоненты | ДА | НЕТ |
| Создать/редактировать стили (paint, text, effect, grid) | ДА | НЕТ |
| Работа с Auto Layout | ДА | НЕТ |
| Создать/изменить переменные (Variables) | ДА | НЕТ (только Enterprise) |
| Импортировать компоненты из библиотеки | ДА (`importComponentByKeyAsync`) | НЕТ |
| Управлять страницами | ДА | НЕТ |
| Создать instances / swap variants | ДА | НЕТ |
| Экспортировать узлы в PNG/SVG/PDF | ДА (`exportAsync`) | ДА (через images endpoint) |
| Читать структуру файла | ДА | ДА |
| Bind variables к свойствам | ДА | НЕТ |

---

### 2.2 Как пишется плагин

**Стек:** TypeScript (рекомендуется) или JavaScript

**Структура проекта:**
```
my-plugin/
├── manifest.json       # Манифест плагина
├── code.ts            # Основной код (main thread, sandbox)
├── ui.html            # UI (iframe, опционально)
└── package.json
```

**manifest.json (минимальный):**
```json
{
  "name": "My Plugin",
  "id": "1234567890",
  "api": "1.0.0",
  "main": "code.js",
  "ui": "ui.html",
  "editorType": ["figma"],
  "networkAccess": {
    "allowedDomains": ["https://my-server.com"],
    "reasoning": "Plugin communicates with backend"
  }
}
```

**Основной код (code.ts):**
```typescript
// Доступ к Figma scene через глобальный объект figma
const rect = figma.createRectangle()
rect.x = 100
rect.y = 100
rect.resize(200, 100)
rect.fills = [{ type: 'SOLID', color: { r: 1, g: 0, b: 0 } }]
figma.currentPage.appendChild(rect)
```

---

### 2.3 Можно ли запустить headless / автоматизированно

**НЕТ. Plugin API работает ТОЛЬКО внутри Figma UI (браузер или desktop-приложение).**

- Плагин запускается пользователем вручную через меню или hotkey
- Нет CLI, нет headless режима, нет возможности запустить по cron
- Figma не предоставляет headless renderer или sandbox для плагинов
- Единственный способ "автоматизировать" — держать Figma открытой с запущенным плагином, который слушает внешние команды

---

### 2.4 Связь плагина с внешним сервером

Архитектура двухслойная:

```
[Main Thread (sandbox)]  <--message passing-->  [UI iframe]  <--HTTP/WS-->  [External Server]
     ↓                                              ↓
  Figma Scene API                            Browser APIs (fetch, WebSocket)
```

**Механизмы связи:**
1. **HTTP (fetch)** из UI iframe → внешний сервер
2. **WebSocket** из UI iframe → внешний сервер (для realtime двусторонней связи)
3. **Message passing** между iframe и main thread:
   - `figma.ui.postMessage(data)` — из main → UI
   - `figma.ui.onmessage = (msg) => {...}` — из UI → main

**Типичный паттерн для MCP-интеграции:**
1. Плагин открывает WebSocket соединение из UI iframe
2. Внешний сервер отправляет команды через WebSocket
3. UI iframe передаёт команды в main thread через postMessage
4. Main thread выполняет операции над Figma scene
5. Результат возвращается обратно по цепочке

---

### 2.5 Ограничения Plugin API

| Ограничение | Описание |
|-------------|----------|
| **Network Access** | Только домены из `networkAccess.allowedDomains` в manifest |
| **CORS** | Plugin iframe имеет `null` origin — работают только API с `Access-Control-Allow-Origin: *` |
| **Storage** | `figma.clientStorage` — key-value, лимит ~1MB |
| **Нет доступа к файловой системе** | Нельзя читать/писать локальные файлы |
| **Нет фонового выполнения** | Плагин работает только пока открыт UI |
| **Нет доступа к другим файлам** | Только текущий открытый файл |
| **Библиотечные компоненты** | Доступ только к тем, что уже в файле или через `importComponentByKeyAsync` |
| **Timeout** | Долгие операции могут быть убиты Figma |
| **Sandbox** | Main thread не имеет доступа к DOM, fetch, setTimeout |

---

## 3. MCP-серверы для Figma — детальный обзор

---

### 3A. Figma Dev Mode MCP (официальный)

**URL:** https://developers.figma.com/docs/figma-mcp-server/
**Тип:** Remote MCP server (hosted by Figma) + опциональный Desktop server
**Статус:** Beta (бесплатно на время бета, далее будет usage-based)

#### Что включает (tools):

| Tool | Описание | Тип |
|------|----------|-----|
| `get_design_context` | Структурированное React + Tailwind представление выделенного фрейма | Read |
| `get_variables_and_styles` | Переменные и стили из selection (цвета, spacing, typography) | Read |
| `generate_figma_design` | Отправить HTML/CSS UI в Figma как нативные слои (html-to-design) | Write |
| `generate_diagram` | Создать архитектурные диаграммы и ERD в FigJam | Write |
| `get_code_connect_suggestions` | Найти маппинги Figma-компонентов на код-компоненты | Read |
| `confirm_code_connect_mappings` | Подтвердить маппинги Code Connect | Write |

#### Тарифы Figma и доступ:

| План | Seat | Лимит tool calls |
|------|------|-----------------|
| Starter (Free) | View/Collab | 6 calls/месяц |
| Pro/Org | Dev seat | 200 calls/день |
| Pro/Org | Full seat | 200 calls/день |
| Enterprise | Full/Dev | 200 calls/день (расширенные) |

Desktop server доступен на Dev или Full seat для всех платных планов.

#### Механизм работы html-to-design:

1. AI-агент генерирует HTML/CSS код
2. MCP server вызывает tool `generate_figma_design`
3. Код передаётся в capture.js (html.to.design инфраструктура от divriots)
4. Capture.js рендерит HTML в headless browser
5. Результат конвертируется в нативные Figma-слои (frames, text, rectangles с правильными свойствами)
6. Слои вставляются в указанный файл/страницу

#### Настройка в Claude Code:

```json
// .claude/settings.json или ~/.claude/settings.json
{
  "mcpServers": {
    "figma": {
      "type": "url",
      "url": "https://mcp.figma.com/mcp"
    }
  }
}
```

При первом вызове — OAuth авторизация через браузер.

#### Настройка в Cursor / VS Code:

```json
// .cursor/mcp.json или .vscode/mcp.json
{
  "mcpServers": {
    "figma": {
      "type": "url",
      "url": "https://mcp.figma.com/mcp"
    }
  }
}
```

#### Настройка Desktop server (альтернатива remote):

```json
{
  "mcpServers": {
    "figma": {
      "command": "figma",
      "args": ["mcp"],
      "transport": "stdio"
    }
  }
}
```
Требует установленного Figma Desktop app.

---

### 3B. Figma-Context-MCP (GLips/Figma-Context-MCP, ранее figma-developer-mcp / framelink)

**GitHub:** https://github.com/GLips/Figma-Context-MCP
**Тип:** Standalone MCP server (npm package)
**Статус:** Active, community-maintained (4000+ stars)

#### Что делает:
Read-only доступ к Figma файлам через PAT. Оптимизирован для передачи контекста дизайна в AI-агенты для code generation.

#### Tools:

| Tool | Описание |
|------|----------|
| `get_figma_data` | Получить структурированные данные дизайна из Figma файла/node (упрощённое дерево, layout, стили) |
| `download_figma_images` | Скачать рендеры узлов как изображения |

#### Ключевые особенности:
- Упрощает и оптимизирует JSON из Figma REST API (убирает лишнее, оставляет значимое для кодогенерации)
- Снижает количество токенов, отправляемых в LLM
- Поддерживает Docker deployment
- Работает с любым MCP-совместимым клиентом

#### Настройка:

```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "figma-developer-mcp"],
      "env": {
        "FIGMA_API_KEY": "<your-personal-access-token>"
      }
    }
  }
}
```

#### Использование для design-to-code:
1. Передаёшь URL фрейма из Figma
2. MCP server извлекает layout-данные, стили, spacing
3. AI-агент получает структурированный контекст
4. Генерирует код, максимально близкий к дизайну

#### Ограничения:
- Read-only (не может изменять Figma)
- Зависит от Figma REST API rate limits
- Требует PAT (максимум 90 дней жизни)
- Проблемы с sharp/libvips на некоторых ARM платформах

---

### 3C. cursor-talk-to-figma-mcp (sonnylazuardi / grab)

**GitHub:** https://github.com/sonnylazuardi/cursor-talk-to-figma-mcp (перенесён в https://github.com/grab/cursor-talk-to-figma-mcp)
**Тип:** MCP + WebSocket bridge + Figma Plugin
**Статус:** Active, community (6000+ stars)

#### Архитектура:

```
┌─────────────────┐     stdio      ┌──────────────────┐     WebSocket     ┌─────────────────┐
│  AI Agent       │ ◄────────────► │  MCP Server      │ ◄───────────────► │  Socket Server  │
│  (Cursor/Claude)│                │  (Bun/Node)      │                   │  (localhost:3055)│
└─────────────────┘                └──────────────────┘                   └────────┬────────┘
                                                                                    │ WebSocket
                                                                          ┌────────▼────────┐
                                                                          │  Figma Plugin   │
                                                                          │  (UI iframe WS) │
                                                                          └────────┬────────┘
                                                                                    │ postMessage
                                                                          ┌────────▼────────┐
                                                                          │  Plugin Main    │
                                                                          │  (Figma Scene)  │
                                                                          └─────────────────┘
```

**Три компонента:**
1. **MCP Server** — регистрирует tools, принимает команды от AI-агента
2. **Socket Server** — WebSocket relay на `localhost:3055`
3. **Figma Plugin** — подключается к socket server, выполняет команды над scene

#### Полный список tools:

**Управление соединением:**
- `join_channel` — подключиться к каналу (обязательно перед работой)

**Чтение:**
- `get_document_info` — информация о документе
- `get_selection` — текущее выделение
- `get_node_info` — свойства конкретного узла
- `get_styles` — стили документа
- `get_local_variables` — локальные переменные

**Создание узлов:**
- `create_rectangle` — создать прямоугольник (x, y, width, height, name)
- `create_frame` — создать фрейм
- `create_text` — создать текст (с параметрами шрифта)
- `create_ellipse` — создать эллипс
- `create_polygon` — создать полигон
- `create_star` — создать звезду
- `create_line` — создать линию
- `create_component` — создать компонент
- `create_component_set` — создать набор вариантов

**Модификация:**
- `set_text_content` — изменить текст узла
- `set_multiple_text_contents` — batch-обновление текстов
- `update_node_properties` — обновить свойства узла (fills, strokes, position, size)
- `set_fill_color` — установить цвет заливки
- `set_stroke_color` — установить цвет обводки
- `move_node` — переместить узел
- `resize_node` — изменить размер
- `delete_node` — удалить узел
- `set_corner_radius` — скругление углов
- `set_auto_layout` — настроить Auto Layout

**Компоненты и instances:**
- `create_instance` — создать instance компонента
- `set_instance_swap` — заменить instance
- `detach_instance` — отсоединить instance

**Экспорт:**
- `export_node_as_image` — экспорт узла
- `flatten_node` — объединить в один слой

#### Настройка:

```json
{
  "mcpServers": {
    "talk-to-figma": {
      "command": "bunx",
      "args": ["cursor-talk-to-figma-mcp"]
    }
  }
}
```

Плюс запуск socket server: `bunx cursor-talk-to-figma-mcp-socket`

И установка плагина в Figma (из Community или локально).

#### Известные проблемы:
- **localhost-only** — WebSocket работает только на localhost, нельзя использовать с remote серверами
- **Connection drops** — WebSocket соединение может разрываться, требует reconnect
- **Figma должна быть открыта** — плагин работает только при открытом Figma UI
- **Нет persistence** — при перезагрузке Figma нужно заново запустить плагин и подключиться к каналу
- **Конфликты портов** — порт 3055 может быть занят
- **Bun dependency** — требует Bun runtime (не Node.js)

---

### 3D. Figma First Draft / Make / AI — нативные функции Figma (не MCP)

Это встроенные AI-функции внутри Figma, которые НЕ являются MCP-серверами и недоступны через внешние API.

#### Figma First Draft
- Генерация UI wireframes/дизайнов из текстового промпта
- Использует GPT-4 (OpenAI) и Amazon Titan
- Основана на Figma-built библиотеках компонентов (mobile/desktop design systems)
- Создаёт редактируемые нативные фреймы из промпта типа "fintech app dashboard with charts"
- В будущем — поддержка кастомных дизайн-систем компании

#### Figma Make (AI-генерация)
- Похож на First Draft, но для более конкретных компонентов
- Генерирует с учётом существующего дизайн-контекста файла

#### Figma AI Tools (Visual Intelligence)
- Rename layers по контенту
- Auto-suggestions для spacing и alignment
- AI-powered search по файлу

**Ключевое ограничение:** Все эти функции работают ТОЛЬКО внутри Figma UI. Нет API для их вызова извне. Нельзя интегрировать с CI/CD или внешними агентами.

---

### 3E. Прочие community MCP серверы

| Проект | GitHub | Описание |
|--------|--------|----------|
| **thirdstrandstudio/mcp-figma** | [GitHub](https://github.com/thirdstrandstudio/mcp-figma) | Figma MCP Server с полным функционалом REST API |
| **TimHolden/figma-mcp-server** | [GitHub](https://github.com/TimHolden/figma-mcp-server) | MCP server implementation for Figma API |
| **gethopp/figma-mcp-bridge** | [GitHub](https://github.com/gethopp/figma-mcp-bridge) | Обход rate limits через WebSocket plugin-server bridge, streaming данных |
| **JayZeeDesign/figma-mcp** | [mcpservers.org](https://mcpservers.org/servers/JayZeeDesign/figma-mcp) | Community MCP для Figma |
| **html.to.design MCP** | [html.to.design/docs/mcp-tab](https://html.to.design/docs/mcp-tab/) | Import любого веб-сайта в Figma через MCP (от divriots) |
| **southleft/figma-console-mcp** | [GitHub](https://github.com/southleft/figma-console-mcp) | Desktop Bridge Plugin для консольного доступа |

---

## 4. Сравнительная таблица

| Имя | Тип | Read | Write | Зависимости | Тарифы Figma | Статус |
|-----|-----|------|-------|-------------|--------------|--------|
| **Figma REST API** | HTTP API | Полное чтение файлов, узлов, изображений, компонентов | Comments, dev resources, variables (Enterprise), webhooks | PAT или OAuth | Все планы (rate limits зависят от плана) | Stable, production |
| **Figma Plugin API** | JS API внутри Figma | Полный доступ к scene | Полный CRUD на все узлы, компоненты, стили, переменные | Figma Desktop/Web открыта | Все планы | Stable |
| **Figma Dev Mode MCP (official)** | Remote MCP server | `get_design_context`, `get_variables_and_styles`, `get_code_connect_suggestions` | `generate_figma_design`, `generate_diagram`, `confirm_code_connect_mappings` | OAuth через браузер | Dev/Full seat, платные планы (бета — бесплатно) | Beta |
| **GLips/Figma-Context-MCP** | Standalone MCP (npm) | `get_figma_data`, `download_figma_images` | НЕТ | PAT, Node.js/npx | Все планы (через REST API) | Active, community |
| **cursor-talk-to-figma-mcp** | MCP + WebSocket + Plugin | Чтение узлов, selection, styles, variables | Полный CRUD: create/update/delete узлов, компонентов, Auto Layout | Bun, Figma Desktop открыта, плагин запущен | Все планы | Active, community |
| **html.to.design MCP** | Remote MCP | Нет | Импорт HTML→Figma layers | OAuth | Paid (html.to.design подписка) | Active |
| **gethopp/figma-mcp-bridge** | WebSocket bridge + Plugin | Streaming данных из Figma | Через плагин | Plugin в Figma, Node.js | Все планы | Community |

---

## Источники

- [Figma REST API — Introduction](https://developers.figma.com/docs/rest-api/)
- [Figma REST API — File Endpoints](https://developers.figma.com/docs/rest-api/file-endpoints/)
- [Figma REST API — Variables Endpoints](https://developers.figma.com/docs/rest-api/variables-endpoints/)
- [Figma REST API — Component Endpoints](https://developers.figma.com/docs/rest-api/component-endpoints/)
- [Figma REST API — Rate Limits](https://developers.figma.com/docs/rest-api/rate-limits/)
- [Figma REST API — Authentication](https://developers.figma.com/docs/rest-api/authentication/)
- [Figma REST API — Comments Endpoints](https://developers.figma.com/docs/rest-api/comments-endpoints/)
- [Figma REST API — Changelog](https://developers.figma.com/docs/rest-api/changelog/)
- [Figma Plugin API — Introduction](https://developers.figma.com/docs/plugins/)
- [Figma Plugin API — How Plugins Run](https://developers.figma.com/docs/plugins/how-plugins-run/)
- [Figma Plugin API — Making Network Requests](https://www.figma.com/plugin-docs/making-network-requests/)
- [Figma Plugin API — Manifest](https://developers.figma.com/docs/plugins/manifest/)
- [Figma MCP Server — Introduction](https://developers.figma.com/docs/figma-mcp-server/)
- [Figma MCP Server — Tools and Prompts](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/)
- [Figma MCP Server — Plans, Access and Permissions](https://developers.figma.com/docs/figma-mcp-server/plans-access-and-permissions/)
- [Figma MCP Server — Remote Server Installation](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)
- [Figma MCP Server — Local Server Installation](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/)
- [Figma Blog — Introducing our Dev Mode MCP server](https://www.figma.com/blog/introducing-figma-mcp-server/)
- [Figma Learn — Guide to the Figma MCP server](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)
- [Figma Learn — Claude Code and Figma: Set up the MCP server](https://help.figma.com/hc/en-us/articles/39888612464151-Claude-Code-and-Figma-Set-up-the-MCP-server)
- [GitHub — GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP)
- [GitHub — grab/cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp)
- [GitHub — figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)
- [Figma Learn — Use First Draft with Figma AI](https://help.figma.com/hc/en-us/articles/23955143044247-Use-First-Draft-with-Figma-AI)
- [Figma — AI Features](https://www.figma.com/ai/)
- [html.to.design — MCP documentation](https://html.to.design/docs/mcp-tab/)
- [Updates to Figma's Developer Platform](https://developers.figma.com/docs/updates-to-figmas-developer-platform/)
