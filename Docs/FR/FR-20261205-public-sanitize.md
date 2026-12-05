# FR-20261205-public-sanitize『公開版去敏感化』

- Status: done
- Owner or scope: 從原私人開發版整理出可公開的乾淨版本（全新 git 歷史）
- Last updated: 2026-12-05

### What changed『這次改了什麼』

1. 移除 `HANDOFF.md`『交接文件』：內容是主機別名、主機資料夾、維運指令與內部帳號設定，不適合公開。
2. `deploy.sh`『部署腳本』：主機別名不再寫死，改由 `DEPLOY_HOST` 環境變數提供（必填）；
   主機上的專案資料夾改由 `DEPLOY_DIR` 提供，預設 `/opt/puzai2-bot`。
3. `Docs/custom-queries/README.md`、`Docs/FR/ACTIVE.md`：拿掉主機別名、主機所在地、主機路徑、機器人帳號名稱、
   同主機其他服務名稱與私人儲存庫名稱，改成通用說法。
4. `.env.example` 補上兩個原本就支援、但範本沒列出的選填項：`USDT_CONTRACT`、`TRON_API_URL`。
5. `.gitignore` 擴充（`.env.*`、`*.sqlite`、`logs/`、`*.log`、`backups/`、虛擬環境與快取）。
6. 新增 `README.md`（英文為主，附繁中）、`LICENSE`（MIT）。

### Why『為什麼要改』

要把專案公開成全新的儲存庫，不能帶出主機位置、維運細節或任何可識別的帳號資訊。

### Previous behavior『修改前的行為』

`./deploy.sh` 不帶參數就會部署到寫死的主機別名，主機資料夾固定在管理員家目錄底下。

### New behavior『修改後的行為』

`./deploy.sh` 沒設定 `DEPLOY_HOST` 時會直接停止並提示；主機資料夾預設 `/opt/puzai2-bot`。
**沿用舊主機的人**要改用：`DEPLOY_HOST=<原本的主機別名> DEPLOY_DIR=<原本的資料夾> ./deploy.sh`，
否則會在新資料夾建立一份空的資料庫與設定。

### Files affected『影響了哪些檔案』

`deploy.sh`、`.env.example`、`.gitignore`、`README.md`（新）、`LICENSE`（新）、`Docs/FR/ACTIVE.md`、
`Docs/custom-queries/README.md`、`Docs/FR/FR-20261205-public-sanitize.md`（新）；刪除 `HANDOFF.md`。

### Trading / order / risk / data impact『有沒有影響交易、下單、風控或資料判斷』

機器人程式（`bot.py`、`db.py`、`tron.py`、`config.py`、`query.py`）沒有改動，簽到、積分、訂單與付款判定邏輯不變。
唯一的行為差異在部署腳本的目標主機與資料夾，見上方「修改後的行為」。
