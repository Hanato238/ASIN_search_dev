# SETUP

コンテナは `../.container/base.yml` を extends しているので、このリポジトリは workspace 直下に置く（submodule として配置済み）。

## 1. ホスト（初回だけ）

1. GitHub で ASIN_search_dev だけに絞った fine-grained PAT を作る（Issues: Read and write、Metadata: Read）。
2. ホストのユーザー環境変数に設定する:
   ```powershell
   [Environment]::SetEnvironmentVariable('GITHUB_MCP_PAT_ASIN_SEARCH_DEV', '<PAT>', 'User')
   ```
3. Tencent Cloud を使うなら `TENCENTCLOUD_SECRET_ID`・`TENCENTCLOUD_SECRET_KEY` も同様に設定する（無ければコンテナに入らないだけ）。
4. `KEEPA_API_KEY`・`PERPLEXITY_API_KEY`・`GCP_PROJECT_ID` は既存のものがそのまま入る。
5. 新しいターミナルを開いて（環境変数を読み直すため）`cd ASIN_search_dev; llm`。

環境変数を変えたら `llm -Rebuild`。

## 2. コンテナ内（初回だけ）

```bash
uv sync                                   # .venv を作る（Python 3.11）
gcloud auth login --no-launch-browser     # 表示された URL をホストのブラウザで開く
gcloud config set project "$GCP_PROJECT_ID"
```

SP-API の鍵はリポジトリ直下の `.env` に置く（git 管理外。Claude からは読めない設定）:

```
LWA_APP_ID=...
LWA_CLIENT_SECRET=...
REFRESH_TOKEN=...
SP_API_DEFAULT_MARKETPLACE=JP
```

## ローカル MySQL

- compose の `mysql` サービス（mysql:8.0）。コンテナ内から `mysql -h mysql -u asin -pasinpass asin_search`。
- 初回起動時に `programms/database/DB.sql` でテーブルを作る。作り直すときはホストで
  `docker compose -f .devcontainer/docker-compose.yml down -v` してから `llm`。
