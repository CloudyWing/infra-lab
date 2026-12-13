# 指令參考手冊 (Command Reference)

## 0. 先決條件 (Prerequisite)

本專案使用 [Task](https://taskfile.dev/) 管理所有操作，請確保已安裝 `task` 指令。
若遇到 `CRLF/LF` 或 `\r: command not found` 問題，請先參閱 [疑難排解第 3 節](troubleshooting.md#3-跨平台換行符號與腳本限制-cross-platform-eol--script-limits)。

## 1. 生命週期管理 (Lifecycle Management)

| 指令 | 功能 | 說明 |
| --- | --- | --- |
| `task init` | **初始化環境 (Initialize Environment)** | 建立目錄、網路與機密檔案。**請最先執行此指令。** |
| `task bootstrap` | **新電腦佈置 (Bootstrap)** | 依序執行 `init`、`doctor`、`mcp:build`、`mcp:config`，不啟動任何服務；見 [MCP Server](mcp.md#6-新電腦佈置)。 |
| `task up` | **啟動服務 (Start Services)** | 啟動所有定義的服務。可指定 `SERVICE=name`（或 `S=name`）啟動特定服務。 |
| `task down` | **停止服務 (Stop Services)** | 停止並移除全部容器（保留資料 Volume）；可指定 `SERVICE=name`（或 `S=name`）僅停止單一服務，不移除容器。 |
| `task restart` | **重啟服務 (Restart Services)** | 重啟全部服務；可指定 `SERVICE=name`（或 `S=name`）僅重啟單一服務。 |

## 2. 維護操作 (Maintenance)

| 指令 | 功能 | 說明 |
| --- | --- | --- |
| `task clean` | **清理容器 (Clean Containers)** | 移除容器與網路，但**保留資料 Volume**。 |
| `task clean-script-logs` | **清理腳本日誌 (Script Logs)** | 不帶參數刪除全部 `logs/script-*.log`；帶 `DAYS=n`（或 `D=n`）只刪除 n 天前日誌。 |
| `task purge` | **⚠️ 徹底清除 (Purge Everything)** | 銷毀容器、網路及**所有資料**。 |
| `task backup` | **資料備份 (Backup Data)** | 對 SQL Server、Redis 及 **Volumes** 進行快照備份；Oracle 資料目錄不在備份範圍內。 |
| `task compose-logs` | **查看容器串流日誌 (Compose Logs)** | 追蹤 `docker compose logs -f`，不加參數會顯示 Dozzle 連結。 |

## 3. 驗證與監控 (Validation & Monitoring)

| 指令 | 功能 | 說明 |
| --- | --- | --- |
| `task smoke` | **全流程冒煙測試 (Smoke Test)** | 一鍵執行 `init/up/ps/backup/down/doctor-fix/doctor`。啟動後等有 healthcheck 的服務變成 healthy、其餘服務進入 running 才往下執行，全新環境含 Oracle 首次建庫時約需數分鐘。 |
| `task doctor` | **環境健檢 (Doctor)** | 檢查 `.env`、Docker、Compose include 路徑與核心目錄可寫入權限。 |
| `task doctor-fix` | **健檢並修復 (Doctor Fix)** | 在健檢時自動修復核心目錄不可寫入權限，再次驗證結果。只要嘗試修復過目錄（不論成功與否）就會重跑 `init-permissions`，把服務資料目錄的擁有者改回服務帳號。 |
| `task ps` | **查看狀態 (Check Status)** | 顯示全部服務狀態；可指定 `SERVICE=name`（或 `S=name`）僅查看單一服務。 |
| `task ps-all` | **查看全部容器 (All Containers)** | 包含已停止與一次性容器（`init-permissions`、`setup`）。 |
| `task stats` | **資源使用量 (Resource Usage)** | 顯示本專案容器目前的 CPU 與記憶體用量。 |
| `task validate` | **設定驗證 (Validate)** | 驗證解析後的 Compose 設定；需先執行 `task init`。 |
| `task lab:verify` | **綜合驗證 (Verify)** | 依序執行 `validate`、`doctor`、`ps-all`、`stats`。 |
| `task mcp:build` | **建置 MCP Server** | 在 .NET SDK 容器中發布 `tools/mcp/InfraLab.Mcp`，主機只需要 Docker；用法見 [MCP Server](mcp.md)。 |
| `task mcp:config` | **MCP Client 設定** | 依目前機器的 distro 與 repo 路徑，輸出 Claude Code、Claude Desktop 的設定。 |
| `task` / `task --list` | **查看指令清單 (List Tasks)** | 列出所有可用指令。 |

## 4. 按需啟停 (Service Groups & Modes)

不需要全部服務時，可只啟動需要的群組，以減少記憶體用量。群組與組合定義在 `scripts/lab.sh`，執行 `task lab:list` 可查看最新清單。

### 4.1 指令

| 指令 | 說明 |
| --- | --- |
| `task lab:list` | 列出群組、組合與每次都會保留的群組。 |
| `task lab:up G="sql cache"` | **累加啟動**指定群組，已在執行的服務不受影響。 |
| `task lab:api` / `lab:api-full` / `lab:search` / `lab:cache` / `lab:monitor` | **累加啟動**預先定義的組合。 |
| `task lab:switch MODE=api` | **切換**：停止不在組合內的服務，再啟動組合。MODE 錯誤時直接失敗，不會停止任何服務。 |
| `task lab:stop` | 停止全部服務，**保留容器與資料**（不同於 `task down` 會移除容器）。 |
| `task lab:mem G="sql cache"` / `task lab:mem MODE=api` | 計算記憶體 Limit 總額，並與 Docker 可用記憶體比較；不帶參數時計算全部服務。 |

### 4.2 群組

| 群組 | 服務 | Memory Limit |
| --- | --- | ---: |
| `sql` | SQL Server | 2048 MiB |
| `oracle` | Oracle Database Free | 3072 MiB |
| `cache` | Redis | 128 MiB |
| `cache-ui` | RedisInsight、Redis Exporter | 288 MiB |
| `mq` | RabbitMQ | 512 MiB |
| `mqtt` | Mosquitto | 32 MiB |
| `search` | Elasticsearch | 1536 MiB |
| `search-ui` | Kibana（會自動帶起 `search`） | 1024 MiB |
| `storage` | Azurite | 192 MiB |
| `auth` | Keycloak | 1360 MiB |
| `logs` | Seq | 768 MiB |
| `mail` | Mailpit | 64 MiB |
| `monitor` | Uptime Kuma、Dozzle（含 Socket Proxy） | 352 MiB |
| `websearch` | SearXNG | 256 MiB |
| `dev` | VS Code 編輯容器 | 1024 MiB |

### 4.3 組合

| 組合 | 群組 | 記憶體 |
| --- | --- | ---: |
| `api` | `sql` `cache` `mq` `mail` | 2752 MiB |
| `api-full` | `api` + `auth` `logs` | 4880 MiB |
| `search` | `search` `search-ui` | 2560 MiB |
| `cache` | `cache` `cache-ui` | 416 MiB |
| `monitor` | `logs` `monitor` | 1120 MiB |
| 全部（`task up`） | 全部群組 | 12656 MiB |

> 啟動與切換時預設不會一併啟動其他群組。需要每次都帶起某些群組時，以 `LAB_KEEP` 指定，例如 `LAB_KEEP=dev task lab:api` 會同時啟動 `dev`（VS Code 編輯容器），記憶體需求另加該群組的 Memory Limit。`switch` 會停止組合以外的服務，包含執行中的 `dev`；正在 Attach VS Code 編輯容器時，以 `LAB_KEEP=dev task lab:switch MODE=<mode>` 執行可避免斷線。

### 4.4 重開機後的狀態

- 全部服務都使用 `restart: "no"`。重開機、重啟 Docker 或執行 `wsl --shutdown` 後，服務一律不會自動啟動，需要時再以 `task lab:*` 或 MCP 的 `lab_up`、`lab_start_mode` 啟動。
- 執行中異常結束（例如被 OOM Kill）時同樣不會自動重啟，以 `lab_status` 或 `task ps` 確認後重新啟動。
- SQL Server 與 Oracle 設有 `stop_grace_period`（60 秒、120 秒），停止時等資料庫正常關閉，避免逾時被強制結束；`lab_stop`、`task lab:stop` 最長可能等到 2 分鐘。
- 不使用 `on-failure` 的原因：`wsl --shutdown` 會讓執行中的容器非正常結束，Docker 回來後會把這些容器視為失敗而重新啟動，被 MCP 按需啟動過的服務因此每次重啟都會復活。
- restart policy 記錄在容器上，修改後要重新建立容器才會生效。以 `task lab:*` 或 `lab_up` 啟動時，Compose 會偵測設定變更並重新建立容器；已停止且暫時不用的服務，可用 `docker compose create --force-recreate <service>` 只重新建立、不啟動。

### 4.5 範例

```bash
# 只啟動 .NET API 需要的服務
task lab:api

# 在原有服務上，再加入 Elasticsearch 與 Kibana
task lab:search

# 只保留監控相關服務，釋放其他服務的記憶體
task lab:switch MODE=monitor

# 停止全部服務，保留資料
task lab:stop
```

## 5. 記憶體配置 (Memory Limits)

每個服務的 Memory Limit 都在 `.env` 以 `*_MEM_LIMIT` 設定。負載較高時直接調高 `.env` 的數值即可，不需修改 `compose.yml`。

- `memswap_limit` 與 Memory Limit 相同，記憶體不足時會被 OOM Kill，而不是改用 Swap 默默變慢。
- WSL2 預設只分配主機 50% 的記憶體給 Docker。若 `task lab:mem` 顯示總額超過 Docker 可用記憶體，請調高 `%UserProfile%\.wslconfig` 的 `memory=`，或降低 `.env` 的數值。
- `task doctor` 會檢查全部服務的 Limit 總額是否超過 Docker 可用記憶體。
- RabbitMQ 在容器內不一定偵測得到記憶體限制，`task init` 會把 `RABBITMQ_MEM_LIMIT` 寫入 `rabbitmq.conf`。修改此值後需重新執行 `task init` 並重啟 RabbitMQ，`task doctor` 會檢查兩者是否一致。
