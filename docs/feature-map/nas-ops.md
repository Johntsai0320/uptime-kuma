# NAS 維運 Feature Map — Uptime Kuma

本文件定義 Uptime Kuma 容器之核心功能、監控探針與 CI 驗收判準。

## 1. 核心服務與不變量對照

| 功能 / 檢核項 | 檔案 / 端點（SSOT） | 預期行為與不變量 | 對應驗證方式 |
| --- | --- | --- | --- |
| 映像基礎與記憶體上限 | `Dockerfile` + `docker-compose.yml` | 基於 `ghcr.io/louislam/uptime-kuma:2-slim`、`TZ=Asia/Taipei`、`NODE_OPTIONS=--max-old-space-size=192`、`mem_limit: 256m`、`memswap_limit: 384m` | `test_dockerfile_base_and_defaults`、`test_compose_env_example_and_workflow_consistency` |
| Web UI 與健康檢查 | `http://127.0.0.1:3001/`、`/app/extra/healthcheck` | 容器啟動後 `/app/extra/healthcheck` 成功且首頁 HTTP 回傳 `200` | CI `smoke` job |
| 建置隔離 | `.dockerignore` | 排除 `.git`、`.github`、`.env`、`data`、`tests`、`docker-compose.yml`、`synology-docker-config.json` | `test_dockerignore_excludes_runtime_and_repo_files` |
| Synology 匯入一致性 | `synology-docker-config.json` ↔ `docker-compose.yml` | `bridge` 模式、`3001:3001`、`/docker/uptime-kuma/data:/app/data`、環境變數鍵集合完全一致 | `test_synology_docker_config_json`、`test_compose_env_example_and_workflow_consistency` |
| GHCR 多架構發布 | `.github/workflows/docker-publish.yml` | `main` / `v*` 推送才執行 `build`（`amd64` + `arm64`）與 `merge`；PR 僅跑 `verify` 與 `smoke` | CI `verify`、`smoke`（`build`/`merge` 應為 `SKIPPED`） |
| 敏感檔與 SQLite 隔離 | `.gitignore` + CI `verify` | 0 個 `.env`、私鑰、`*.db`／`*.sqlite\d*`（含 `-shm`／`-wal`／`-journal`）或 `data/*` 入庫 | CI `Check for sensitive files` |

## 2. 端口規劃

- `3001`：`uptime-kuma`（避開 `novel:3000`、`homepage:3010`、`LibreTV:8080`、`vaultwarden:8200`、`nginx:8088/8443`）

## 3. 完成判準（Definition of Done）

- `verify`（含 `Check for sensitive files`、`compileall`、`unittest`）與 `smoke` 全綠。
- `pull_request` 上 `build` 與 `merge` 正確顯示 `SKIPPED`。
- 所有 Action 鎖定 40-char SHA。
