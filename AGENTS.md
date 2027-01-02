# AGENTS.md — Uptime Kuma v2-slim（Synology DS718+）

## 1. 專案範圍與目錄邊界
- **專案類型**：Synology DS718+（2GB RAM、純 HDD、Tailscale）Uptime Kuma 容器包裝與 GHCR 多架構映像發布 Repo（預設監聽 `3001`）
- **核心檔案與單一真相來源（SSOT）**：
  - `Dockerfile`：基於 `ghcr.io/louislam/uptime-kuma:2-slim`，預設 `TZ=Asia/Taipei`、`NODE_OPTIONS=--max-old-space-size=192`、`HEALTHCHECK` 對齊 HDD 初次建庫時間
  - `docker-compose.yml`：資源限制（`mem_limit: 256m`、`memswap_limit: 384m`、`cpu_shares: 512`）、`./data:/app/data` 本機掛載與 `host.docker.internal:host-gateway`
  - `synology-docker-config.json`：Synology 匯入設定（環境變數集合須與 `docker-compose.yml` 一致）
  - `.env.example`：環境變數範本
  - `.dockerignore`：排除 `.git`、`.github`、`.env`、`data`、`tests`、`docker-compose.yml`、`synology-docker-config.json`
  - `tests/test_configs.py`：設定檔、Dockerfile、`.dockerignore`、Synology JSON 與 Workflow 一致性測試
- **嚴禁提交檔案**：`.env`（排除 `.env.example` / `.env.sample` / `.env.template`）、`data/*`（僅保留 `data/.gitkeep`）、`*.db`／`*.sqlite\d*`（含 `-shm`／`-wal`／`-journal`）、`*.pem`、`*.key`、`cookies.txt`、`allcookie.txt`

## 2. 架構與安全不變量
- SQLite 資料庫 `./data:/app/data` **不可**掛載至 NFS，必須維持 NAS 本機儲存池。
- `NODE_OPTIONS=--max-old-space-size=192` 須配合 `mem_limit: 256m` 避免 DS718+ 發生 HDD Swap。
- `.github/workflows/docker-publish.yml` 內所有 Action 必須鎖定 40-char 小寫 SHA；`pull_request` 僅執行 `verify` 與 `smoke`，不執行 GHCR 發布。
- 異動設定或探針行為時，須同步更新 [docs/feature-map/nas-ops.md](docs/feature-map/nas-ops.md)。

## 3. 跨平台一鍵驗收指令
- **敏感檔檢查（零憑證入庫）**：
  ```bash
  python3 - <<'PY'
  import os, re, subprocess, sys
  raw = subprocess.check_output(["git", "ls-files", "-z"]).decode("utf-8", errors="surrogateescape")
  files = [f for f in raw.split("\0") if f]
  allow_env_re = re.compile(r"(^|/)\.env\.(example|sample|template)$")
  deny_env_re = re.compile(r"(^|/)\.env(\.|$)")
  deny_ext_re = re.compile(r"\.(pem|key|db|sqlite\d*)(-(shm|wal|journal))?$")
  bad = [f for f in files if (fn := f.replace("\\", "/").lower()) and ((deny_env_re.search(fn) and not allow_env_re.search(fn)) or os.path.basename(fn) in {"cookies.txt", "allcookie.txt"} or deny_ext_re.search(fn) or (fn.startswith("data/") and fn != "data/.gitkeep"))]
  sys.exit(f"Sensitive files: {sorted(bad)}") if bad else print("OK: 0 sensitive files")
  PY
  ```
- **語法與設定單元測試**（與 CI `verify` job 相同）：
  `python3 -m compileall -q tests && python3 -m unittest discover -s tests -v`
- **容器煙霧測試**（於 CI `smoke` job 自動執行）：建置本機測試映像並確認 `/app/extra/healthcheck` 通過且 `http://127.0.0.1:13001/` 回傳 `200`。

## 4. 已知踩坑與回歸清單
- 修改 `docker-compose.yml` 的 `environment` 清單時，必須同步更新 `synology-docker-config.json` 與 `.env.example`。
- 禁止在 `.github/workflows/docker-publish.yml` 的 `smoke` 階段改寫或影響多架構 `build` / `merge` 邏輯。

## 5. 人機權責邊界
- **Agent 可自主執行**：維護 Dockerfile／Compose／測試／CI `verify` 檢查與文件，執行本地驗證與遠端 CI 追綠、產出 30 秒證據卡。
- **必須由老闆決策**：合併 PR 至 `main`、推送版本標籤（`v*`）觸發 GHCR 發布、調整 NAS 實機 `.env` 與監控規則。
