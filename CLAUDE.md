# ASIN_search_dev

FBA を使う個人輸入の仕入れ調査を効率化するため、Amazon.co.jp の商品リサーチを自動化する。要件の正本は `plan.md`（シーケンス図は `docs/SQ/`、クラス設計は `docs/CLS/`）。

## 流れ（plan.md より）

1. DB の sellerID → Keepa で出品 ASIN を取得
2. ASIN → SP-API でマスタ情報（URL・重量・画像）を取得
3. 商品画像 → Cloud Vision で仕入れ先候補を検索（CN リージョンは Cloud Vision 不可 → Tencent Cloud を検討）
4. Keepa で売れ行きを計算して DB に保存
5. 人が spreadsheet（GAS）で価格更新と仕入れ判定を入力

本番構成の想定は Cloud SQL + Cloud Functions + Cloud Storage。

## 技術スタック

- Python 3.11、依存は uv（`pyproject.toml`・`uv.lock`）。追加は `uv add <pkg>`
- コードは `programms/`（DDD 風: application / domain / infrastructure / user_interface）
- 外部: Keepa（`KEEPA_API_KEY`）、SP-API（`.env`）、Cloud Vision（gcloud 認証）、tccli（Tencent Cloud）
- MCP: keepa・perplexity・github ほか共通のもの

## DB

開発ではローカル MySQL（compose の `mysql` サービス）だけを使う。接続情報は環境変数 `MYSQL_HOST`・`MYSQL_PORT`・`MYSQL_USER`・`MYSQL_PASSWORD`・`MYSQL_DATABASE`。スキーマは `programms/database/DB.sql`。Cloud SQL には繋がない。

## テスト

unittest。各テストファイルを直接実行する（test ディレクトリに `__init__.py` が無いので discover は使えない）:

```bash
for f in $(find programms/test/unit -name 'test_*.py'); do uv run python "$f"; done
```

`programms/test/api_behavior/` は実 API を叩くので、鍵と費用に注意して手動で走らせる。

## 注意

- `.env`（SP-API の鍵）は読まない・コミットしない。
- 既知の不具合: `test_detail_info.py` が `DomainService(MockRepoForEc)` を呼ぶが、`DomainService.__init__` は引数を取らず失敗する。
