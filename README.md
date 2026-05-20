# Claude Code on VPS + Telegram control

**🌐 English · [Русский](README.ru.md)**

> A personal AI assistant with access to your server. You message the bot on Telegram — Claude Code SSHes into the VPS, reads logs, edits code, restarts services.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Tested: Aeza Helsinki](https://img.shields.io/badge/tested-Aeza%20Helsinki-blue)
![Ubuntu: 24.04](https://img.shields.io/badge/Ubuntu-24.04-orange)
[![Telegram](https://img.shields.io/badge/Telegram-%40NeiroLeto-26A5E4?logo=telegram&logoColor=white)](https://t.me/NeiroLeto)

A step-by-step guide to installing the Claude Code CLI on a VPS (Aeza/Hetzner/DigitalOcean) and driving it from a Telegram bot. Covers every real-world gotcha: Cloudflare blocking OAuth from datacenter IPs, the EdgeLab installer's silent failures, token expiry, the autocompact loop that burned $15 in 2 minutes, npm shadowing the wrong binary, the orphan state-file bug.

**Date:** April 2026 (updated May 2026 — pre-flight refresh, `CC_SESSION_MAX_MB` against autocompact loops, `runuser` instead of `su -`, four-check diagnostics, `allowlist_group_ids` for group chats)
**Tested on:** Aeza Helsinki, Ubuntu 24.04, VPS with 2 CPU / 2 GB RAM
**Outcome:** a personal AI assistant in Telegram with full access to your server

## Table of contents

- [Why this is useful](#why-this-is-useful)
- [Two authentication paths: which to pick](#two-authentication-paths-which-to-pick)
- [Warnings before you start](#warnings-before-you-start)
- [Step 1: Prepare the VPS](#step-1-prepare-the-vps)
- [Step 2: Run the EdgeLab installer](#step-2-run-the-edgelab-installer)
- [Problem A: Claude Code didn't install](#problem-a-claude-code-didnt-install-on-step-4)
- [Step 2.5: Full access for Claude Code](#step-25-full-access-for-claude-code-)
- [Step 3: Configure the Telegram gateway](#step-3-configure-the-telegram-gateway)
- [Step 4: Create the systemd service](#step-4-create-the-systemd-service-manually)
- [Step 5: Prepare directories](#step-5-prepare-directories)
- [Step 6: Authorize (bypass Cloudflare)](#step-6-authorization-bypassing-the-cloudflare-block)
- [Step 7: Start the service](#step-7-start-the-service)
- [Step 8: Test](#step-8-test)
- [Maintenance](#maintenance)
  - [Auto token refresh + pre-flight refresh](#auto-token-refresh-recommended)
  - [Diagnostics when the bot goes silent](#diagnostics-bot-on-telegram-is-silent--claude-exit-1)
  - [Session cleanup (`/reset force`)](#session-cleanup-only-via-reset-force-not-rm-jsonl)
  - [Monitoring — get pinged when the bot dies](#monitoring--get-pinged-when-the-bot-dies)
- [Optional: bidirectional knowledge-base sync](#optional-bidirectional-knowledge-base-sync)

> ⚠️ **Disclaimer.** This guide is about using your own Claude Pro/API account from your own VPS — a legitimate use case under Anthropic's ToS. The workarounds described concern purely the technical Cloudflare restrictions on the OAuth endpoint for datacenter ASNs; they don't bypass billing or rate limits.

---

## Why this is useful

**Who this is for:** you have a Linux VPS, a Mac that comes online at least every few hours (needed for refreshing credentials — the `accessToken` lives ~8 hours, and the hourly LaunchAgent + pre-flight refresh keep the token on the VPS fresh automatically), and basic terminal skills.

**Why you'd want this:**
- Message the bot: "check the digest logs" — it SSHes in and replies
- "restart the bot" — it does
- "what broke?" — it reads logs, analyzes, explains
- "fix this error" — it opens the file on the server and edits, not just advises
- The VPS is always online — the bot is available even when your Mac is asleep (provided the token was refreshed before shutdown)
- Working from home on a MacBook, you leave — keep working from your phone: the knowledge base and project context can sync **automatically every 2 hours in both directions** — see the optional section at the end

**Where the official EdgeLab guide breaks down:**
- The EdgeLab installer silently fails on the Claude Code install step — doesn't say why
- `claude auth login` returns 403 with no explanation — Cloudflare blocks OAuth from datacenter IPs
- The OAuth `accessToken` expires every ~8 hours and the bot stops responding
- It doesn't explain the authorization choice: official API key (paid) vs token sync from Mac (free with Pro) — the trade-off in cost and dependencies is significant

**What this guide fixes:**
- Walks through every place that breaks and how to get around it
- Documents both authorization paths: Mac Keychain (free) and API key (paid, but Mac-independent)
- Sets up automatic token refresh so the bot doesn't die

---

## Two authentication paths: which to pick

Before going further — an important choice. Two approaches, fundamentally different in cost and complexity:

| | **LaunchAgent + Keychain** | **Anthropic API key** |
|---|---|---|
| Cost | Included in Claude Pro ($20/mo) | Additional per-token usage (+$5–25/mo) |
| Mac required | Yes (for token refresh) | No |
| Complexity | Medium (this guide) | Simple |
| Dependencies | Mac must be online | Independent |

**Why can't you just authorize on the VPS with `claude auth login`?**

We tested this. The command runs, generates a URL — you authorize in your browser, get a code. But when the VPS tries to exchange that code for tokens at `https://claude.ai/oauth/token` — it gets a **403**. Cloudflare blocks every request to that OAuth endpoint from datacenter IP ranges (Aeza, Hetzner, DigitalOcean, AWS, etc.). It's not a per-IP ban — it's a blanket restriction for all datacenter ASNs.

```bash
# Test from the VPS:
curl -X POST https://claude.ai/oauth/token
# → 403 Forbidden
```

Even if you tunnel the code over SSH to the VPS — the token exchange still fails. The OAuth endpoint returns 403 for any datacenter IP.

**Bottom line:** Anthropic deliberately restricts OAuth to residential IPs (home internet, mobile). That's why you need a Mac not for "first-time authorization" but for ongoing token maintenance.

---

### Option A: LaunchAgent + Keychain (this guide)

The Mac grabs the fresh token from Keychain and copies it to the VPS. The `accessToken` lives ~8 hours — the script refreshes hourly, and pre-flight refresh forces a new token if Keychain has something close to expiry. The bot stays alive.

**Pros:** free with Claude Pro
**Cons:** Mac must come online at least every ~8 hours (in practice, once a day works fine because pre-flight refresh every hour keeps the token alive). If the Mac is fully offline for more than ~8 hours after the last update, the `accessToken` on the VPS expires and the bot goes silent until the Mac is back online.

### Option B: Anthropic API key

A Mac-independent alternative. Set the key in the systemd service once — it never expires.

**Pros:** fully autonomous
**Cons:** separate billing on top of Claude Pro. Claude Sonnet 4.6 pricing:

| Usage | Tokens/month | Extra cost |
|---|---|---|
| Light (10–20 msgs/day) | ~3M | ~$6–9/mo |
| Medium (50 msgs/day) | ~8M | ~$20–25/mo |
| Agent with files | ~20M+ | ~$50+/mo |

> ⚠️ Claude Code is an agent with tools (file read, bash, code editing). Every "reply" internally makes 3–5 model calls. A simple "what broke?" can cost 5–10k tokens.

**Setting up the API key** (instead of OAuth — if you choose this path):

```bash
# Get the key: console.anthropic.com → API Keys → Create Key
# Add it to the service:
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

**This guide covers Option A** — LaunchAgent + Keychain. If your Mac is almost always on and online, this is the optimal choice: no extra billing needed.

---

## Warnings before you start

> ⚠️ **VPS authorization doesn't work the standard way**
> Cloudflare blocks the OAuth token exchange from datacenter IPs (Aeza, Hetzner, DigitalOcean and others).
> `claude auth login` will fail with a 403 when exchanging the code for tokens.
> **Solution:** transfer credentials from an already-authorized Mac/PC (Step 6).

> ⚠️ **UFW kills your SSH during install**
> The EdgeLab installer resets UFW rules — SSH disconnects, just reconnect. Normal.

---

## Step 1: Prepare the VPS

**Add an SSH key from Mac to the VPS** (if you haven't already — without this, automatic token refresh and memory sync won't work):

```bash
# On the Mac:
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@VPS_IP
# No key yet: ssh-keygen -t ed25519 -C "mac" — then ssh-copy-id
```

> ⚠️ **If SSH on your VPS runs on a non-standard port** (security hardening — recommended):
> add an alias in `~/.ssh/config` so the `ssh root@VPS_IP` commands later in this guide work unchanged:
> ```
> Host vps
>     HostName VPS_IP
>     Port 2222
>     User root
>     IdentityFile ~/.ssh/id_ed25519
> ```
> After this, `ssh vps` is equivalent to `ssh -p 2222 -i ~/.ssh/id_ed25519 root@VPS_IP`. In the bash scripts in this guide (`update-vps-credentials.sh`, `sync-memory-to-vps.sh`), it's cleaner to set a `SSH_PORT=2222` variable at the top and pass it as `ssh -p $SSH_PORT ...` everywhere — keeps the script portable.

```bash
# Connect
ssh root@VPS_IP

# Update
apt update && apt upgrade -y

# Required utilities
apt install -y tmux curl git
```

---

## Step 2: Run the EdgeLab installer

```bash
curl -fsSL https://guides.edgelab.su/scripts/setup.sh | bash
```

The installer installs: Node.js 22, Python 3.12, Claude Code CLI, jarvis-telegram-gateway.

**What happens during the run:**

- Steps 1–7: dependencies are installed
- **Step 4 may hang or fail** — a known bug (see Problem A below)
- **Step 8: UFW resets rules → SSH disconnects** — this is normal, reconnect

After SSH reconnects, verify:

```bash
systemctl status ssh  # should be active

# Make sure the edgelab user exists — without it, everything after this fails:
id edgelab
# Should print: uid=1000(edgelab) ...
# If "no such user" — installer crashed earlier, create manually:
# useradd -m -s /bin/bash edgelab
```

**Step 9 (the systemd service) won't get to run** — we'll create it manually in Step 4.

---

## Problem A: Claude Code didn't install on step 4

**Symptom:** `claude: command not found` after the installer finishes.

**Cause:** EdgeLab launches the Anthropic installer through `/bin/sh`, but the installer uses bash syntax — silently dies.

**Fix — install Claude Code manually:**

```bash
# Switch to the edgelab user
su - edgelab

# Set npm prefix (without this — EACCES error)
npm config set prefix ~/.local

# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Add to PATH
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Verify
claude --version
# Should print: claude 2.x.x

exit  # back to root
```

---

## Step 2.5: Full access for Claude Code ⚠️

> ⚠️ **Without this, Claude Code can't touch system files on the VPS**
> By default the `edgelab` user can't install packages, manage services, or edit files outside its home directory. Claude Code will hit `Permission denied` in half its tasks.

**Fix — give edgelab full passwordless sudo:**

```bash
echo "edgelab ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```

**Verify:**

```bash
runuser -u edgelab -- bash -c 'sudo ls /root'
# Should list /root with no password prompt
```

> 💡 **Why `runuser` instead of `su - edgelab -s /bin/bash -c '...'`?**
> `runuser` correctly sets `$HOME` to `/home/edgelab`, which is critical for any command that touches credentials (`claude` looks for `.credentials.json` in `$HOME/.claude/`). `su -` also changes HOME but requires a valid shell for `edgelab`, while `runuser` is cheaper and doesn't depend on PAM. On modern distros (Ubuntu 22.04+) `runuser` is the recommended way to run commands as another user from root scripts.

> Do this **once** right after the edgelab user is created. Skip it, and Claude Code won't be able to: edit configs in `/etc/`, control systemd services, install packages via apt, or read logs in `/var/log/`.

---

## Step 3: Configure the Telegram gateway

The bot is already installed at `/home/edgelab/claude-gateway/`. Configure it:

```bash
# Create/edit the config
cat > /home/edgelab/claude-gateway/config.json << 'EOF'
{
  "telegram_bot_token": "YOUR_BOT_TOKEN",
  "allowlist_user_ids": [YOUR_TELEGRAM_ID],
  "allowlist_group_ids": [],
  "model": "sonnet",
  "timeout": 300,
  "streaming_mode": "partial",
  "workspace": "/home/edgelab/.claude/"
}
EOF

chown edgelab:edgelab /home/edgelab/claude-gateway/config.json
```

**Where to get your Telegram ID:** message @userinfobot — it replies with your ID.
**Bot token:** create one via @BotFather with `/newbot`.

> 💡 **Why `allowlist_group_ids`?**
> `allowlist_user_ids` only allows you to DM the bot. To use it in a group chat (a family chat, a team room), add the group's chat_id here:
> ```json
> "allowlist_group_ids": [-1001234567890]
> ```
> You can grab the group's chat_id via `@userinfobot` — temporarily add it to the group and message `/id`. Group chat IDs are always negative (supergroups start with `-100`). Empty array `[]` = the bot ignores all groups and only works in DMs (safe default).
>
> ⚠️ **Telegram privacy mode for groups**: for the bot to see *every* message in a group (not only commands like `/start` and mentions), turn off Privacy Mode in BotFather (`/setprivacy → Disable`). The change only takes effect the next time the bot is added to a group — if the bot is already there, remove and re-add it.

---

## Step 4: Create the systemd service (manually)

The installer didn't get to create the service — we do it ourselves:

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

Don't start it yet — authorization comes first.

> ⚠️ **What `CC_SESSION_MAX_MB=3` does and why it's critical**
>
> Claude Code keeps the full session history in `~/.claude/projects/<workspace>/<sid>.jsonl`. When it hits ~200k tokens of context (about 3 MB of jsonl), **autocompact** kicks in — the model regenerates a summary of the full history. That costs ~$3.75 per autocompact. If the jsonl keeps growing after autocompact (e.g. the bot is in a long conversation and no `/reset` happens), autocompact fires again — we've observed 4 autocompacts back-to-back in 2 minutes burning $15.
>
> `CC_SESSION_MAX_MB=3` is a hard cap in `gateway.py`. When exceeded, the bot replies "Context full, /reset force" in Telegram and **never invokes claude** — the autocompact loop can't happen. The 3 MB number is a compromise: about 60–80% of the autocompact threshold, so you can react before Claude starts compacting on its own.
>
> If your fork of gateway.py doesn't have this variable — either update gateway.py to current, or add a size check before invoking claude:
> ```python
> import pathlib
> def _get_session_jsonl_size(sid: str) -> int:
>     # return file size in bytes, or 0
>     for p in pathlib.Path.home().joinpath('.claude/projects').rglob(f'{sid}.jsonl'):
>         return p.stat().st_size
>     return 0
>
> # in process_update, before invoke_claude:
> max_mb = int(os.environ.get('CC_SESSION_MAX_MB', 0))
> if max_mb and _get_session_jsonl_size(sid) > max_mb * 1024 * 1024:
>     reply('Context full, /reset force')
>     return
> ```
> Alternative (if you don't want to touch gateway code) — a cron script that checks the active jsonl size every 5 minutes and pings you on Telegram when "time to `/reset force`". Worse, but works.

---

## Step 5: Prepare directories

```bash
# Claude Code directory
mkdir -p /home/edgelab/.claude
chown -R edgelab:edgelab /home/edgelab/.claude

# Knowledge-base directory (synced with the Mac)
mkdir -p /home/edgelab/claude_memory
chown edgelab:edgelab /home/edgelab/claude_memory
```

---

## Step 6: Authorization (bypassing the Cloudflare block)

> ⚠️ This is the key step. The standard `claude auth login` **does not work** from a VPS IP.

**Approach: copy credentials from an already-authorized Mac.**

### On the Mac (in your terminal):

```bash
# Read credentials from Keychain
CREDS=$(security find-generic-password -s "Claude Code-credentials" -a "$USER" -w)

# Push to the VPS
ssh root@VPS_IP "
  mkdir -p /home/edgelab/.claude
  echo '$CREDS' > /home/edgelab/.claude/.credentials.json
  chown edgelab:edgelab /home/edgelab/.claude/.credentials.json
  chmod 600 /home/edgelab/.claude/.credentials.json
  systemctl restart claude-gateway 2>/dev/null || true
"
```

### Verify on the VPS:

```bash
runuser -u edgelab -- bash -c 'echo "say hi" | /home/edgelab/.local/bin/claude --print 2>&1'
# Should reply: Hi!
# If 401 Invalid authentication credentials — credentials didn't copy, retry the step
```

> ⚠️ **Important: use the absolute path `/home/edgelab/.local/bin/claude`, not the short `claude`**
>
> If another agent is running on the VPS in parallel (Hermes, n8n) and someone under root runs `npm install -g @anthropic-ai/claude-code` — npm creates a `/usr/bin/claude` symlink that ends up in PATH **before** `/home/edgelab/.local/bin/claude`. The `claude` command will start pointing at the root install, which doesn't see edgelab's credentials (different $HOME). The log will show a mysterious `Not logged in` even though `.credentials.json` is right there.
>
> Rule: in all scripts, wrappers, and delegators, use the **absolute path** `/home/edgelab/.local/bin/claude`. If you've already stepped on this — remove the stray root install: `npm uninstall -g @anthropic-ai/claude-code && rm -f /usr/bin/claude`.

---

## Step 7: Start the service

```bash
systemctl start claude-gateway
systemctl status claude-gateway
# should be: active (running)
```

Logs:

```bash
journalctl -u claude-gateway -f
```

---

## Step 8: Test

Message your bot on Telegram: `hi`
Claude should reply.

---

## Maintenance

### Auto token refresh (recommended)

**How long the token actually lives.** `.credentials.json` stores two tokens:
- `accessToken` — lives **~8 hours** from the moment it's issued (this is Anthropic's standard OAuth bearer token);
- `refreshToken` — lives for weeks/months, used to obtain a fresh `accessToken`.

The Claude Code SDK on Mac refreshes the `accessToken` automatically as it works: it sees the current one is close to expiry, hits the refresh endpoint, drops a fresh one into Keychain. **This mechanism doesn't work on the VPS** (Cloudflare blocks the refresh endpoint from datacenter ASNs). So the Mac plays the "refresher" role: hourly it grabs the fresh token from Keychain and copies it to the VPS.

> ⚠️ **The subtle catch that breaks hourly sync**: if the Mac hasn't used Claude Code in over 8 hours, Keychain holds an already-expired `accessToken`. The update script blindly grabs it and pushes the dead token to the VPS. The bot stays silent until your next Claude Code session on the Mac. **Solution — pre-flight refresh:** before reading Keychain, check `expiresAt`; if less than 30 minutes remain, force a refresh locally with `claude --print` (a cheap ~$0.001 Haiku request that forces the SDK to refresh Keychain). The script below includes this logic.

To avoid doing this by hand — configure a LaunchAgent on your Mac:

**Script** `~/.claude/scripts/update-vps-credentials.sh`:

```bash
#!/bin/bash
LOG="$HOME/.claude/storage/vps-credentials-update.log"
VPS="root@VPS_IP"
SSH_PORT="${SSH_PORT:-22}"           # if your VPS uses a non-standard port (see Step 1)
SSH_KEY="$HOME/.ssh/id_ed25519"
VPS_CREDS="/home/edgelab/.claude/.credentials.json"
CLAUDE_BIN="/opt/homebrew/bin/claude"  # Mac path (Apple Silicon Homebrew);
                                        # Intel Mac: /usr/local/bin/claude

log() { echo "$(date '+%Y-%m-%d %H:%M:%S') $1" >> "$LOG"; }

CREDS=$(security find-generic-password -s "Claude Code-credentials" -a "$USER" -w 2>/dev/null)
if [ -z "$CREDS" ]; then
    log "ERROR: credentials not found in Keychain"
    exit 1
fi

# Pre-flight refresh: if accessToken is expired or expires in <30 min —
# force a refresh via local claude (it'll update Keychain itself).
# Without this, hourly sync would push an expired token to the VPS.
EXPIRES_MS=$(echo "$CREDS" | /usr/bin/python3 -c "
import json, sys
try: print(json.loads(sys.stdin.read())['claudeAiOauth']['expiresAt'])
except Exception: print(0)
" 2>/dev/null)
NOW_MS=$(( $(date +%s) * 1000 ))
THRESHOLD_MS=$(( 30 * 60 * 1000 ))
if [ "$EXPIRES_MS" -lt $(( NOW_MS + THRESHOLD_MS )) ]; then
    MINS_LEFT=$(( (EXPIRES_MS - NOW_MS) / 60000 ))
    log "Token expires in ${MINS_LEFT} min — forcing refresh"
    echo "ping" | "$CLAUDE_BIN" --print --model haiku >/dev/null 2>&1
    CREDS=$(security find-generic-password -s "Claude Code-credentials" -a "$USER" -w 2>/dev/null)
    NEW_EXPIRES_MS=$(echo "$CREDS" | /usr/bin/python3 -c "
import json, sys
try: print(json.loads(sys.stdin.read())['claudeAiOauth']['expiresAt'])
except Exception: print(0)
" 2>/dev/null)
    if [ "$NEW_EXPIRES_MS" -le "$EXPIRES_MS" ]; then
        log "WARN: refresh didn't take. Pushing current token as-is."
    else
        NEW_MINS=$(( (NEW_EXPIRES_MS - NOW_MS) / 60000 ))
        log "Refresh OK: new token good for ${NEW_MINS} min"
    fi
fi

ssh -p "$SSH_PORT" -i "$SSH_KEY" -o ConnectTimeout=10 -o StrictHostKeyChecking=no "$VPS" \
    "echo '$CREDS' > $VPS_CREDS && chown edgelab:edgelab $VPS_CREDS && systemctl restart claude-gateway" 2>/dev/null

if [ $? -ne 0 ]; then
    log "ERROR: SSH failed"
    exit 1
fi

log "OK: credentials updated, claude-gateway restarted"

# Wait for the gateway to come up
sleep 5

STATUS=$(ssh -p "$SSH_PORT" -i "$SSH_KEY" -o ConnectTimeout=10 -o StrictHostKeyChecking=no "$VPS" \
    "systemctl is-active claude-gateway" 2>/dev/null)

if [ "$STATUS" = "active" ]; then
    log "OK: claude-gateway active"
else
    log "ERROR: claude-gateway didn't come up (status: $STATUS)"
fi
```

> ⚠️ **If your VPS uses a non-standard SSH port** — export `SSH_PORT` before running, or hardcode the constant:
> ```bash
> SSH_PORT="${SSH_PORT:-2222}"
> ```
> If you're using the `~/.ssh/config` alias `Host vps` from Step 1, you can drop `SSH_PORT`/`SSH_KEY` entirely and just use `VPS="vps"` with `ssh "$VPS" ...`.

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

Runs every hour and at every Mac startup. Log: `~/.claude/storage/vps-credentials-update.log`.

> ⚠️ `accessToken` lives ~8 hours — the VPS can't refresh it on its own (Cloudflare blocks the refresh endpoint from datacenter IPs). The 1-hour interval + pre-flight refresh from the script above guarantee the VPS always has a token with at least ~7 hours of life left, even if the Mac sat idle for many days.

### Manual token refresh

If the bot broke and you need to refresh right now — easiest is to run the update script manually, it'll reuse the pre-flight refresh:

```bash
bash ~/.claude/scripts/update-vps-credentials.sh
tail -5 ~/.claude/storage/vps-credentials-update.log
```

If you don't have the script yet — a one-off command:

```bash
# First, force a fresh token on the Mac (in case claude hasn't been used in a while):
echo ping | claude --print --model haiku >/dev/null

CREDS=$(security find-generic-password -s "Claude Code-credentials" -a "$USER" -w)
ssh root@VPS_IP "echo '$CREDS' > /home/edgelab/.claude/.credentials.json && chown edgelab:edgelab /home/edgelab/.claude/.credentials.json && systemctl restart claude-gateway"
```

### Diagnostics: bot on Telegram is silent / `claude exit 1`

The symptom is ambiguous — there are four typical causes: an expired token, the wrong `claude` binary, broken credentials, and a session that hit its size cap. Walk through the checks in order.

**Check 1 — is the token on the VPS expired?**

```bash
ssh root@VPS_IP 'runuser -u edgelab -- python3 -c "
import json
from datetime import datetime, timezone
d = json.load(open(\"/home/edgelab/.claude/.credentials.json\"))
exp = datetime.fromtimestamp(d[\"claudeAiOauth\"][\"expiresAt\"]/1000, timezone.utc)
now = datetime.now(timezone.utc)
print(f\"expiresAt: {exp.isoformat()}\")
print(f\"remaining: {(exp-now).total_seconds()/60:+.0f} min\")"'
```

If "remaining: -42 min" (negative) — the token has expired, refresh it with the script above.

For comparison — the state of Keychain on the Mac:

```bash
security find-generic-password -s "Claude Code-credentials" -a "$USER" -w | /usr/bin/python3 -c "
import json, sys
from datetime import datetime, timezone
d = json.loads(sys.stdin.read())
exp = datetime.fromtimestamp(d['claudeAiOauth']['expiresAt']/1000, timezone.utc)
now = datetime.now(timezone.utc)
print(f'Mac Keychain expiresAt: {exp.isoformat()}, remaining: {(exp-now).total_seconds()/60:+.0f} min')"
```

If the Mac is fresh but the VPS is stale — hourly sync didn't run (check `~/.claude/storage/vps-credentials-update.log`), trigger it manually.

**Check 2 — which `claude` binary does the VPS pick up?**

```bash
ssh root@VPS_IP 'which claude; ls -la /usr/bin/claude /usr/local/bin/claude 2>/dev/null; readlink -f /home/edgelab/.local/bin/claude'
```

If `/usr/bin/claude` is a symlink pointing somewhere other than `/home/edgelab/.local/lib/...` — a root install has shadowed edgelab's. Remove it:
```bash
ssh root@VPS_IP 'npm uninstall -g @anthropic-ai/claude-code; rm -f /usr/bin/claude /usr/local/bin/claude'
```

**Check 3 — run `claude` directly as edgelab (see the real stderr):**

```bash
ssh root@VPS_IP "runuser -u edgelab -- bash -lc 'echo ping | /home/edgelab/.local/bin/claude --print 2>&1' | head -20"
```

Decoder for common responses:
- `401 Invalid authentication credentials` → token expired, see Check 1.
- `Not logged in` → credentials either missing, or `$HOME` is pointing at the wrong place (if you ran via `su -` without a full login shell — try `runuser`).
- `[gateway error: claude exit 1]` in Telegram, and exactly `claude exit 1:` with no message in the journal → run Check 3, it'll show the real stderr.

**Check 4 — has the session grown too large?**

```bash
ssh root@VPS_IP 'ls -lhS /home/edgelab/.claude/projects/*/*.jsonl | head -5'
```

If the active jsonl is > 3 MB — you've hit `CC_SESSION_MAX_MB`. The bot should be replying "Context full, /reset force". If it's replying with something else — your gateway.py version doesn't have the hard cap; see the Step 4 block.

### Management commands

```bash
# Status
ssh root@IP systemctl status claude-gateway

# Logs (last 50 lines)
ssh root@IP journalctl -u claude-gateway -n 50

# Restart
ssh root@IP systemctl restart claude-gateway
```

### Session cleanup: only via `/reset force`, not `rm jsonl`

claude-gateway keeps **two** linked entities per chat:
1. the session file itself: `~/.claude/projects/-home-edgelab--claude/<UUID>.jsonl`;
2. the gateway's paired state files: `/home/edgelab/claude-gateway/state/sid-agent-<chat_id>.{txt,first}` (active session UUID + a marker).

If you delete **only** the jsonl (to "clear context" manually) — the state files remain, and on your next message the gateway runs `claude --resume <UUID>` on a missing file. Claude returns exit=1, and the bot replies `[gateway error: claude exit 1]` to every message after that. It doesn't fix itself automatically — only manual removal of the state file recovers it.

**The right way to clear context is the `/reset force` command to the bot in Telegram.** The gateway will remove the jsonl, both state files, and the next message will start a fresh session.

If for some reason you did clean the jsonl manually — clean the state files too:
```bash
ssh root@IP 'rm -f /home/edgelab/claude-gateway/state/sid-agent-123456789.{txt,first}'
# (123456789 is your Telegram chat_id, replace it; get yours from @userinfobot)
```

### Monitoring — get pinged when the bot dies

It's worth having an automatic "bot broken" alert in the background. One of two approaches works:

**Option 1 — system-check.sh on the Mac.** If you already run such a script at the start of your Claude Code session (via SessionStart hook) or via cron — add a block that checks `expiresAt` on the VPS:

```bash
# In system-check.sh
EXP_LEFT=$(ssh -o ConnectTimeout=5 root@VPS_IP \
    'runuser -u edgelab -- python3 -c "
import json
from datetime import datetime, timezone
d = json.load(open(\"/home/edgelab/.claude/.credentials.json\"))
exp = datetime.fromtimestamp(d[\"claudeAiOauth\"][\"expiresAt\"]/1000, timezone.utc)
print(int((exp - datetime.now(timezone.utc)).total_seconds() / 60))
" 2>/dev/null')
if [ -n "$EXP_LEFT" ] && [ "$EXP_LEFT" -lt 30 ]; then
    ISSUES+=("🔑 VPS Claude token expires in ${EXP_LEFT} min — check the sync")
fi
```

When there's a problem, `ISSUES` is sent as a Telegram alert. A 24h cooldown via a flag file keeps it from spamming.

**Option 2 — cron on the VPS itself.** Every 15 minutes check that credentials are fresh; alert if expired by >10 minutes and the hourly sync didn't run:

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
            -d "text=⚠️ VPS Claude token expired $((-EXP / 60)) min ago, hourly sync isn't running"
        touch "$FLAG"
    fi
fi
EOF
chmod +x /root/check-claude-token.sh
(crontab -l 2>/dev/null; echo "*/15 * * * * /root/check-claude-token.sh") | crontab -
```

Option 1 is preferred: the check runs from the Mac, and if SSH to the VPS dies — you find out immediately.

---

## Optional: bidirectional knowledge-base sync

By default, Claude Code on the VPS knows nothing about you. To give it context — who you are, your projects, how to work with you — set up syncing.

**Architecture:** Mac ↔ VPS, every 2 hours, automatic.
Edits to memory on the Mac land on the VPS and vice versa — if you edited context via the Telegram bot, the changes come back to the Mac.

**Leak protection:** before sending, the script auto-scans all memory files for signs of secrets (`password`, `token`, `api_key`, `sk-`, etc.) and excludes suspicious files from sync with a warning in the log.

### Step 1: Bidirectional sync script on the Mac

```bash
cat > ~/sync-memory-to-vps.sh << 'SCRIPT'
#!/bin/bash
VPS="root@VPS_IP"
LOCAL_MEMORY="$HOME/.claude/projects/-Users-$(whoami)/memory/"
REMOTE_DIR="/home/edgelab/claude_memory/"
LOG="$HOME/.claude/storage/sync-memory.log"

log() { echo "$(date '+%Y-%m-%d %H:%M:%S') $1" | tee -a "$LOG"; }

ALWAYS_EXCLUDE=("credentials.md" "vps-credentials.md")

SENSITIVE_PATTERNS=(
    'password\s*[:=]' 'passwd\s*[:=]' 'secret\s*[:=]'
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
                log "⚠️  STOP: sensitive data in $fname (pattern: $pattern) — excluded"
                break
            fi
        done
    done
    echo "${found_files[@]}"
}

log "=== Memory sync ==="
log "Scanning for sensitive data..."
SENSITIVE_FILES=($(check_sensitive "$LOCAL_MEMORY"))
[ ${#SENSITIVE_FILES[@]} -gt 0 ] && log "⚠️  Excluded files: ${#SENSITIVE_FILES[@]}"

EXCLUDE_ARGS=()
for f in "${ALWAYS_EXCLUDE[@]}" "${SENSITIVE_FILES[@]}"; do EXCLUDE_ARGS+=("--exclude=$f"); done

log "Mac → VPS..."
rsync -avz "${EXCLUDE_ARGS[@]}" -e "ssh -o StrictHostKeyChecking=no" \
    "$LOCAL_MEMORY" "$VPS:$REMOTE_DIR" >> "$LOG" 2>&1
[ $? -eq 0 ] && log "Mac → VPS: OK" || log "Mac → VPS: ERROR"

log "VPS → Mac..."
rsync -avz "${EXCLUDE_ARGS[@]}" -e "ssh -o StrictHostKeyChecking=no" \
    "$VPS:$REMOTE_DIR" "$LOCAL_MEMORY" >> "$LOG" 2>&1
[ $? -eq 0 ] && log "VPS → Mac: OK" || log "VPS → Mac: ERROR"

UPDATED_AT=$(date '+%Y-%m-%d %H:%M')
ALL_EXCLUDE="${ALWAYS_EXCLUDE[*]} ${SENSITIVE_FILES[*]}"
ssh -o StrictHostKeyChecking=no "$VPS" "
  SKIP_LIST='$ALL_EXCLUDE'
  { echo '# Context — owner knowledge base'; echo '# Updated: $UPDATED_AT'
    for f in /home/edgelab/claude_memory/*.md; do
      fname=\$(basename \$f); skip=0
      for excl in \$SKIP_LIST MEMORY.md; do [ \"\$fname\" = \"\$excl\" ] && skip=1 && break; done
      [ \$skip -eq 1 ] && continue; echo \"@\$f\"
    done
  } > /home/edgelab/.claude/CLAUDE.md
  chown edgelab:edgelab /home/edgelab/.claude/CLAUDE.md
" >> "$LOG" 2>&1

log "CLAUDE.md updated"; log "=== Done ==="
SCRIPT
chmod +x ~/sync-memory-to-vps.sh
```

> ⚠️ Replace `VPS_IP` with your VPS IP.
> ⚠️ `credentials.md` and `vps-credentials.md` are always excluded.
> ⚠️ If you add a file with secrets under a different name — the script will detect it and block automatically. Check the log: `tail ~/.claude/storage/sync-memory.log`

### Step 2: LaunchAgent — every 2 hours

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

Replace `YOUR_USER` with your Mac username (run `whoami` in the terminal). After loading, the sync runs immediately and then every 2 hours.

### How to trigger sync manually

Automatic sync runs every 2 hours via LaunchAgent. If you need it right now — message the bot on Telegram:

```
Sync memory
```

Claude Code on the VPS will run the sync script itself. This works because Claude understands natural-language commands and has bash access.

You can do the same on the Mac side:

```
Sync memory with VPS
```

---

### Step 3 (optional): Auto-hook on every request

If you want sync to run **automatically with every message to the bot** — add a hook. By default this isn't necessary: the every-2-hours LaunchAgent is enough, and a manual "Sync memory" handles the rest.

The hook adds 2–5 seconds to each bot reply (rsync over SSH). Enable only if you need a guarantee that memory is always fresh.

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

Replace `YOUR_MAC_USER`, `YOUR_MAC_IP`, `YOUR_USER` with your values. The Mac must be reachable over SSH from the VPS.

**Sync log on the VPS:**

```bash
tail -f /home/edgelab/sync-memory.log
```

**Sync log on the Mac (Mac→VPS):**

```bash
tail -f ~/.claude/storage/sync-memory.log
```

---

## What's different from the official EdgeLab guide

| Problem in the original | Our fix |
|---|---|
| Step 4 silently fails (sh vs bash) | Manual install via npm |
| Step 8 drops SSH without warning | Reconnect and continue |
| Step 9 doesn't run because of UFW | Create the systemd service manually |
| `claude auth login` → 400 error | Copy credentials from the Mac via Keychain |
| OAuth `accessToken` expires every ~8 hours | LaunchAgent auto-refreshes hourly + pre-flight refresh forces a fresh token on the Mac before pushing to the VPS |
| edgelab has no rights to system files | `NOPASSWD: ALL` in sudoers (Step 2.5) |
| The VPS doesn't know your project context | Bidirectional memory sync every 2h |

---

## Architecture and limitations

**What Claude Code can do on the VPS:**
- Read and write files on the server
- Run bash commands
- Edit code
- Manage agents and bots

**Limitations:**
- OAuth doesn't work directly from datacenter IPs — Cloudflare blocks `claude.ai/oauth/token` from datacenter ASNs
- The `accessToken` expires every ~8 hours — solved by LaunchAgent + pre-flight refresh (see "Maintenance")
- Access controlled by ID allowlists: `allowlist_user_ids` for DMs, `allowlist_group_ids` for groups (see Step 3). Multiple IDs go comma-separated: `[ID1, ID2]`

---

## License

[MIT](LICENSE) — use it, fork it, adapt it. If the guide helped — a repo star motivates me to keep it updated.

## Feedback

Found a bug, a workaround that doesn't work anymore, a new gotcha — open an [issue](../../issues) or PR. Especially welcome:
- confirmations on other VPS providers (Hetzner, DigitalOcean, Vultr, OVH);
- solutions for other OS (Debian 12, Rocky/Alma, Arch);
- alternatives to the EdgeLab installer;
- insights on running other LLM providers through the same gateway.

## Author

[**@NeiroLeto**](https://t.me/NeiroLeto) — Telegram channel about AI automation, Claude Code, agents and bots (in Russian). Walkthroughs of real cases: what I'm building, what breaks, how I fix it. If this guide helped — subscribe, there are more deep-dives like this regularly.
