# DEVEL RDX PREMIUM LOADER

BGMI / PUBG licence panel built on CodeIgniter 4. Dark obsidian-red interface,
key generation with per-key phone limits, reseller balances, referrals, and a
JSON connect API for the mod client.

## Features

- Username/password login; registration with an optional referral code.
- Key list with game, duration, expiry, and `devices / max_devices` usage.
- Key generation for owners, admins and resellers (balance-based pricing).
- Device limit enforcement on the connect API (`KEY SLOTS FULL!!` on overflow).
- Referral codes with saldo, expiry, level, optional unlimited usage.
- Server page for maintenance mode, mod name, mod status and feature toggles.
- Telegram bot for keys, balance and stats. It understands plain
  Hindi/Hinglish requests such as `1 din ka key 10 logo ke liye`.
  Owner-only **Broadcast** sends one message to every linked chat, and every
  incoming bot message is copied to the owner chat (`8607810430` by default).
- Floating Telegram button on logged-in pages: enter your numeric Chat ID, or
  tap "Bot kholo" and press Start once for automatic deep-link linking.
- Inline bot menu: buttons stay under their own message instead of covering
  the chat, and the old slash-command menu is removed.
- Dark/red theme that stacks key cards on phones.

## Branding

- Panel name: **DEVEL RDX PREMIUM** (`BASE_NAME` in `app/Config/Constants.php`)
- Loader title: **DEVEL RDX PREMIUM LOADER** (`BASE_NAME_FULL`)
- Logo: `public/logo-rdx.svg` — replace it with your own image, or keep the
  file name and drop in a new SVG/PNG.

## Local development

```sh
composer install
cp env .env          # create this from the framework's env example
php spark serve
```

PHP 8.1+ with `intl`, `mbstring`, `mysqli` (plus `pgsql` for PostgreSQL).

Database options:

- MySQL / MariaDB: import `database.sql`.
- PostgreSQL / Neon: import `database-pg.sql`.

`app/Database/db_bootstrap.php` picks the driver automatically: `DATABASE_URL`
set → PostgreSQL via the mysqli shim, otherwise native MySQLi using
`database.default.*` from `.env`.

Seeded accounts:

| user | password | role |
|---|---|---|
| `srcwala1` | `srcwala123` | owner/admin |
| `admin` | `admin123` | admin |
| `demo` | `demo123` | user |

Change these passwords before making the panel public.

## Telegram bot

Add these values to the environment (or `.env`):

```
TELEGRAM_BOT_TOKEN = <new bot token from @BotFather>
TELEGRAM_WEBHOOK_SECRET = <long random string>
TELEGRAM_BOT_USERNAME = <your bot username>
TELEGRAM_OWNER_ID = 8607810430
TELEGRAM_ALLOWED_IDS = (optional, comma separated)
```

Then log in as the owner and open `/telegram/setup` once to register the
webhook. `/telegram/setup?action=info` shows the current webhook status.

Each panel needs its **own** bot token; two panels cannot share one webhook.

## Deployment

- Any PHP 8.1+ host with MySQL works: upload the project, create `.env`, import
  `database.sql`, then point the web root to `public/`.
- Docker / Render: `render.yaml` and `Dockerfile` are included. Set
  `DATABASE_URL` to a PostgreSQL connection string and add the Telegram
  variables in the service dashboard.
- Keep `writable/` writable by the web server.

## Notes

- No anti-cheat bypass, HWID spoofing, or detection-evasion features are
  included.
- Email sending is optional; failed `mail()` calls are non-fatal.
- Sessions use files locally and the `ci_sessions` table on Render so logins
  survive container restarts.
