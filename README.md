# puzai2-bot — Telegram check-in points & shop bot

A small Telegram bot for a community shop:

- **Daily check-in** that awards points (one check-in per user per day, in a configurable time zone).
- **Product A** can be redeemed with points *or* paid in USDT; **Product B** is USDT (TRC-20) only.
- **USDT payment detection** by polling the TRON chain read-only: each order gets a unique amount
  (price + a small identifying fraction) and remembers the receiving address that was valid when it was placed.
- **Owner page** (`/set`), only for Telegram IDs listed in `OWNER_IDS`: edit the welcome text, product
  names, prices, points, check-in reward, channel link and USDT receiving address; view recent orders;
  export everything to an Excel workbook.
- **Single-message UI**: the bot keeps exactly one message per chat and edits it in place.

The bot never holds a private key and cannot send funds — it only reads incoming transfers.

## Architecture

| File | Role |
| --- | --- |
| `bot.py` | Telegram handlers, menus, owner page, scheduled payment polling. Every screen goes through `render`. |
| `db.py` | SQLite schema and all accounting (points ledger, orders, payments, settings). |
| `tron.py` | Read-only TronGrid client and TRON address validation. |
| `config.py` | Loads deployment settings from `.env` and fails fast on bad values. |
| `query.py` | Read-only reporting CLI (see `Docs/custom-queries/README.md`). |
| `deploy.sh` | Optional one-shot Docker deploy over SSH (tests → build → test in image → swap container). |
| `tests/`, `meta-tests/` | Unit tests (offline) and a repo check that no secrets are committed. |

## Requirements

- Python 3.12+ (the Docker image uses 3.14)
- A bot token from [@BotFather](https://t.me/BotFather)

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env      # then fill in BOT_TOKEN and OWNER_IDS
.venv/bin/python bot.py
```

Shop content (welcome text, product names, prices, points, channel link, USDT address) is **not**
in `.env`; the owner sets it inside the bot with `/set`, and it is stored in the database.

## Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `BOT_TOKEN` | yes | Telegram bot token from @BotFather. Never commit it. |
| `OWNER_IDS` | recommended | Comma-separated numeric Telegram IDs allowed to open `/set`. Empty = nobody. |
| `CHANNEL_BUTTON_TEXT` | no | Label of the channel-link button. |
| `TRONGRID_API_KEY` | no | TronGrid API key to avoid rate limits. |
| `ORDER_EXPIRE_MINUTES` | no | Payment window per order (default 30, min 5). |
| `POLL_INTERVAL_SECONDS` | no | Chain polling interval while orders are pending (default 15, min 5). |
| `TIMEZONE` | no | IANA time zone for the daily check-in rollover (default `Asia/Taipei`). |
| `DB_PATH` | no | SQLite file path (default `data/bot.db`). |
| `USDT_CONTRACT` | no | USDT TRC-20 contract; defaults to the official mainnet contract. |
| `TRON_API_URL` | no | TronGrid base URL (must be `https://`); defaults to mainnet. |

`deploy.sh` additionally reads `DEPLOY_HOST` (your SSH host alias, required) and `DEPLOY_DIR`
(project folder on the server, default `/opt/puzai2-bot`) from your shell, and uploads a local,
git-ignored `server.env` as the server's `.env`.

## Running

```bash
.venv/bin/python bot.py                              # run the bot
.venv/bin/python -m unittest                         # offline tests
.venv/bin/python -m unittest discover -s meta-tests  # secret-leak check on committed files
.venv/bin/python query.py                            # list read-only reports
```

Docker:

```bash
docker build -t puzai2-bot .
docker run -d --name puzai2-bot --env-file .env -v "$PWD/data:/app/data" puzai2-bot
```

Only one process may poll a given bot token at a time.

## License

MIT — see [LICENSE](LICENSE).

---

## 繁體中文簡介

Telegram 簽到積分與商品機器人：每日簽到領積分；商品A可用積分兌換或 USDT 付款，商品B只收 TRC-20 USDT；
機器人以唯讀方式查鏈確認入帳（用「金額尾數」辨識訂單），不保管私鑰、不能轉出款項。
業主用 `/set` 在機器人裡設定商品、價格、收款地址並匯出 Excel。對話永遠只保留機器人的一則訊息。

安裝：複製 `.env.example` 為 `.env`，填入 `BOT_TOKEN`（機器人金鑰）與 `OWNER_IDS`（業主 Telegram 數字 ID），
再執行 `python bot.py`。查詢指令說明見 `Docs/custom-queries/README.md`，設計與修訂紀錄見 `Docs/FR/`。
