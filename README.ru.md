# Claude Code на VPS + управление через Telegram

**🌐 [English](README.md) · Русский**

> Личный AI-ассистент с доступом к твоему серверу. Пишешь боту в Telegram — Claude Code заходит на VPS, читает логи, правит код, перезапускает сервисы.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Tested: Aeza Helsinki](https://img.shields.io/badge/tested-Aeza%20Helsinki-blue)
![Ubuntu: 24.04](https://img.shields.io/badge/Ubuntu-24.04-orange)
[![Telegram](https://img.shields.io/badge/Telegram-%40NeiroLeto-26A5E4?logo=telegram&logoColor=white)](https://t.me/NeiroLeto)

Пошаговая инструкция как поставить Claude Code CLI на VPS (Aeza/Hetzner/DigitalOcean) и управлять им через Telegram-бота. Покрывает все подводные камни, на которые наступаешь на практике: блокировка Cloudflare для OAuth с datacenter IP, баги installer'а EdgeLab, истечение токена, autocompact-петля стоимостью $15 за 2 минуты, npm-перекрытие бинаря, orphan state-bug.

**Дата:** апрель 2026 (обновлено май 2026 — pre-flight refresh, `CC_SESSION_MAX_MB` против autocompact-петли, `runuser` вместо `su -`, расширенная диагностика на 4 проверки, `allowlist_group_ids` для групп)
**Протестировано:** Aeza Helsinki, Ubuntu 24.04, VPS с 2 CPU / 2 GB RAM
**Результат:** личный AI-ассистент в Telegram с доступом к серверу

## Содержание

- [Зачем это нужно](#зачем-это-нужно)
- [Два способа авторизации: что выбрать](#два-способа-авторизации-что-выбрать)
- [Предупреждения перед стартом](#предупреждения-перед-стартом)
- [Шаг 1: Подготовка VPS](#шаг-1-подготовка-vps)
- [Шаг 2: Запуск EdgeLab installer](#шаг-2-запуск-edgelab-installer)
- [Проблема А: Claude Code не установился](#проблема-а-claude-code-не-установился-на-шаге-4)
- [Шаг 2.5: Полный доступ для Claude Code](#шаг-25-полный-доступ-для-claude-code-)
- [Шаг 3: Настройка Telegram Gateway](#шаг-3-настройка-telegram-gateway)
- [Шаг 4: Создание systemd сервиса](#шаг-4-создание-systemd-сервиса-вручную)
- [Шаг 5: Подготовка директорий](#шаг-5-подготовка-директорий)
- [Шаг 6: Авторизация (обход Cloudflare)](#шаг-6-авторизация-обход-блокировки-cloudflare)
- [Шаг 7: Запуск сервиса](#шаг-7-запуск-сервиса)
- [Шаг 8: Тест](#шаг-8-тест)
- [Обслуживание](#обслуживание)
  - [Автообновление токена + pre-flight refresh](#автообновление-токена-рекомендуется)
  - [Диагностика когда бот молчит](#диагностика-бот-в-telegram-молчит--claude-exit-1)
  - [Очистка сессии (`/reset force`)](#очистка-сессии-только-через-reset-force-не-rm-jsonl)
  - [Мониторинг — алерт когда бот замолчит](#мониторинг--алерт-когда-бот-замолчит)
- [Опционально: двусторонняя синхронизация памяти](#опционально-двусторонняя-синхронизация-базы-знаний)

> ⚠️ **Дисклеймер.** Гайд про использование собственного аккаунта Claude Pro/API с собственного VPS — это легитимный сценарий в рамках Anthropic ToS. Описанные обходы касаются исключительно технических ограничений Cloudflare для datacenter ASN на OAuth-эндпоинте, не нарушают платежные модели или лимиты.

---

## Зачем это нужно

**Для кого:** есть VPS на Linux, Mac который включается хотя бы раз в несколько часов (нужен для обновления credentials — `accessToken` живёт ~8 часов, hourly LaunchAgent + pre-flight refresh держат токен на VPS свежим автоматически), базовое знание терминала.

**Зачем это нужно:**
- Пишешь боту «проверь логи дайджеста» — он заходит на сервер и отвечает
- Пишешь «перезапусти бота» — перезапускает
- Пишешь «что сломалось» — читает логи, анализирует, объясняет
- Пишешь «исправь вот эту ошибку» — открывает файл на сервере и правит, не просто советует
- VPS всегда онлайн — бот доступен даже когда Mac спит (при условии что токен обновился до отключения)
- Работал дома на MacBook, уехал — продолжаешь с телефона: база знаний и контекст о проектах можно настроить синхронизацию **автоматически каждые 2 часа в обе стороны** — это опциональный раздел в конце гайда

**Где ломается официальный гайд от EdgeLab:**
- Installer EdgeLab падает молча на шаге установки Claude Code — не говорит почему
- `claude auth login` возвращает 403 без объяснений — Cloudflare блокирует OAuth с IP дата-центров
- OAuth `accessToken` истекает каждые ~8 часов, бот перестаёт отвечать
- Не объясняется выбор способа авторизации: официальный API ключ (платный) или синхронизация токена с Mac (бесплатно в рамках Pro) — разница в стоимости и зависимостях принципиальная

**Что решает этот гайд:**
- Разбирает каждое место где ломается и как обойти
- Описывает оба способа авторизации: через Mac Keychain (бесплатно) и через API ключ (платно, но без зависимости от Mac)
- Настраивает автообновление токена чтобы бот не падал

---

## Два способа авторизации: что выбрать

Прежде чем идти дальше — важный выбор. Есть два подхода, и они принципиально отличаются по стоимости и сложности:

| | **LaunchAgent + Keychain** | **Anthropic API ключ** |
|---|---|---|
| Стоимость | Входит в Claude Pro ($20/мес) | Дополнительно по токенам (+$5–25/мес) |
| Нужен Mac | Да (для автообновления токена) | Нет |
| Сложность | Средняя (этот гайд) | Простая |
| Зависимость | Mac должен быть включён и в сети | Не зависит ни от чего |

**Почему нельзя просто авторизоваться на VPS через `claude auth login`?**

Мы проверяли это на практике. Команда запускается, генерирует URL — ты авторизуешься в браузере, получаешь код. Но когда VPS пытается обменять этот код на токены через `https://claude.ai/oauth/token` — получает **403**. Cloudflare блокирует все запросы к OAuth-эндпоинту с IP дата-центров (Aeza, Hetzner, DigitalOcean, AWS и др.). Это не персональный бан конкретного IP — это ограничение для всего диапазона датацентровых ASN.

```bash
# Проверка: с VPS
curl -X POST https://claude.ai/oauth/token
# → 403 Forbidden
```

Даже если доставить код на VPS через SSH-туннель — токены не получить. OAuth endpoint возвращает 403 на запросы с IP дата-центров.

**Итог:** Anthropic намеренно разрешает OAuth только с residential IP (домашний интернет, мобильный). Именно поэтому Mac нужен не для «первой авторизации», а для постоянного обслуживания токена.

---

### Вариант А: LaunchAgent + Keychain (описан в этом гайде)

Mac берёт свежий токен из Keychain и копирует на VPS. `accessToken` живёт ~8 часов — скрипт обновляет раз в час, а pre-flight refresh форсирует новый токен если в Keychain уже что-то близкое к истечению. Бот не падает.

**Плюсы:** бесплатно в рамках Claude Pro
**Минусы:** Mac должен быть в сети хотя бы раз в ~8 часов (на практике — раз в день, потому что pre-flight refresh каждый час всё равно сохранит токен живым). Если Mac в полном offline дольше ~8 часов после последнего обновления — `accessToken` на VPS истечёт, бот замолчит до возвращения Mac в сеть.

### Вариант Б: Anthropic API ключ

Альтернатива без зависимости от Mac. Один раз прописываешь ключ в systemd-сервис — и он не протухает никогда.

**Плюсы:** полная автономность  
**Минусы:** отдельная оплата сверх Claude Pro. Стоимость Claude Sonnet 4.6:

| Использование | Токенов/месяц | Доп. стоимость |
|---|---|---|
| Лёгкое (10–20 сообщ/день) | ~3M | ~$6–9/мес |
| Среднее (50 сообщ/день) | ~8M | ~$20–25/мес |
| Агент с файлами | ~20M+ | ~$50+/мес |

> ⚠️ Claude Code — агент с инструментами (чтение файлов, bash, правка кода). Каждый «ответ» внутри содержит 3–5 вызовов модели. Простое «что сломалось?» может стоить 5–10k токенов.

**Настройка API ключа** (вместо OAuth — если выбрал этот путь):

```bash
# Получи ключ: console.anthropic.com → API Keys → Create Key
# Добавь в сервис:
systemctl edit claude-gateway --force
```

```ini
[Service]
Environment=ANTHROPIC_API_KEY=sk-ant-api03-...
```

```bash
systemctl daemon-reload && systemctl restart claude-gateway
```

---

**Этот гайд описывает Вариант А** — LaunchAgent + Keychain. Если Mac у тебя почти всегда включён и в сети — это оптимальный выбор: платить дополнительно не нужно.

---

## Предупреждения перед стартом

> ⚠️ **Авторизация на VPS не работает стандартным способом**  
> Cloudflare блокирует OAuth-обмен токенов с IP дата-центров (Aeza, Hetzner, DigitalOcean и др.).  
> Команда `claude auth login` упадёт с ошибкой 403 при попытке обменять код на токены.  
> **Решение:** перенос credentials с авторизованного Mac/ПК (описано в Шаге 6).

> ⚠️ **UFW разрывает SSH на шаге установки**  
> EdgeLab installer сбрасывает правила UFW — SSH переподключается автоматически, это нормально.

---

## Шаг 1: Подготовка VPS

**Добавь SSH-ключ с Mac на VPS** (если ещё не сделано — без этого автообновление токена и синхронизация памяти не заработают):

```bash
# На Mac:
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@IP_АДРЕС
# Если ключа нет: ssh-keygen -t ed25519 -C "mac" — и затем ssh-copy-id
```

> ⚠️ **Если SSH на VPS работает на нестандартном порту** (security hardening — рекомендуется):
> добавь алиас в `~/.ssh/config`, чтобы дальше в гайде команды `ssh root@IP_АДРЕС` работали без правок:
> ```
> Host vps
>     HostName IP_АДРЕС
>     Port 2222
>     User root
>     IdentityFile ~/.ssh/id_ed25519
> ```
> После этого `ssh vps` эквивалентно `ssh -p 2222 -i ~/.ssh/id_ed25519 root@IP_АДРЕС`. В bash-скриптах гайда (`update-vps-credentials.sh`, `sync-memory-to-vps.sh`) удобнее задать переменную `SSH_PORT=2222` в начале и прокидывать её во все `ssh -p $SSH_PORT ...` — так скрипт остаётся переносимым.

```bash
# Подключаемся
ssh root@IP_АДРЕС

# Обновляемся
apt update && apt upgrade -y

# Нужные утилиты
apt install -y tmux curl git
```

---

## Шаг 2: Запуск EdgeLab installer

```bash
curl -fsSL https://guides.edgelab.su/scripts/setup.sh | bash
```

Installer установит: Node.js 22, Python 3.12, Claude Code CLI, jarvis-telegram-gateway.

**Что происходит в процессе:**

- Шаги 1–7: устанавливаются зависимости
- **Шаг 4 может зависнуть или упасть** — баг (см. ниже, Проблема А)
- **Шаг 8: UFW сбрасывает правила → SSH обрывается** — это нормально, переподключайся

После обрыва SSH переподключись и проверь:

```bash
systemctl status ssh  # должен быть active

# Убедись что пользователь edgelab создан — без него все следующие шаги сломаются:
id edgelab
# Должно вывести: uid=1000(edgelab) ...
# Если "no such user" — installer упал раньше, создай вручную:
# useradd -m -s /bin/bash edgelab
```

**Шаг 9 (systemd-сервис) installer запустить не успевает** — создадим вручную в Шаге 4.

---

## Проблема А: Claude Code не установился на шаге 4

**Симптом:** `claude: command not found` после установки.

**Причина:** EdgeLab запускает installer Anthropic через `/bin/sh`, но там bash-синтаксис — падает молча.

**Решение — установить Claude Code вручную:**

```bash
# Переключаемся на пользователя edgelab
su - edgelab

# Устанавливаем npm prefix (без этого — ошибка EACCES)
npm config set prefix ~/.local

# Устанавливаем Claude Code
npm install -g @anthropic-ai/claude-code

# Добавляем в PATH
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Проверяем
claude --version
# Должно вывести: claude 2.x.x

exit  # возвращаемся в root
```

---

## Шаг 2.5: Полный доступ для Claude Code ⚠️

> ⚠️ **Без этого Claude Code не сможет работать с системными файлами на VPS**  
> По умолчанию пользователь `edgelab` не имеет прав на установку пакетов, управление сервисами и редактирование файлов вне своей домашней директории. Claude Code будет падать с `Permission denied` в половине задач.

**Решение — дать edgelab полный sudo без пароля:**

```bash
echo "edgelab ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```

**Проверка:**

```bash
runuser -u edgelab -- bash -c 'sudo ls /root'
# Должен показать содержимое /root без запроса пароля
```

> 💡 **Почему `runuser`, а не `su - edgelab -s /bin/bash -c '...'`?**
> `runuser` корректно меняет `$HOME` на `/home/edgelab`, что критично для команд работающих с credentials (`claude` ищет `.credentials.json` в `$HOME/.claude/`). `su -` тоже меняет HOME, но требует валидной shell для `edgelab`, а `runuser` дешевле и не зависит от PAM. На современных дистрибутивах (Ubuntu 22.04+) `runuser` — рекомендуемый способ запуска команд от другого пользователя из root-скриптов.

> Это нужно сделать **один раз** сразу после создания пользователя edgelab. Если пропустить — Claude Code не сможет: редактировать конфиги в `/etc/`, управлять systemd сервисами, устанавливать пакеты через apt, читать логи в `/var/log/`.

---

## Шаг 3: Настройка Telegram Gateway

Бот уже установлен в `/home/edgelab/claude-gateway/`. Настраиваем:

```bash
# Создаём/редактируем конфиг
cat > /home/edgelab/claude-gateway/config.json << 'EOF'
{
  "telegram_bot_token": "ТВОЙ_ТОКЕН_БОТА",
  "allowlist_user_ids": [ТВОЙ_TELEGRAM_ID],
  "allowlist_group_ids": [],
  "model": "sonnet",
  "timeout": 300,
  "streaming_mode": "partial",
  "workspace": "/home/edgelab/.claude/"
}
EOF

chown edgelab:edgelab /home/edgelab/claude-gateway/config.json
```

**Где взять Telegram ID:** напиши @userinfobot — он ответит твой ID.
**Бот-токен:** получи у @BotFather командой `/newbot`.

> 💡 **Зачем `allowlist_group_ids`?**
> Поле `allowlist_user_ids` разрешает писать боту только тебе в личке. Если хочешь использовать бота в групповом чате (например, помощник в семейном чате или рабочей группе) — добавь chat_id группы сюда:
> ```json
> "allowlist_group_ids": [-1001234567890]
> ```
> chat_id группы можно получить через `@userinfobot`, добавив его временно в нужную группу и написав `/id`. У групповых чатов id всегда отрицательный (для супергрупп — начинается с `-100`). Пустой массив `[]` = бот игнорирует все группы и работает только в личке (безопасный default).
>
> ⚠️ **Telegram privacy mode для групп**: чтобы бот видел *все* сообщения в группе, а не только команды (`/start`, упоминания) — в BotFather выключи Privacy Mode (`/setprivacy → Disable`). Изменение применяется только при следующем добавлении бота в группу — если бот уже там, удали и добавь заново.

---

## Шаг 4: Создание systemd сервиса (вручную)

Installer не успел создать сервис — делаем сами:

```bash
cat > /etc/systemd/system/claude-gateway.service << 'EOF'
[Unit]
Description=Claude AI Telegram Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=edgelab
Group=edgelab
WorkingDirectory=/home/edgelab/claude-gateway
ExecStart=/home/edgelab/claude-gateway/.venv/bin/python /home/edgelab/claude-gateway/gateway.py
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal
Environment=PYTHONUNBUFFERED=1
Environment=PATH=/home/edgelab/.local/bin:/usr/local/bin:/usr/bin:/bin
Environment=CC_SESSION_MAX_MB=3

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable claude-gateway
```

Пока не запускай — сначала нужна авторизация.

> ⚠️ **Что делает `CC_SESSION_MAX_MB=3` и зачем это критично**
>
> Claude Code держит всю историю сессии в `~/.claude/projects/<workspace>/<sid>.jsonl`. При достижении ~200k токенов контекста (примерно 3 МБ jsonl) запускается **autocompact** — модель регенерирует summary всей истории. Стоит это ~$3.75 за один autocompact. Если jsonl продолжает расти после autocompact (например, бот висит в долгом разговоре и не получает `/reset`), autocompact срабатывает повторно — наблюдали инцидент, когда 4 autocompact подряд за 2 минуты сожгли $15.
>
> `CC_SESSION_MAX_MB=3` — это hard cap в `gateway.py`. При превышении бот отвечает в TG «Контекст переполнен, /reset force» и **не дёргает claude вообще** — никакой autocompact-петли возникнуть не может. Цифра 3 МБ — компромисс: соответствует ~60-80% от autocompact threshold, чтобы успеть среагировать до того, как Claude начнёт компактить сам.
>
> Если в твоём форке gateway.py этой переменной нет — нужно либо обновить gateway.py до текущей версии, либо вручную добавить проверку размера jsonl перед вызовом claude:
> ```python
> import pathlib
> def _get_session_jsonl_size(sid: str) -> int:
>     # вернуть размер файла в байтах или 0
>     for p in pathlib.Path.home().joinpath('.claude/projects').rglob(f'{sid}.jsonl'):
>         return p.stat().st_size
>     return 0
>
> # в process_update, перед invoke_claude:
> max_mb = int(os.environ.get('CC_SESSION_MAX_MB', 0))
> if max_mb and _get_session_jsonl_size(sid) > max_mb * 1024 * 1024:
>     reply('Контекст переполнен, /reset force')
>     return
> ```
> Альтернатива (если редактировать код gateway не хочешь) — cron-скрипт, который каждые 5 минут проверяет размер активного jsonl и при превышении шлёт тебе в TG алерт «пора `/reset force`». Хуже, но работает.

---

## Шаг 5: Подготовка директорий

```bash
# Директория Claude Code
mkdir -p /home/edgelab/.claude
chown -R edgelab:edgelab /home/edgelab/.claude

# Директория для базы знаний (синхронизируется с Mac)
mkdir -p /home/edgelab/claude_memory
chown edgelab:edgelab /home/edgelab/claude_memory
```

---

## Шаг 6: Авторизация (обход блокировки Cloudflare)

> ⚠️ Это ключевой шаг. Стандартный `claude auth login` **не работает** с VPS-IP.

**Способ: скопировать credentials с уже авторизованного Mac.**

### На Mac (в терминале):

```bash
# Читаем credentials из Keychain
CREDS=$(security find-generic-password -s "Claude Code-credentials" -a "$USER" -w)

# Передаём на VPS
ssh root@IP_АДРЕС "
  mkdir -p /home/edgelab/.claude
  echo '$CREDS' > /home/edgelab/.claude/.credentials.json
  chown edgelab:edgelab /home/edgelab/.claude/.credentials.json
  chmod 600 /home/edgelab/.claude/.credentials.json
  systemctl restart claude-gateway 2>/dev/null || true
"
```

### Проверка на VPS:

```bash
runuser -u edgelab -- bash -c 'echo "скажи привет" | /home/edgelab/.local/bin/claude --print 2>&1'
# Должен ответить: Привет!
# Если 401 Invalid authentication credentials — credentials не скопировались, повтори шаг
```

> ⚠️ **Важно: указывай абсолютный путь `/home/edgelab/.local/bin/claude`, а не короткое `claude`**
>
> Если на VPS параллельно запущен другой агент (например, Hermes, n8n) и кто-то под root сделает `npm install -g @anthropic-ai/claude-code` — npm создаст симлинк `/usr/bin/claude`, который окажется в PATH **раньше** `/home/edgelab/.local/bin/claude`. Команда `claude` начнёт указывать на root-инсталляцию, которая не видит credentials `edgelab` ($HOME другой). В логе появится загадочное `Not logged in` хотя `.credentials.json` на месте.
>
> Правило: во всех скриптах, обёртках и делегаторах используй **абсолютный путь** `/home/edgelab/.local/bin/claude`. Если уже наступил на эти грабли — удали мусорную root-инсталляцию: `npm uninstall -g @anthropic-ai/claude-code && rm -f /usr/bin/claude`.

---

## Шаг 7: Запуск сервиса

```bash
systemctl start claude-gateway
systemctl status claude-gateway
# должен быть: active (running)
```

Логи:

```bash
journalctl -u claude-gateway -f
```

---

## Шаг 8: Тест

Напиши своему боту в Telegram: `привет`  
Должен ответить Claude.

---

## Обслуживание

### Автообновление токена (рекомендуется)

**Сколько живёт токен на практике.** В `.credentials.json` хранятся два токена:
- `accessToken` — живёт **~8 часов** от момента выпуска (это стандартный OAuth bearer-token Anthropic);
- `refreshToken` — живёт неделями/месяцами, используется для получения нового `accessToken`.

Claude Code SDK на Mac обновляет `accessToken` автоматически при работе: видит что текущий близок к истечению — дёргает refresh-endpoint, кладёт свежий в Keychain. **На VPS этот механизм не работает** (Cloudflare блокирует refresh-endpoint с datacenter ASN). Поэтому Mac играет роль «обновлятеля»: раз в час забирает свежий токен из Keychain и копирует на VPS.

> ⚠️ **Тонкость, которая ломает hourly sync**: если Mac давно (>8 часов) не использовал Claude Code, в Keychain лежит уже протухший `accessToken`. Скрипт обновления тупо возьмёт его и зальёт мёртвый токен на VPS. Бот замолчит до следующей твоей сессии Claude Code на Mac. **Решение — pre-flight refresh:** перед чтением Keychain проверяем `expiresAt`, и если осталось <30 минут — форсируем refresh локально через `claude --print` (это дешёвый запрос ~$0.001 на Haiku, который заставит SDK обновить Keychain). Скрипт ниже включает эту логику.

Чтобы не обновлять вручную — настрой LaunchAgent на Mac:

**Скрипт** `~/.claude/scripts/update-vps-credentials.sh`:

```bash
#!/bin/bash
LOG="$HOME/.claude/storage/vps-credentials-update.log"
VPS="root@IP_АДРЕС"
SSH_PORT="${SSH_PORT:-22}"           # на нашем VPS — 2222, см. Шаг 1
SSH_KEY="$HOME/.ssh/id_ed25519"
VPS_CREDS="/home/edgelab/.claude/.credentials.json"
CLAUDE_BIN="/opt/homebrew/bin/claude"  # путь на Mac (Apple Silicon Homebrew);
                                        # Intel Mac: /usr/local/bin/claude

log() { echo "$(date '+%Y-%m-%d %H:%M:%S') $1" >> "$LOG"; }

CREDS=$(security find-generic-password -s "Claude Code-credentials" -a "$USER" -w 2>/dev/null)
if [ -z "$CREDS" ]; then
    log "ERROR: credentials не найдены в Keychain"
    exit 1
fi

# Pre-flight refresh: если accessToken протух или истекает <30 мин —
# форсируем refresh через локальный claude (он сам обновит Keychain).
# Без этого hourly sync зальёт на VPS просроченный токен.
EXPIRES_MS=$(echo "$CREDS" | /usr/bin/python3 -c "
import json, sys
try: print(json.loads(sys.stdin.read())['claudeAiOauth']['expiresAt'])
except Exception: print(0)
" 2>/dev/null)
NOW_MS=$(( $(date +%s) * 1000 ))
THRESHOLD_MS=$(( 30 * 60 * 1000 ))
if [ "$EXPIRES_MS" -lt $(( NOW_MS + THRESHOLD_MS )) ]; then
    MINS_LEFT=$(( (EXPIRES_MS - NOW_MS) / 60000 ))
    log "Token истекает через ${MINS_LEFT} мин — форсирую refresh"
    echo "ping" | "$CLAUDE_BIN" --print --model haiku >/dev/null 2>&1
    CREDS=$(security find-generic-password -s "Claude Code-credentials" -a "$USER" -w 2>/dev/null)
    NEW_EXPIRES_MS=$(echo "$CREDS" | /usr/bin/python3 -c "
import json, sys
try: print(json.loads(sys.stdin.read())['claudeAiOauth']['expiresAt'])
except Exception: print(0)
" 2>/dev/null)
    if [ "$NEW_EXPIRES_MS" -le "$EXPIRES_MS" ]; then
        log "WARN: refresh не сработал. Заливаю текущий токен как есть."
    else
        NEW_MINS=$(( (NEW_EXPIRES_MS - NOW_MS) / 60000 ))
        log "Refresh OK: новый токен живёт ${NEW_MINS} мин"
    fi
fi

ssh -p "$SSH_PORT" -i "$SSH_KEY" -o ConnectTimeout=10 -o StrictHostKeyChecking=no "$VPS" \
    "echo '$CREDS' > $VPS_CREDS && chown edgelab:edgelab $VPS_CREDS && systemctl restart claude-gateway" 2>/dev/null

if [ $? -ne 0 ]; then
    log "ERROR: SSH не удался"
    exit 1
fi

log "OK: credentials обновлены, claude-gateway перезапущен"

# Ждём пока gateway поднимется
sleep 5

STATUS=$(ssh -p "$SSH_PORT" -i "$SSH_KEY" -o ConnectTimeout=10 -o StrictHostKeyChecking=no "$VPS" \
    "systemctl is-active claude-gateway" 2>/dev/null)

if [ "$STATUS" = "active" ]; then
    log "OK: claude-gateway активен"
else
    log "ERROR: claude-gateway не поднялся (статус: $STATUS)"
fi
```

> ⚠️ **Для нашего VPS** (security hardening — порт SSH перенесён на 2222) — экспортируй `SSH_PORT` перед запуском, либо положи константу прямо в скрипт:
> ```bash
> SSH_PORT="${SSH_PORT:-2222}"
> ```
> Если используешь `~/.ssh/config` алиас `Host vps` из Шага 1 — можно вместо переменных `SSH_PORT`/`SSH_KEY` использовать `VPS="vps"` и `ssh "$VPS" ...` без флагов.

**LaunchAgent** `~/Library/LaunchAgents/com.local.update-vps-credentials.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.local.update-vps-credentials</string>
    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>/Users/YOUR_USER/.claude/scripts/update-vps-credentials.sh</string>
    </array>
    <key>StartInterval</key>
    <integer>3600</integer>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

```bash
mkdir -p ~/.claude/scripts
chmod +x ~/.claude/scripts/update-vps-credentials.sh
launchctl load ~/Library/LaunchAgents/com.local.update-vps-credentials.plist
```

Запускается каждый час и при каждом старте Mac. Лог: `~/.claude/storage/vps-credentials-update.log`.

> ⚠️ `accessToken` живёт ~8 часов — VPS не может обновить его сам (Cloudflare блокирует refresh-endpoint с дата-центров). Интервал 1 час + pre-flight refresh из скрипта выше гарантируют, что на VPS всегда лежит токен с запасом минимум ~7 часов до истечения, даже если Mac много дней простаивал.

### Ручное обновление токена

Если бот сломался и нужно обновить прямо сейчас — проще всего запустить скрипт обновления вручную, он переиспользует pre-flight refresh:

```bash
bash ~/.claude/scripts/update-vps-credentials.sh
tail -5 ~/.claude/storage/vps-credentials-update.log
```

Если скрипта ещё нет — одноразовая команда:

```bash
# Сначала форсируем свежий токен на Mac (если давно не использовали claude):
echo ping | claude --print --model haiku >/dev/null

CREDS=$(security find-generic-password -s "Claude Code-credentials" -a "$USER" -w)
ssh root@IP_АДРЕС "echo '$CREDS' > /home/edgelab/.claude/.credentials.json && chown edgelab:edgelab /home/edgelab/.claude/.credentials.json && systemctl restart claude-gateway"
```

### Диагностика: бот в Telegram молчит / `claude exit 1`

Симптом неоднозначный — за ним стоят четыре типичные причины: протухший токен, не тот `claude` бинарь, повреждённые credentials, и упёршаяся в лимит сессия. Проходи проверки по порядку.

**Проверка 1 — токен на VPS протух?**

```bash
ssh root@IP_АДРЕС 'runuser -u edgelab -- python3 -c "
import json
from datetime import datetime, timezone
d = json.load(open(\"/home/edgelab/.claude/.credentials.json\"))
exp = datetime.fromtimestamp(d[\"claudeAiOauth\"][\"expiresAt\"]/1000, timezone.utc)
now = datetime.now(timezone.utc)
print(f\"expiresAt: {exp.isoformat()}\")
print(f\"осталось: {(exp-now).total_seconds()/60:+.0f} мин\")"'
```

Если «осталось: -42 мин» (отрицательное число) — токен протух, обнови скриптом выше.

Для сравнения — состояние Keychain на Mac:

```bash
security find-generic-password -s "Claude Code-credentials" -a "$USER" -w | /usr/bin/python3 -c "
import json, sys
from datetime import datetime, timezone
d = json.loads(sys.stdin.read())
exp = datetime.fromtimestamp(d['claudeAiOauth']['expiresAt']/1000, timezone.utc)
now = datetime.now(timezone.utc)
print(f'Mac Keychain expiresAt: {exp.isoformat()}, осталось: {(exp-now).total_seconds()/60:+.0f} мин')"
```

Если Mac свежий, а VPS старый — hourly sync не отработал (проверь `~/.claude/storage/vps-credentials-update.log`), запусти руками.

**Проверка 2 — какой `claude` бинарь подхватывается на VPS?**

```bash
ssh root@IP_АДРЕС 'which claude; ls -la /usr/bin/claude /usr/local/bin/claude 2>/dev/null; readlink -f /home/edgelab/.local/bin/claude'
```

Если в `/usr/bin/claude` есть симлинк, ведущий не в `/home/edgelab/.local/lib/...`, а куда-то ещё — это root-инсталляция перекрыла edgelab. Удали её:
```bash
ssh root@IP_АДРЕС 'npm uninstall -g @anthropic-ai/claude-code; rm -f /usr/bin/claude /usr/local/bin/claude'
```

**Проверка 3 — прямой запуск `claude` от edgelab (видим настоящую ошибку из stderr):**

```bash
ssh root@IP_АДРЕС "runuser -u edgelab -- bash -lc 'echo ping | /home/edgelab/.local/bin/claude --print 2>&1' | head -20"
```

Расшифровка частых ответов:
- `401 Invalid authentication credentials` → токен истёк, см. Проверку 1.
- `Not logged in` → credentials либо отсутствуют, либо `$HOME` указывает не туда (если запускал через `su -` без полного login shell — попробуй `runuser`).
- `[gateway error: claude exit 1]` в TG, а в журнале ровно `claude exit 1:` без текста → запусти Проверку 3, она покажет настоящий stderr.

**Проверка 4 — не разрослась ли сессия?**

```bash
ssh root@IP_АДРЕС 'ls -lhS /home/edgelab/.claude/projects/*/*.jsonl | head -5'
```

Если активный jsonl > 3 МБ — упёрлись в `CC_SESSION_MAX_MB`. Бот должен возвращать «Контекст переполнен, /reset force». Если возвращает что-то другое — версия gateway.py без hard cap, см. блок в Шаге 4.

### Команды управления

```bash
# Статус
ssh root@IP systemctl status claude-gateway

# Логи (последние 50 строк)
ssh root@IP journalctl -u claude-gateway -n 50

# Перезапуск
ssh root@IP systemctl restart claude-gateway
```

### Очистка сессии: только через `/reset force`, не `rm jsonl`

claude-gateway хранит для каждого чата **две** связанные сущности:
1. сам файл сессии `~/.claude/projects/-home-edgelab--claude/<UUID>.jsonl`;
2. парные state-файлы gateway `/home/edgelab/claude-gateway/state/sid-agent-<chat_id>.{txt,first}` (UUID активной сессии + маркер).

Если удалить **только** jsonl (например, чтобы «очистить контекст» руками) — state останется и при следующем сообщении gateway запустит `claude --resume <UUID>` на несуществующий файл. Claude вернёт exit=1, бот ответит `[gateway error: claude exit 1]` на каждый твой запрос. Это не лечится автоматически — только ручным удалением state.

**Правильный способ очистки контекста — команда `/reset force` боту в Telegram.** Gateway сам удалит и jsonl, и оба state-файла, и следующее сообщение создаст новую сессию.

Если по какой-то причине пришлось почистить jsonl руками — почисти и state:
```bash
ssh root@IP 'rm -f /home/edgelab/claude-gateway/state/sid-agent-123456789.{txt,first}'
# (123456789 — твой Telegram chat_id, замени на свой; узнать у @userinfobot)
```

### Мониторинг — алерт когда бот замолчит

В фоне полезно иметь автоматический алерт «бот сломан». Подойдёт один из двух подходов:

**Вариант 1 — system-check.sh на Mac.** Если у тебя уже запускается такой скрипт при старте сессии Claude Code (через SessionStart hook) или по cron — добавь блок проверки `expiresAt` на VPS:

```bash
# В system-check.sh
EXP_LEFT=$(ssh -o ConnectTimeout=5 root@IP_АДРЕС \
    'runuser -u edgelab -- python3 -c "
import json
from datetime import datetime, timezone
d = json.load(open(\"/home/edgelab/.claude/.credentials.json\"))
exp = datetime.fromtimestamp(d[\"claudeAiOauth\"][\"expiresAt\"]/1000, timezone.utc)
print(int((exp - datetime.now(timezone.utc)).total_seconds() / 60))
" 2>/dev/null')
if [ -n "$EXP_LEFT" ] && [ "$EXP_LEFT" -lt 30 ]; then
    ISSUES+=("🔑 VPS Claude token истекает через ${EXP_LEFT} мин — проверь sync")
fi
```

При проблеме `ISSUES` уходит в Telegram-алерт. Cooldown 24ч через flag-файл — чтобы не спамить.

**Вариант 2 — cron на самом VPS.** Раз в 15 минут проверяем что credentials свежие, шлём алерт если протухло >10 минут и hourly sync не отработал:

```bash
cat > /root/check-claude-token.sh << 'EOF'
#!/bin/bash
TG_TOKEN="..."; TG_CHAT="..."
EXP=$(runuser -u edgelab -- python3 -c "
import json, time
d = json.load(open('/home/edgelab/.claude/.credentials.json'))
print(int(d['claudeAiOauth']['expiresAt']/1000 - time.time()))
")
if [ "$EXP" -lt -600 ]; then
    FLAG=/tmp/claude-token-alert.flag
    if [ ! -f "$FLAG" ] || [ $(( $(date +%s) - $(stat -c %Y "$FLAG") )) -gt 86400 ]; then
        curl -s "https://api.telegram.org/bot${TG_TOKEN}/sendMessage" \
            -d "chat_id=${TG_CHAT}" \
            -d "text=⚠️ VPS Claude token протух $((-EXP / 60)) мин назад, hourly sync не работает"
        touch "$FLAG"
    fi
fi
EOF
chmod +x /root/check-claude-token.sh
(crontab -l 2>/dev/null; echo "*/15 * * * * /root/check-claude-token.sh") | crontab -
```

Вариант 1 предпочтительнее: проверка идёт с Mac, и если SSH к VPS лёг — тоже сразу узнаешь.

---

## Опционально: двусторонняя синхронизация базы знаний

По умолчанию Claude Code на VPS ничего не знает о тебе. Чтобы он знал контекст — кто ты, какие проекты, как с тобой работать — нужно настроить синхронизацию.

**Архитектура:** Mac ↔ VPS, каждые 2 часа автоматически.  
Правки в памяти с Mac попадают на VPS и наоборот — если редактировал контекст через Telegram-бота, изменения вернутся на Mac.

**Защита от утечки паролей:** скрипт перед отправкой автоматически сканирует все файлы памяти на признаки секретных данных (`password`, `token`, `api_key`, `sk-` и др.) и исключает подозрительные файлы из синхронизации с предупреждением в лог.

### Шаг 1: Скрипт двусторонней синхронизации на Mac

```bash
cat > ~/sync-memory-to-vps.sh << 'SCRIPT'
#!/bin/bash
VPS="root@IP_АДРЕС"
LOCAL_MEMORY="$HOME/.claude/projects/-Users-$(whoami)/memory/"
REMOTE_DIR="/home/edgelab/claude_memory/"
LOG="$HOME/.claude/storage/sync-memory.log"

log() { echo "$(date '+%Y-%m-%d %H:%M:%S') $1" | tee -a "$LOG"; }

ALWAYS_EXCLUDE=("credentials.md" "vps-credentials.md")

SENSITIVE_PATTERNS=(
    'password\s*[:=]' 'пароль\s*[:=]' 'passwd\s*[:=]' 'secret\s*[:=]'
    'api_key\s*[:=]' 'apikey\s*[:=]' 'access_token\s*[:=]' 'auth_token\s*[:=]'
    'Bearer [A-Za-z0-9_\-\.]{20,}' 'sk-[A-Za-z0-9]{20,}'
    'token.*[:=].*[A-Za-z0-9_\-]{30,}' '[0-9]{8,}:[A-Za-z0-9_\-]{30,}'
)

check_sensitive() {
    local dir="$1"; local found_files=()
    for f in "$dir"*.md; do
        [ -f "$f" ] || continue
        fname=$(basename "$f")
        skip=0
        for excl in "${ALWAYS_EXCLUDE[@]}"; do [ "$fname" = "$excl" ] && skip=1 && break; done
        [ $skip -eq 1 ] && continue
        for pattern in "${SENSITIVE_PATTERNS[@]}"; do
            if grep -qiE "$pattern" "$f" 2>/dev/null; then
                found_files+=("$fname")
                log "⚠️  СТОП: чувствительные данные в $fname (паттерн: $pattern) — исключён"
                break
            fi
        done
    done
    echo "${found_files[@]}"
}

log "=== Синхронизация памяти ==="
log "Проверка на чувствительные данные..."
SENSITIVE_FILES=($(check_sensitive "$LOCAL_MEMORY"))
[ ${#SENSITIVE_FILES[@]} -gt 0 ] && log "⚠️  Исключено файлов: ${#SENSITIVE_FILES[@]}"

EXCLUDE_ARGS=()
for f in "${ALWAYS_EXCLUDE[@]}" "${SENSITIVE_FILES[@]}"; do EXCLUDE_ARGS+=("--exclude=$f"); done

log "Mac → VPS..."
rsync -avz "${EXCLUDE_ARGS[@]}" -e "ssh -o StrictHostKeyChecking=no" \
    "$LOCAL_MEMORY" "$VPS:$REMOTE_DIR" >> "$LOG" 2>&1
[ $? -eq 0 ] && log "Mac → VPS: OK" || log "Mac → VPS: ОШИБКА"

log "VPS → Mac..."
rsync -avz "${EXCLUDE_ARGS[@]}" -e "ssh -o StrictHostKeyChecking=no" \
    "$VPS:$REMOTE_DIR" "$LOCAL_MEMORY" >> "$LOG" 2>&1
[ $? -eq 0 ] && log "VPS → Mac: OK" || log "VPS → Mac: ОШИБКА"

UPDATED_AT=$(date '+%Y-%m-%d %H:%M')
ALL_EXCLUDE="${ALWAYS_EXCLUDE[*]} ${SENSITIVE_FILES[*]}"
ssh -o StrictHostKeyChecking=no "$VPS" "
  SKIP_LIST='$ALL_EXCLUDE'
  { echo '# Контекст — база знаний владельца'; echo '# Обновлено: $UPDATED_AT'
    for f in /home/edgelab/claude_memory/*.md; do
      fname=\$(basename \$f); skip=0
      for excl in \$SKIP_LIST MEMORY.md; do [ \"\$fname\" = \"\$excl\" ] && skip=1 && break; done
      [ \$skip -eq 1 ] && continue; echo \"@\$f\"
    done
  } > /home/edgelab/.claude/CLAUDE.md
  chown edgelab:edgelab /home/edgelab/.claude/CLAUDE.md
" >> "$LOG" 2>&1

log "CLAUDE.md обновлён"; log "=== Готово ==="
SCRIPT
chmod +x ~/sync-memory-to-vps.sh
```

> ⚠️ Замени `IP_АДРЕС` на IP своего VPS.  
> ⚠️ `credentials.md` и `vps-credentials.md` исключены всегда.  
> ⚠️ Если добавишь файл с секретами под другим именем — скрипт автоматически его обнаружит и заблокирует. Проверь лог: `tail ~/.claude/storage/sync-memory.log`

### Шаг 2: LaunchAgent — каждые 2 часа

```bash
cat > ~/Library/LaunchAgents/com.local.sync-memory.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.local.sync-memory</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/bash</string>
    <string>/Users/YOUR_USER/sync-memory-to-vps.sh</string>
  </array>
  <key>StartInterval</key>
  <integer>7200</integer>
  <key>RunAtLoad</key>
  <true/>
</dict>
</plist>
EOF

launchctl load ~/Library/LaunchAgents/com.local.sync-memory.plist
```

Замени `YOUR_USER` на имя пользователя Mac (узнать: `whoami` в терминале). После загрузки синхронизация запустится сразу и затем каждые 2 часа.

### Как запустить синхронизацию вручную

Автоматическая синхронизация идёт по LaunchAgent каждые 2 часа. Если нужно прямо сейчас — напиши боту в Telegram:

```
Синхронизируй память
```

Claude Code на VPS запустит скрипт синхронизации сам. Это работает потому что Claude понимает команды на естественном языке и имеет доступ к bash.

Аналогично можно написать Mac-версии Claude Code:

```
Синхронизируй память с VPS
```

---

### Шаг 3 (опционально): Автохук при каждом запросе

Если хочешь чтобы синхронизация запускалась **автоматически при каждом сообщении боту** — можно добавить хук. По умолчанию это не нужно: LaunchAgent каждые 2 часа справляется, а ручная команда «Синхронизируй память» решает остальное.

Хук добавит ~2-5 секунд к каждому ответу бота (rsync по SSH). Включай только если нужна гарантия что память всегда актуальна.

```bash
cat > /home/edgelab/.claude/settings.json << 'EOF'
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "type": "command",
        "command": "rsync -az --exclude='credentials.md' --exclude='vps-credentials.md' -e 'ssh -o StrictHostKeyChecking=no -o ConnectTimeout=5' YOUR_MAC_USER@YOUR_MAC_IP:~/.claude/projects/-Users-YOUR_USER/memory/ /home/edgelab/claude_memory/ >> /home/edgelab/sync-memory.log 2>&1",
        "timeout": 30,
        "async": true
      }
    ]
  }
}
EOF
chown edgelab:edgelab /home/edgelab/.claude/settings.json
```

Замени `YOUR_MAC_USER`, `YOUR_MAC_IP`, `YOUR_USER` на свои значения. Mac должен быть доступен по SSH с VPS.

**Лог синхронизации на VPS:**

```bash
tail -f /home/edgelab/sync-memory.log
```

**Лог синхронизации Mac→VPS:**

```bash
tail -f ~/.claude/storage/sync-memory.log
```

---

## Что сделано иначе по сравнению с оригинальным гайдом EdgeLab

| Проблема в оригинале | Наше решение |
|---|---|
| Шаг 4 падает молча (sh vs bash) | Ручная установка через npm |
| Шаг 8 обрывает SSH без предупреждения | Переподключаемся и продолжаем |
| Шаг 9 не выполняется из-за UFW | Создаём systemd сервис вручную |
| `claude auth login` → 400 ошибка | Копируем credentials с Mac через Keychain |
| OAuth `accessToken` истекает каждые ~8 часов | LaunchAgent автообновляет каждый час + pre-flight refresh форсирует свежий токен на Mac перед заливом на VPS |
| edgelab не имеет прав на системные файлы | `NOPASSWD: ALL` в sudoers (Шаг 2.5) |
| VPS не знает контекст о проектах | Двусторонняя синхронизация памяти каждые 2ч |

---

## Архитектура и ограничения

**Что умеет Claude Code на VPS:**
- Читать и писать файлы на сервере
- Запускать bash-команды
- Редактировать код
- Управлять агентами и ботами

**Ограничения:**
- OAuth не работает напрямую с IP дата-центров — Cloudflare блокирует `claude.ai/oauth/token` с datacenter ASN
- `accessToken` истекает каждые ~8 часов — решается LaunchAgent + pre-flight refresh (раздел «Обслуживание»)
- Доступ — через allowlist по ID: `allowlist_user_ids` для личных чатов, `allowlist_group_ids` для групп (см. Шаг 3). Несколько ID — через запятую: `[ID1, ID2]`

---

## Лицензия

[MIT](LICENSE) — используй, форкай, адаптируй. Если гайд помог — звезда репозитория мотивирует обновлять его дальше.

## Обратная связь

Нашёл ошибку, протух workaround, появился новый подводный камень — открой [issue](../../issues) или PR. Особенно приветствуются:
- подтверждения работы на других VPS-провайдерах (Hetzner, DigitalOcean, Vultr, OVH);
- решения для других OS (Debian 12, Rocky/Alma, Arch);
- альтернативы EdgeLab installer'у;
- инсайты по работе с другими LLM-провайдерами через тот же gateway.

## Автор

[**@NeiroLeto**](https://t.me/NeiroLeto) — Telegram-канал про AI-автоматизации, Claude Code, агенты и боты. Разборы реальных кейсов: что я строю, что ломается, как чиню. Если этот гайд оказался полезен — подписывайся, там регулярно появляются такие же подробные разборы.
