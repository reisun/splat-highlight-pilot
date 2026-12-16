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

> **前提**: [splatoon-battle-analyzer](https://github.com/reisun/splatoon-battle-analyzer)（port 8020）を先に起動する。analyzer 側で Gemini API と Cloudflare Workers AI の認証設定が必要。両サービスで入力動画・結果を共有する `shared_splatoon-battle-analyzer_splat-highlight-pilot_media` を使用する。

両サービスは同じ Docker Engine 上の外部ボリュームを `/shared-data` にマウントします。
新規構築では初回起動前に一度だけ作成します。既存の `shared-data` を引き続き使う場合は作成を省略し、両方の `.env` に `SPLAT_SHARED_VOLUME=shared-data` を設定してください。
名前を変えてもデータは移行されません。開発用・本番用ともに、連携する二つのサービスの設定をそろえてください。

```bash
# 初回のみ（既存ボリュームを利用する場合は省略）
docker volume create \
  --label local.vmm.volume.scope=shared \
  --label local.vmm.volume.projects=splatoon-battle-analyzer,splat-highlight-pilot \
  --label local.vmm.volume.services=splatoon-battle-analyzer/app,splat-highlight-pilot/api \
  shared_splatoon-battle-analyzer_splat-highlight-pilot_media

# 1. 依存サービスを先に起動（未起動の場合）
cd ../splatoon-battle-analyzer && docker compose up -d && cd -

# 2. 本サービスを起動
test -f .env || cp .env.example .env
docker compose up -d
curl http://localhost:8030/health
```

## WebUI

`web/` ディレクトリに React + Vite で構築されたフロントエンドがある。
GitHub Pages にデプロイして使用する。API は Cloudflare の名前付きトンネルを使い、固定 URL `https://splat-highlight-pilot.reisun.dev` で公開する。Caddy は使用しない。

Pages は起動時に同じディレクトリの `config.json` をキャッシュせず読み込み、
`apiBaseUrl` を HTTP、WebSocket、ダウンロードに共通で使用する。
本番で設定がない場合は画面にエラーを表示する。ローカル開発は従来の
`VITE_API_BASE_URL` または同一 origin にフォールバックする。

トンネルは `python3 ../web-publishing/scripts/named-tunnels.py start splat-highlight-pilot` で起動する。
Pages の `deploy-pages.yml` は固定 URL を既定値として `config.json` を生成する。
通常のデプロイにはリポジトリ変数や専用 PAT は不要。
手動デプロイ時だけ `workflow_dispatch` の `api_base_url` で接続先を上書きできる。
設定例は `web/public/config.json.example` を参照。生成された `config.json` はコミットしない。

トンネルの接続先は `http://api:8000`、公開ヘルスチェックは `https://splat-highlight-pilot.reisun.dev/health`。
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

### E2E テスト動画

試合分割とハイライト検出の E2E テストに使う動画は、アクセス権を管理したクラウドストレージなど、Git の外で保管します。実行する人が必要な動画を手動で取得するか、テスト条件に合う動画を新たに収集します。

1. [E2E スクリプト](e2e_tests/e2e_test.py) の `TEST_CASES` で、必要なファイル名、試合数、試合形式を確認します。
2. 動画を指定された名前で `e2e_tests/data/` に配置します。新しく収集する場合も同じテスト条件を満たす動画を選びます。
3. 対象とする開発用 API の起動後、`httpx` と `websockets` が使える Python 環境で、リポジトリのルートから `python e2e_tests/e2e_test.py` を実行します。結果は `e2e_tests/results/` に出力されます。

動画とテスト結果は Git の除外対象です。ローカルの動画を整理する前に、必要な動画を保管先から再取得できるか、同じテスト条件で再収集できるかを確認してください。

## 関連プロジェクト

- [splatoon-battle-analyzer](https://github.com/reisun/splatoon-battle-analyzer) - 試合動画のフレーム解析・ハイライト検出

## License

MIT License

本プロジェクトのソースコードは MIT License で提供されます。
動画クリッピングに使用する FFmpeg は LGPL/GPL でライセンスされた独立したソフトウェアであり、Docker イメージ内にバイナリとして同梱されます。詳細は [FFmpeg License](https://ffmpeg.org/legal.html) を参照してください。

## 固定 URL の運用

Compose サービス名は `named-tunnel`。名前付き Cloudflare Tunnel へ接続する。
サービス専用の接続用トークンを読み取り専用ファイルで渡し、初期設定用 Cloudflare API トークンや GitHub 認証はコンテナへ渡さない。
API とトンネルの両方が起動していれば固定 URL へ接続できる。再起動で URL は変わらず、起動時の Pages 同期・常時監視・周期同期は行わない。
`restart: "no"` を維持し、停止中のサービスを自動起動しない。

```bash
# 本サービスの API と名前付きトンネルを明示的に起動
python3 ../web-publishing/scripts/named-tunnels.py start splat-highlight-pilot
# トンネルだけ停止（API・データ volume は維持）
python3 ../web-publishing/scripts/named-tunnels.py stop splat-highlight-pilot
# 公開ヘルスチェック後、Pages の再デプロイを明示的に要求する場合だけ実行
python3 ../web-publishing/scripts/named-tunnels.py sync splat-highlight-pilot
```

接続用認証の準備・更新と障害対応は `../web-publishing/README.md` と同リポジトリの `docs/security-auth.md` を参照する。
初期設定用 API トークンの期限切れは作成済みトンネルの接続に影響しない。新しいトンネルや DNS の設定変更時には有効な API トークンが必要。
