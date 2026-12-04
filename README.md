# Splat Highlight Pilot

スプラトゥーン試合動画からハイライトを自動切り出しするサービス。
analyzer（ハイライト検出）と内蔵 FFmpeg クリッピングを組み合わせて動作する。

## アーキテクチャ

```
WebUI (React + Vite)
  |
  | WebSocket upload
  v
Orchestrator (FastAPI, port 8030)
  |
  +---> splatoon-battle-analyzer  ... ハイライト検出
  |       +---> Gemini API / Cloudflare Workers AI ... 画像解析
  |
  +---> FFmpeg (内蔵)             ... 動画クリッピング
  |
  v
ハイライト動画 + 分析結果JSON
```

1. ユーザーが WebUI から動画をアップロード（WebSocket）
2. オーケストレーターがジョブを作成し、analyzer にハイライト検出を依頼
3. 検出結果をもとに内蔵 FFmpeg で動画をクリッピング
4. ユーザーがハイライト動画と分析結果 JSON をダウンロード

動画は15GB（15,000,000,000バイト）まで。同時に受け付けるのはアップロードから結果保存まで1件で、処理中は待機チケットを発行せず再アクセスを案内する。アップロード時間は最大1時間。詳細は [受付・復旧設計](docs/admission.md) と [アップロード制限](docs/upload-policy.md) を参照。

## 技術スタック

- Python 3.12 + FastAPI + httpx
- FFmpeg（動画クリッピング、コンテナ内蔵）
- React + Vite（フロントエンド）
- Docker / Docker Compose
- pytest + ruff（テスト / リント）

## Quick Start

> **前提**: [splatoon-battle-analyzer](https://github.com/reisun/splatoon-battle-analyzer)（port 8020）を先に起動する。analyzer 側で Gemini API と Cloudflare Workers AI の認証設定が必要。両サービスで入力動画・結果を共有する `shared-data` volume を使用する。

```bash
# 1. 依存サービスを先に起動（未起動の場合）
cd ../splatoon-battle-analyzer && docker compose up -d && cd -

# 2. 本サービスを起動
cp .env.example .env
docker compose up -d
curl http://localhost:8030/health
```

## WebUI

`web/` ディレクトリに React + Vite で構築されたフロントエンドがある。
GitHub Pages にデプロイして使用する。API は Cloudflare Quick Tunnel から公開し、Caddy は使用しない。

Pages は起動時に同じディレクトリの `config.json` をキャッシュせず読み込み、
`apiBaseUrl` を HTTP、WebSocket、ダウンロードに共通で使用する。
本番で設定がない場合は画面にエラーを表示する。ローカル開発は従来の
`VITE_API_BASE_URL` または同一 origin にフォールバックする。

トンネル起動・URL 検出は `../web-publishing/scripts/quick-tunnels.py start splat-highlight-pilot` から実行する。
検出した HTTPS origin をリポジトリ変数 `QUICK_TUNNEL_URL` に設定して
`deploy-pages.yml` を `workflow_dispatch`（`api_base_url` に同じ URL を指定）で再実行すると、Pages 用
`config.json` が生成される。URL 更新でソースのコミットは不要。
手動設定例は `web/public/config.json.example` を参照。

Quick Tunnel の接続先は `http://api:8000`、ヘルスチェックは `/health`。
動画アップロードは WebSocket、進捗表示は HTTP ポーリングを使用し、SSE は使用しない。
API の CORS は `https://reisun.github.io` とローカル開発 origin を許可する。
起動スクリプトは `docker-compose.prod.yml` と `../web-publishing/tunnels/splat-highlight-pilot.yml` を組み合わせる。
API のホストポート 8030 はローカル接続専用。外部ネットワークの override は不要。analyzer の接続先と共有データ volume は従来どおり必要。

## API エンドポイント

| メソッド | パス | 説明 |
|---------|------|------|
| GET | `/health` | ヘルスチェック（analyzer の接続状態を含む） |
| GET | `/processing` | 永続記録と実処理状態の照合 |
| WebSocket | `/ws/upload` | 動画アップロード。完了後にジョブを自動開始 |
| GET | `/jobs/{job_id}` | ジョブの状態取得 |
| GET | `/download/{job_id}` | ハイライト動画のダウンロード |
| GET | `/download/{job_id}/analysis` | 分析結果 JSON のダウンロード |

## 依存サービス

本サービスは以下の外部サービスと連携して動作する（動画クリッピングは FFmpeg で内蔵済み）。

| サービス | 役割 |
|---------|------|
| [splatoon-battle-analyzer](https://github.com/reisun/splatoon-battle-analyzer) | ハイライト検出 API |

接続先は環境変数 `ANALYZER_URL` で設定する（`.env.example` を参照）。analyzer は Gemini API と Cloudflare Workers AI に直接接続する。Agent Gateway や共有 LLM ネットワークへの依存はない。

## テスト

Docker 内で一括実行:

```bash
docker compose exec api sh -c "ruff check . && ruff format --check . && pytest"
```

## 関連プロジェクト

- [splatoon-battle-analyzer](https://github.com/reisun/splatoon-battle-analyzer) - 試合動画のフレーム解析・ハイライト検出

## License

MIT License

本プロジェクトのソースコードは MIT License で提供されます。
動画クリッピングに使用する FFmpeg は LGPL/GPL でライセンスされた独立したソフトウェアであり、Docker イメージ内にバイナリとして同梱されます。詳細は [FFmpeg License](https://ffmpeg.org/legal.html) を参照してください。

## コンテナ起動時の自動同期

共通トンネル設定の反映後は、API と `quick-tunnel` を Docker Desktop などから起動すると、トンネルコンテナの起動処理が一度だけ公開 URL を取得し、API の疎通確認後に Pages の接続先を更新して再デプロイを要求する。`docker start` / `docker restart` も同じ動作となる。API だけを起動してもトンネルは起動しない。

常時監視・周期的な URL 同期は行わない。起動時の同期失敗時はトンネルを継続し、手動同期またはトンネル再起動で再試行する。Pages のデプロイ完了後に画面を再読み込みする。

```bash
# 起動済みトンネルの同期を手動で再試行
python3 ../web-publishing/scripts/quick-tunnels.py sync splat-highlight-pilot
```

共通イメージの反映・読み取り専用 gh 認証・起動ログの確認方法は、`../web-publishing/README.md` を参照する。
