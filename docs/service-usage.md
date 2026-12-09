# 服務使用指南 (Service Usage Guide)

本文件提供 `task up` 後的實際使用方式，重點包含：

- 服務入口網址 / Port
- 需要使用的客戶端工具
- 帳號密碼與設定來源

## 0. 使用前先確認

1. 先執行 `task init`（首次）與 `task up`。
2. 用 `task ps` 確認核心服務至少為 `running`（若有 healthcheck，建議為 `healthy`）。
3. 若有登入失敗，先檢查：
   - `.env` 的 `COMMON_PASSWORD`。
   - `secrets/common_password.txt`。

> 本專案多數服務密碼使用同一組，來源為 `COMMON_PASSWORD`（並由 `task init` 同步到 `secrets/common_password.txt`）。
>
> Mosquitto / RabbitMQ 的 `volumes/config` 檔案為「執行時產生檔」：來源模板位於 `scripts/templates/`，由 `task init` 生成到各服務 `volumes/config/`。

## 1. Web 介面服務（開瀏覽器即可）

| 服務 | 入口 | 登入資訊 | 說明 |
| --- | --- | --- | --- |
| **Kibana** | http://localhost:5601 | 帳號 `elastic` / 密碼=`COMMON_PASSWORD` | Elasticsearch 視覺化與查詢。 |
| **RedisInsight** | http://localhost:5540 | 首次進入依畫面建立本機登入；連 Redis 時使用密碼=`COMMON_PASSWORD` | Redis GUI 管理工具。 |
| **RabbitMQ Management** | http://localhost:15672 | 帳號 `admin` / 密碼=`COMMON_PASSWORD` | Queue/Exchange/Binding 管理。 |
| **Keycloak** | http://localhost:8180 | 帳號 `admin` / 密碼=`COMMON_PASSWORD` | IAM 管理與 OIDC/SAML 設定。 |
| **SearXNG** | http://localhost:8080 | 無 | 直接可用的搜尋聚合介面。 |
| **Mailpit** | http://localhost:8025 | 無 | 測試信件收件匣。SMTP 位址見下節。 |
| **Seq** | http://localhost:5340 | 帳號 `admin` / 密碼=`COMMON_PASSWORD`（首次管理員密碼） | 結構化日誌搜尋與查詢。 |
| **Uptime Kuma** | http://localhost:3001 | 首次啟動需在 UI 建立管理者帳號 | 服務可用性監控。 |
| **Dozzle** | http://localhost:8280 | 無 | 容器日誌即時瀏覽。 |

## 2. 需客戶端工具的服務

| 服務 | 連線資訊 | 驗證資訊 | 建議工具 |
| --- | --- | --- | --- |
| **SQL Server** | `localhost:1433` | User: `sa` / Password: `COMMON_PASSWORD` | SSMS |
| **Oracle** | `localhost:1521/FREEPDB1` | User: `SYSTEM` / Password: 建庫時的 `COMMON_PASSWORD` | SQL Developer、DBeaver |
| **Elasticsearch** | `http://localhost:9200` | User: `elastic` / Password: `COMMON_PASSWORD` | Kibana Dev Tools |
| **Redis** | `localhost:6379` | Password: `COMMON_PASSWORD` | RedisInsight |
| **Azurite** | `localhost:10000/10001/10002` | 使用 SDK 連線字串 | Azure Storage Explorer |
| **Mosquitto (MQTT)** | `localhost:1883` | User: `admin` / Password: `COMMON_PASSWORD` | MQTT Explorer |
| **RabbitMQ (AMQP)** | `localhost:5672` | User: `admin` / Password: `COMMON_PASSWORD` | RabbitMQ Management (Web) |
| **Mailpit SMTP** | `localhost:1025` | 無驗證（預設） | 應用程式 SMTP 設定 |

## 3. 各服務快速上手

### SQL Server

- Host: `localhost`
- Port: `1433`
- Login: `sa`
- Password: `COMMON_PASSWORD`
- 建議工具：**SSMS** (SQL Server Management Studio)。
- Encrypt: 建議 `True`（本地測試可依客戶端設定調整）

### Oracle

- 啟動：`task lab:up G=oracle`。Oracle 不屬於任何組合，`task up` 啟動全部服務時才會一併啟動。
- Host: `localhost`
- Port: `1521`
- CDB Service: `FREE`
- PDB Service: `FREEPDB1`
- 管理帳號：`SYS`、`SYSTEM`、`PDBADMIN`
- 管理密碼：建庫當下的 `COMMON_PASSWORD`。
- 應用程式連線字串：`localhost:1521/FREEPDB1`；同一 Docker 網路內的容器使用 `oracle:1521/FREEPDB1`。

映像約 13.7 GB，首次建庫資料約 4 GB，啟用前請保留至少 20 GB 磁碟空間。Oracle Container Registry 通常可直接下載，下載時收到 HTTP 401 才需要登入 Registry 並在網站同意授權條款。

資料目錄為 `datastores/oracle/volumes/oradata`，由 `init-permissions` 在每次啟動前建立並將擁有者設定為 `54321:54321`，不需手動 `chown`。第一次啟動會執行建庫，約需 3 分鐘才會變成 `healthy`；之後以既有資料目錄啟動為秒級。

`COMMON_PASSWORD`、`ORACLE_CHARACTERSET`、`ORACLE_ENABLE_ARCHIVELOG` 與 `ORACLE_ENABLE_FORCE_LOGGING` 只在資料目錄為空、實際建庫時套用。資料庫建立後修改 `.env` 不會改變資料庫的密碼與設定。Oracle 建庫時的密碼只接受英文字母與數字。`COMMON_PASSWORD` 含 `@` 等符號時，建庫會停住，容器一直維持 `unhealthy`，處理方式見[疑難排解](troubleshooting.md)。

> 更換 `ORACLE_TAG` 的大版本後，既有資料目錄不相容，需刪除 `oradata` 重新建庫。`task backup` 不備份 Oracle 資料目錄，需要保留資料時請以 Data Pump 等工具自行匯出。

### Redis / RedisInsight

1. 開啟 http://localhost:5540。
2. 新增資料庫連線：Host `redis`，Port `6379`。RedisInsight 在容器內執行，與 Redis 同在 `shared_net`，填 `localhost` 會指向 RedisInsight 容器本身而連不上。
3. 勾選 Authentication 並填入 `COMMON_PASSWORD`。

### Elasticsearch / Kibana

- Kibana 登入：`elastic` + `COMMON_PASSWORD`。
- 註：`kibana_system` 僅供 Kibana 內部連結 Elasticsearch 使用，不支援 UI 登入。

### Mosquitto

- `mosquitto` 啟動時會由 entrypoint 以 `admin` + `COMMON_PASSWORD` 建立密碼檔。
- 建議直接使用 **MQTT Explorer**：
  - Host：`localhost`
  - Port：`1883`
  - Username：`admin`
  - Password：`COMMON_PASSWORD`

### RabbitMQ

本專案 `task init` 會嘗試建立預設使用者 `admin`（若已存在則更新密碼）。

- 建議直接使用 **RabbitMQ Management (Web)**：http://localhost:15672
- 登入資訊：`admin` / `COMMON_PASSWORD`
- AMQP 連線資訊（給應用程式）：`localhost:5672`

### Keycloak

- 管理入口：http://localhost:8180
- 帳號：`admin`
- 密碼：`COMMON_PASSWORD`

### Uptime Kuma / Seq

- Uptime Kuma 首次需在 UI 建立自己的管理帳號。
- Seq 首次管理員密碼由 `SEQ_FIRSTRUN_ADMINPASSWORD=${COMMON_PASSWORD}` 設定。首次登入時 Seq 會要求變更密碼，之後以新密碼登入。

## 4. 帳密與安全建議

- 請勿將 `.env` 與 `secrets/` 內容提交到版本控制。
- **對外 Port 預設只綁定 `127.0.0.1`**（`.env` 的 `BIND_ADDR`），區網其他機器無法連線。多數服務共用同一組密碼，Dozzle、Mailpit、SearXNG 等介面沒有驗證，Uptime Kuma 由第一個連上的人建立管理帳號，因此不建議改成 `0.0.0.0`。若確實需要，`task doctor` 會提出警告。
- 在 Linux 上，Docker 發佈的 Port 不受 `ufw` 規則限制，請以 `BIND_ADDR` 控制對外開放範圍。
- **Dozzle 不直接掛載 `docker.sock`**，而是透過 `dozzle-socket-proxy`。Proxy 只開放讀取容器清單、Log 與事件，拒絕所有寫入操作，且只有 Dozzle 連得到。
- **VS Code 編輯容器 (`vscode-editor`)** 以 root 執行，才能編輯其他服務 UID 擁有的 Volume 檔案；只保留 `CHOWN`、`DAC_OVERRIDE`、`FOWNER` 三個 Capability，並禁止提權。`apt-get update` 會因 `setgroups` 被拒而失敗，因此無法在容器內安裝映像未內建的套件。
- `task backup` 產生的備份目錄只有擁有者可讀取，且不包含明文密碼的 `rabbitmq.conf` 與 Mosquitto `passwd`。還原後執行 `task init` 會重建 `rabbitmq.conf`；Mosquitto 的 `passwd` 由容器啟動時的 entrypoint 產生。
- 若要更換共用密碼：
  1. 修改 `.env` 的 `COMMON_PASSWORD`
  2. 更新 `secrets/common_password.txt`
  3. `task down && task up`
  > 這只會更新設定，**不會**更新已寫入 Volume 的帳密。SQL Server `sa`、Elasticsearch `elastic`、Keycloak、Seq、RabbitMQ、Uptime Kuma 的既有帳密，需要在各服務內另外修改，或清除該服務的資料後重新初始化。
- 變更後若服務仍登入失敗，先 `task restart SERVICE=<service-name>` 再測試。
- 若遇到服務資料卷權限錯誤（例如 RabbitMQ/Mosquitto/SQL Server 啟動異常），先執行：
  - `docker compose run --rm init-permissions`
  - `task restart S=<service-name>`
- 若遇到 `entrypoint.sh` / `*.conf` 遺失（例如 purge 後），執行 `task init` 會從 `scripts/templates/` 自動重建到 `volumes/config/`。

## 5. 建議使用順序

1. 先開 `http://localhost:3001`（Uptime Kuma）看服務是否可達。
2. 再開 `http://localhost:8280`（Dozzle）看是否有錯誤日誌。
3. 依需求進入目標服務（例如 SQL、Redis、RabbitMQ 管理介面）。
4. 若遇到問題，回到 [疑難排解](./troubleshooting.md)。

## 6. 進階（CLI）

> 本節提供進階維運指令；若只需日常使用，優先依上方 GUI/工具流程操作。

### SQL Server：快速查詢

```bash
docker exec sql-server /opt/mssql-tools18/bin/sqlcmd -S 127.0.0.1 -U sa -P "$(cat secrets/common_password.txt)" -C -Q "SELECT @@VERSION"
docker exec sql-server /opt/mssql-tools18/bin/sqlcmd -S 127.0.0.1 -U sa -P "$(cat secrets/common_password.txt)" -C -Q "SELECT name FROM sys.databases"
```

### Oracle：SQL*Plus 與執行 SQL 檔

進入 Container 使用 SQL*Plus。

```bash
docker exec -it oracle sqlplus / as sysdba
```

以 `/ as sysdba` 登入後位於 CDB root（`CDB$ROOT`）。在這裡建立的使用者屬於 common user，名稱必須以 `C##` 開頭，否則會出現 `ORA-65096`。一般使用者與應用 Schema 請建在 `FREEPDB1`，登入後先切換 Container。

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
SHOW CON_NAME
```

已在 `FREEPDB1` 建立的一般帳號，可直接連線到 PDB Service。

```bash
docker exec -it oracle sqlplus <user>/<password>@//localhost:1521/FREEPDB1
```

從 Host 執行既有的 `.sql` 檔。不加 `-t` 讓導向的 stdin 直接送進 SQL*Plus；`-l` 讓登入失敗時直接結束，不停在帳號密碼提示。`<login>` 可為 `/ as sysdba` 或 `<user>/<password>@//localhost:1521/FREEPDB1`。

```bash
docker exec -i oracle sqlplus -s -l <login> < script.sql
```

> 以 stdin 送入時，SQL*Plus 不知道腳本所在目錄，檔案內以 `@@` 引用的相對路徑會以 Container 內的工作目錄解析，找不到檔案時出現 `SP2-0310: unable to open file`。有引用其他檔案的腳本，請移除 `@@` 那一行與中途的 `EXIT`，在 Host 將各檔依執行順序串接後再送入。

```bash
cat main.sql sub.sql | docker exec -i oracle sqlplus -s -l <login>
```

歸零重建資料庫。這會清空 `oradata` 內的所有資料檔，下次啟動時由 `init-permissions` 重新建立目錄並建庫。

```bash
task down S=oracle
sudo rm -rf datastores/oracle/volumes/oradata
task lab:up G=oracle
```

### Redis：連線與檢查

```bash
docker exec redis redis-cli --no-auth-warning -a "$(cat secrets/common_password.txt)" ping
docker exec redis redis-cli --no-auth-warning -a "$(cat secrets/common_password.txt)" info server
```

### Elasticsearch / Kibana：健康與索引概覽

```bash
docker exec elasticsearch curl -s -u elastic:"$(cat secrets/common_password.txt)" http://localhost:9200/_cluster/health?pretty
docker exec elasticsearch curl -s -u elastic:"$(cat secrets/common_password.txt)" http://localhost:9200/_cat/indices?v
```

### Mosquitto：發佈/訂閱測試

```bash
docker exec mosquitto sh -c 'mosquitto_sub -h 127.0.0.1 -p 1883 -u admin -P "$(cat /run/secrets/mq_password)" -t demo/test -C 1 > /tmp/mqtt.out & sleep 1; mosquitto_pub -h 127.0.0.1 -p 1883 -u admin -P "$(cat /run/secrets/mq_password)" -t demo/test -m hello; wait; cat /tmp/mqtt.out'
```

### RabbitMQ：重建/更新 admin 帳號（必要時）

```bash
docker exec rabbitmq rabbitmqctl add_user admin "$(cat secrets/common_password.txt)" || docker exec rabbitmq rabbitmqctl change_password admin "$(cat secrets/common_password.txt)"
docker exec rabbitmq rabbitmqctl set_user_tags admin administrator
docker exec rabbitmq rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
docker exec rabbitmq rabbitmqctl list_queues
```
