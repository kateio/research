# Figma-автоматизация: удалённая VM vs локальный Claude Code

## 1. Введение

Локальный Claude Code на macOS без проблем работает с Figma через официальный MCP-сервер (`html-to-design`). Вся цепочка — от генерации HTML до появления слоёв на canvas Figma — происходит за секунды. Однако при переносе рабочего процесса на удалённую VM (Linux) возникают критические блокировки: отсутствие GUI-браузера, невозможность открыть URL через `open`, mixed-content блокировки, нестабильность WebSocket-туннелей и anti-bot-детекция.

Цель документа — зафиксировать механику работы локального стека, систематизировать блокировки удалённого и предложить решения на основе проведённых экспериментов.

---

## 2. Как работает локальный Claude + Figma MCP

### Архитектура html-to-design

```
┌─────────────┐    generate_figma_design     ┌──────────────────┐
│ Claude Code │ ──────────────────────────── │  MCP Server      │
│  (macOS)    │     HTML + captureId         │  html.to.design  │
└─────────────┘                              └────────┬─────────┘
       │                                              │
       │  open URL (macOS)                            │
       ▼                                              │
┌─────────────┐    capture.js сериализует DOM         │
│ Chrome      │ ─────────────────────────────────────►│
│ (залогинен  │                                       │
│  в Figma)   │                                       ▼
└─────────────┘                              ┌──────────────────┐
                                             │ Figma серверы    │
                                             │ (процессинг)     │
                                             └────────┬─────────┘
                                                      │
                                          polling captureId
                                          каждые 5s (до 10 раз)
                                                      │
                                                      ▼
                                             status: completed
                                             слои на canvas
```

### Пошаговый процесс

1. **Claude генерирует HTML** — агент создаёт разметку с inline-стилями или Tailwind-классами.
2. **Вызов `generate_figma_design`** — MCP-сервер принимает HTML, возвращает `captureId` и URL вида `https://mcp.figma.com/...?captureId=xxx`.
3. **`open URL` в macOS** — системная команда открывает URL в дефолтном браузере (Chrome). Браузер уже залогинен в Figma.
4. **capture.js выполняется в контексте страницы** — скрипт сериализует DOM в Figma-совместимый формат и отправляет данные на серверы Figma.
5. **Polling** — MCP-сервер опрашивает статус `captureId` каждые 5 секунд (до 10 попыток). Когда статус `completed` — слои появляются на canvas.

### Почему это работает локально

- Браузер **на той же машине**, где работает Claude Code
- Браузер **залогинен** в Figma (cookies, session)
- Команда `open` **нативно** открывает URL в GUI-браузере
- **Нет прокси**, нет туннелей, нет latency

Источники:
- [html.to.design MCP Documentation](https://html.to.design/docs/mcp-tab/)
- [From Claude to Figma via MCP](https://html.to.design/blog/from-claude-to-figma-via-mcp/)
- [Figma MCP Server Guide](https://github.com/figma/mcp-server-guide)

---

## 3. Гипотезы блокировок на удалённой VM

### 3.1 Браузер не залогинен в Figma на VM

| Параметр | Значение |
|----------|----------|
| **Суть проблемы** | На VM нет GUI-браузера с активной сессией Figma. capture.js требует авторизованный контекст. |
| **Подтверждение** | Playwright с импортированными cookies (Cookie-Editor JSON → storageState) смог авторизоваться в Figma. Но headless-режим без GUI не позволяет запускать UI-плагины. |
| **Решение** | Headed Chromium через Xvfb + cookies import. Либо использовать официальный Remote MCP Server (`https://mcp.figma.com/mcp`), который авторизуется через OAuth и не требует локального браузера. |

### 3.2 Команда `open` macOS недоступна на Linux

| Параметр | Значение |
|----------|----------|
| **Суть проблемы** | MCP-сервер вызывает `open URL` для macOS. На Linux нет эквивалента с GUI-браузером без display server. |
| **Подтверждение** | На VM `xdg-open` вернёт ошибку без запущенного X-сервера. |
| **Решение** | `xdg-open` с Xvfb display (export DISPLAY=:99) + headed Chromium. Альтернатива: подменить open-команду на скрипт, открывающий URL через Playwright. |

```bash
# Запуск виртуального дисплея
Xvfb :99 -screen 0 1920x1080x24 &
export DISPLAY=:99

# Теперь xdg-open и chromium будут работать
xdg-open "https://mcp.figma.com/..."
```

### 3.3 HTTPS mixed-content блокирует ws://

| Параметр | Значение |
|----------|----------|
| **Суть проблемы** | Figma-плагин (`cursor-talk-to-figma`) подключается к `ws://localhost:3055`. При пробросе через Cloudflare страница Figma загружается по HTTPS — браузер блокирует небезопасный WebSocket (`ws://`) из безопасного контекста. |
| **Подтверждение** | В консоли Figma: `Mixed Content: The page was loaded over HTTPS but attempted to connect to ws://...`. |
| **Решение** | Использовать `wss://` (TLS WebSocket). Cloudflare tunnel автоматически даёт wss:// endpoint. Патч wsUrl в плагине на `wss://tunnel-domain.trycloudflare.com`. |

### 3.4 Cloudflare quick tunnel нестабилен для WebSocket

| Параметр | Значение |
|----------|----------|
| **Суть проблемы** | Quick tunnel (`cloudflared tunnel --url`) генерирует временный домен. WebSocket-соединения рвутся при idle ~60 секунд. |
| **Подтверждение** | Плагин cursor-talk-to-figma отваливался каждые ~60s. Heartbeat (ping/25s) частично помог, но не полностью. |
| **Решение** | **Named tunnel** с фиксированным доменом и конфигурацией keepalive. Либо ngrok с WebSocket-поддержкой. |

```yaml
# ~/.cloudflared/config.yml — named tunnel
tunnel: figma-ws-bridge
credentials-file: /root/.cloudflared/xxx.json

ingress:
  - hostname: figma-ws.yourdomain.com
    service: ws://localhost:3055
    originRequest:
      noTLSVerify: false
      keepAliveTimeout: 90s
  - service: http_status:404
```

### 3.5 Latency через несколько прокси

| Параметр | Значение |
|----------|----------|
| **Суть проблемы** | Цепочка VM → Cloudflare edge → клиент → Figma добавляет 100-300ms на каждый round-trip. При polling captureId 10 раз это 1-3 секунды дополнительно. При WebSocket-командах — заметные задержки. |
| **Подтверждение** | Наблюдали таймауты при polling. |
| **Решение** | Минимизировать количество hop-ов. Tailscale (direct mesh) или SSH reverse tunnel дают меньшую задержку, чем Cloudflare relay. |

### 3.6 Plugin localhost-only manifest

| Параметр | Значение |
|----------|----------|
| **Суть проблемы** | manifest.json плагина cursor-talk-to-figma содержит `"networkAccess": {"allowedDomains": ["localhost"]}`. Подключение к внешним доменам блокируется Figma sandbox. |
| **Подтверждение** | После патча на `"allowedDomains": ["*"]` — плагин смог подключиться к Cloudflare tunnel. Без патча — ошибка сети. |
| **Решение** | Форк плагина с `allowedDomains: ["*"]` или указанием конкретного домена туннеля. Установка через dev-mode в Figma. |

```json
{
  "networkAccess": {
    "allowedDomains": ["*"],
    "reasoning": "Connecting to remote WebSocket bridge"
  }
}
```

### 3.7 Headless detection Figma

| Параметр | Значение |
|----------|----------|
| **Суть проблемы** | Figma использует canvas fingerprinting и проверки navigator properties для детекции headless-браузеров. |
| **Подтверждение** | При Playwright headless — подозрительное поведение: сессия могла быть ограничена. Canvas-based UI Figma не отвечал на программные клики (`page.click()` не попадал в canvas-элементы). |
| **Решение** | Использовать **headed** режим (Xvfb) + `puppeteer-extra-plugin-stealth` или аналог для Playwright. Установить реалистичный user-agent, viewport, WebGL renderer. Но лучше — не автоматизировать UI Figma напрямую, а использовать MCP/API. |

Источники:
- [Cloudflare Tunnel WebSocket FAQ](https://developers.cloudflare.com/cloudflare-one/faq/cloudflare-tunnels-faq/)
- [WebSocket support in Cloudflare](https://developers.cloudflare.com/network/websockets/)
- [Headless Browser Detection Methods (Latenode)](https://latenode.com/blog/web-automation-scraping/avoiding-bot-detection/how-headless-browser-detection-works-and-how-to-bypass-it)
- [cursor-talk-to-figma-mcp (GitHub)](https://github.com/grab/cursor-talk-to-figma-mcp)
- [Figma Remote MCP Server Setup](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)

---

## 4. Сравнение альтернативных стеков

### 4.1 Туннели для WebSocket-моста

| Решение | WebSocket | Стабильность | Latency | Настройка | Стоимость | Подходит для Figma WS |
|---------|-----------|-------------|---------|-----------|-----------|----------------------|
| **Cloudflare named tunnel** | wss:// (авто TLS) | Высокая (keepalive конфиг) | ~50-100ms (edge) | Средняя (домен + конфиг) | Бесплатно | Да, с патчем плагина |
| **Cloudflare quick tunnel** | wss:// | Низкая (idle disconnect) | ~50-100ms | Минимальная (1 команда) | Бесплатно | Нет (рвёт соединение) |
| **ngrok** | wss:// (авто) | Высокая | ~80-150ms | Минимальная | Free: 1 tunnel; Pro: $20/мес | Да, с auth token |
| **Tailscale (Funnel)** | wss:// через serve | Очень высокая (mesh direct) | ~20-50ms (direct) | Средняя (установка агента) | Бесплатно (до 100 устройств) | Да, лучший вариант |
| **SSH reverse tunnel** | Нативный TCP | Максимальная | Минимальная (direct) | Простая (1 команда) | Бесплатно | Да, если есть промежуточный сервер |

### 4.2 Доступ к GUI браузеру на VM

| Решение | Механизм | Интерактивность | Latency | Автоматизация |
|---------|----------|----------------|---------|---------------|
| **Xvfb + x11vnc + noVNC** | VNC через WebSocket в браузере | Полная (VNC viewer) | 100-300ms (видео) | Средняя |
| **Chrome DevTools Protocol (CDP)** | Программный контроль по JSON-RPC | Нет GUI (только API) | <50ms | Высокая |
| **CDP + SSH tunnel** | CDP remote-debugging-port через SSH | Программная + DevTools UI | <50ms | Высокая |
| **RDP (xrdp)** | Remote Desktop Protocol | Полная | 50-150ms | Низкая |
| **Playwright headed + Xvfb** | Браузер на виртуальном дисплее | Через VNC | <10ms (локальная) | Максимальная |

### 4.3 Целевые стеки для Figma-задач

| Задача | Рекомендуемый стек | Почему |
|--------|-------------------|--------|
| **Read Figma data** | Figma REST API + PAT (framelink MCP) | Работает из любой среды, не требует браузер |
| **Write в Figma (создать слои)** | Официальный Remote MCP Server | `claude mcp add --transport http figma https://mcp.figma.com/mcp` — OAuth, без браузера |
| **Figma + cursor-talk-to-figma** | Tailscale + named tunnel + patched plugin | Стабильный WS, low latency |
| **Capture live UI → Figma** | Xvfb + headed Chrome + cookies + VNC | Нужен визуальный браузер для capture.js |

### 4.4 Детальное сравнение: ngrok vs Cloudflare для WebSocket

| Критерий | ngrok | Cloudflare Tunnel |
|----------|-------|-------------------|
| **Протоколы** | HTTP, HTTPS, TCP, WebSocket | HTTP, HTTPS, TCP, UDP, WebSocket |
| **Bandwidth** | Ограничен по тарифу | Безлимитный (бесплатно) |
| **Auth** | Dashboard token | Zero Trust / Service Token |
| **UDP** | Не поддерживает | Поддерживает |
| **Скорость старта** | 1 команда | 1 команда (quick) / конфиг (named) |
| **Inspect requests** | Встроенный UI (localhost:4040) | Нет |
| **WebSocket keepalive** | Нативный | Требует конфигурации ingress |
| **Custom domain (бесплатно)** | Нет (платный) | Да |

Источники:
- [ngrok vs Cloudflare Tunnel Speed Test 2025 (LocalCan)](https://www.localcan.com/blog/ngrok-vs-cloudflare-tunnel-vs-localcan-speed-test-2025)
- [Cloudflare Tunnel vs ngrok vs Tailscale (DEV Community)](https://dev.to/mechcloud_academy/cloudflare-tunnel-vs-ngrok-vs-tailscale-choosing-the-right-secure-tunneling-solution-4inm)
- [Tailscale Serve Documentation](https://tailscale.com/kb/1242/tailscale-serve)
- [Tailscale Funnel](https://tailscale.com/blog/introducing-tailscale-funnel)
- [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)
- [SSH reverse tunneling (Pinggy)](https://pinggy.io/blog/ssh_reverse_tunnelling/)
- [noVNC + websockify для Docker](https://dev.to/danielcristho/running-firefox-in-docker-yes-with-a-gui-and-novnc-5fk)

---

## 5. Best Practices: Figma-задачи с удалённой VM (на сегодня)

### Tier 1: Рекомендуемый подход — Официальный Remote MCP Server

Figma теперь предлагает официальный Remote MCP Server, который решает большинство проблем:

```bash
# Установка для Claude Code (один раз)
claude mcp add --transport http figma https://mcp.figma.com/mcp

# Для глобальной установки
claude mcp add --transport http --scope user figma https://mcp.figma.com/mcp
```

**Преимущества:**
- Не требует локального браузера
- OAuth авторизация (без cookies/PAT)
- Работает на любой ОС, включая headless Linux VM
- Поддерживает чтение и запись (generate_figma_design)
- Официально поддерживается Figma

**Ограничения:**
- Capture live UI (capture.js) всё ещё требует браузер на стороне клиента
- Не все инструменты cursor-talk-to-figma доступны

### Tier 2: Для задач с capture.js и live UI

```bash
# 1. Виртуальный дисплей
sudo apt install -y xvfb chromium-browser x11vnc novnc websockify
Xvfb :99 -screen 0 1920x1080x24 &
export DISPLAY=:99

# 2. Headless Chrome с сохранённой сессией Figma
chromium-browser \
  --user-data-dir=/home/user/.figma-chrome \
  --no-first-run \
  --disable-gpu \
  "https://www.figma.com" &

# 3. VNC для отладки (опционально)
x11vnc -display :99 -forever -nopw &
websockify --web=/usr/share/novnc 6080 localhost:5900 &
# Доступ: http://vm-ip:6080/vnc.html

# 4. Подмена open-команды
echo '#!/bin/bash
DISPLAY=:99 chromium-browser "$1" &' > /usr/local/bin/open
chmod +x /usr/local/bin/open
```

### Tier 3: Для cursor-talk-to-figma (write через WebSocket)

```bash
# 1. Tailscale на VM и на macOS (где открыт Figma)
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up

# 2. На VM: запуск WebSocket bridge
cd cursor-talk-to-figma-mcp
bun socket  # слушает на 0.0.0.0:3055

# 3. Tailscale Serve (expose WS через wss://)
tailscale serve --bg 3055

# 4. В Figma plugin (patched manifest):
# wsUrl = "wss://vm-hostname.tail-scale.ts.net:3055"
```

### Tier 4: Для read-only задач — REST API

```bash
# framelink MCP — только чтение
claude mcp add framelink -- npx -y @anthropic-ai/framelink-figma-mcp --pat=$FIGMA_PAT

# Или напрямую через API
curl -H "X-Figma-Token: $FIGMA_PAT" \
  "https://api.figma.com/v1/files/FILE_KEY/nodes?ids=NODE_ID"
```

### Чек-лист перед началом работы

- [ ] Определить тип задачи: read / write / capture
- [ ] Для write: проверить доступность официального Remote MCP (`https://mcp.figma.com/mcp`)
- [ ] Для capture: настроить Xvfb + headed Chrome + cookies
- [ ] Для cursor-talk-to-figma: Tailscale или named Cloudflare tunnel + patched plugin
- [ ] Для read-only: framelink MCP + PAT достаточно
- [ ] Тестировать стабильность WebSocket: `websocat wss://your-tunnel/` — держать 5 минут

### Антипаттерны (что НЕ делать)

| Антипаттерн | Почему плохо | Что делать вместо |
|-------------|-------------|-------------------|
| Cloudflare quick tunnel для WebSocket | Рвёт соединение при idle | Named tunnel или Tailscale |
| Headless Playwright для Figma UI | Canvas не кликается, anti-bot | Headed + Xvfb |
| Прямой `ws://` через HTTPS-страницу | Mixed content блокировка | Только `wss://` |
| PAT для создания узлов (POST) | API не поддерживает создание | Remote MCP Server |
| `page.click(x, y)` на Figma canvas | Canvas-based, координаты ненадёжны | Plugin API через WebSocket |

---

## Источники

- [html.to.design MCP Documentation](https://html.to.design/docs/mcp-tab/)
- [From Claude to Figma via MCP (Blog)](https://html.to.design/blog/from-claude-to-figma-via-mcp/)
- [Figma Remote MCP Server Setup (Official)](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)
- [Figma MCP Server Guide (GitHub)](https://github.com/figma/mcp-server-guide)
- [cursor-talk-to-figma-mcp (Grab/GitHub)](https://github.com/grab/cursor-talk-to-figma-mcp)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/tunnel/)
- [Cloudflare WebSocket Support](https://developers.cloudflare.com/network/websockets/)
- [Cloudflare Quick Tunnels Blog](https://blog.cloudflare.com/quick-tunnels-anytime-anywhere/)
- [ngrok vs Cloudflare Tunnel Speed Test 2025](https://www.localcan.com/blog/ngrok-vs-cloudflare-tunnel-vs-localcan-speed-test-2025)
- [Cloudflare Tunnel vs ngrok vs Tailscale (DEV Community)](https://dev.to/mechcloud_academy/cloudflare-tunnel-vs-ngrok-vs-tailscale-choosing-the-right-secure-tunneling-solution-4inm)
- [Tailscale Serve Command](https://tailscale.com/kb/1242/tailscale-serve)
- [Tailscale Funnel](https://tailscale.com/blog/introducing-tailscale-funnel)
- [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)
- [SSH Reverse Tunneling (Pinggy)](https://pinggy.io/blog/ssh_reverse_tunnelling/)
- [wstunnel (GitHub)](https://github.com/erebe/wstunnel)
- [Headless Browser Detection (Latenode)](https://latenode.com/blog/web-automation-scraping/avoiding-bot-detection/how-headless-browser-detection-works-and-how-to-bypass-it)
- [noVNC + Docker (DEV Community)](https://dev.to/danielcristho/running-firefox-in-docker-yes-with-a-gui-and-novnc-5fk)
- [Awesome Tunneling (GitHub)](https://github.com/anderspitman/awesome-tunneling)
