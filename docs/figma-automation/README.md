# Автоматизация работы с Figma через AI

## Предисловие

Попытка автоматизировать создание и обновление дизайна в Figma из удалённой среды (VM/CI) столкнулась с серией ограничений: GUI-зависимость инструментов, отсутствие write-эндпоинтов в REST API, mixed-content блокировки WebSocket-туннелей и headless-детекция. Нужно было понять, что возможно, что нет, и как оптимально выстроить рабочий процесс.

Исследование проведено на практике — с тестированием Figma REST API, Plugin API, MCP-серверов (официальный, Framelink, cursor-talk-to-figma), WebSocket-мостов через Cloudflare/ngrok/Tailscale и Playwright с cookies. Зафиксировано что работает, что ломается, и почему.

(Исходный контекст — проект [kateio/kopeika](https://github.com/kateio/kopeika).)

## Содержание

- [01-remote-vs-local.md](01-remote-vs-local.md) — почему удалённая VM не справляется с Figma-автоматизацией и какие варианты есть: от Xvfb + headed Chrome до официального Remote MCP Server

- [02-figma-api-mcp-ecosystem.md](02-figma-api-mcp-ecosystem.md) — полный обзор Figma REST API, Plugin API и MCP-серверов (официальный, Framelink, cursor-talk-to-figma), что умеет каждый и где границы

- [03-design-system-with-ai.md](03-design-system-with-ai.md) — какие задачи дизайн-системы можно автоматизировать через AI-агентов + Figma MCP, а какие нельзя; workflows, промпты и практики

- [04-recommendations.md](04-recommendations.md) — конкретный план действий: настройка инструментов, workflows код-Figma, что можно с удалённой VM

## Ключевые выводы

1. **`use_figma`** (write-tool в официальном Figma MCP, бета) — позволяет программно создавать и обновлять компоненты, переменные и фреймы. Работает через remote MCP server без локального браузера.

2. **`generate_figma_design`** (html-to-design) — требует залогиненный браузер на той же машине. На удалённой VM без GUI не работает.

3. **Дизайн-система — обязательное условие** для AI-автоматизации. Без компонентов и переменных AI-агент не может обновить элемент один раз и получить каскадное обновление на всех экранах.

4. **Figma Pro достаточно** для базовой AI-автоматизации. Enterprise нужен только для Variables REST API и Code Connect.

5. **Удалённая VM** может делать read и write через remote MCP server (`use_figma`). Не может — `generate_figma_design`.

6. **AI лучше всего работает с Figma** при чётком именовании слоёв, организованной структуре файла и дизайн-системе на Variables — это даёт MCP-серверу структурированный контекст.

7. **Двусторонний workflow реален**: код в Figma (через `use_figma`) и Figma в код (через `get_design_context` + кодогенерация).

---

Дата исследования: май 2026. Figma MCP `use_figma` находится в бета-версии.
