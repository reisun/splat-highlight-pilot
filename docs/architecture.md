# アーキテクチャ設計書

## 概要

splat-highlight-pilot は、スプラトゥーン試合動画のハイライト自動切り出しを行うオーケストレーターサービス。
analyzer（ハイライト検出）と内蔵 FFmpeg クリッピングを組み合わせて動作する。

## システム構成

```
[Web UI]                   <- React + TypeScript + Vite (GitHub Pages)
   |
   |  HTTPS / WSS (runtime config.json)
   v
[Cloudflare Named Tunnel: splat-highlight-pilot.reisun.dev]
   |  HTTP / WS
   v
[orchestrator :8030]       <- splat-highlight-pilot (FastAPI + FFmpeg)
   |
   |  HTTP (Docker network / host.docker.internal 経由)
   v
[analyzer :8020]
(splatoon-battle-analyzer)
```

## サービス一覧

| サービス | ポート | リポジトリ | 役割 |
|---|---|---|---|
| orchestrator | 8030 (外部) / 8000 (内部) | splat-highlight-pilot | パイプライン制御 + 動画クリッピング |
| analyzer | 8020 (外部) / 8000 (内部) | splatoon-battle-analyzer | ハイライト区間検出 |
| Web UI | GitHub Pages | splat-highlight-pilot/web | ユーザーインターフェース |

## ネットワーク

- 各サービスは独立した docker-compose で起動し、`host.docker.internal` 経由で通信
- Web UI は `config.json` の `apiBaseUrl` から固定 URL の名前付きトンネル経由で orchestrator にアクセス
- Pages workflow は追跡済みの固定 URL `https://splat-highlight-pilot.reisun.dev` を既定値として runtime config を生成する。手動実行時だけ `api_base_url` で上書き可能
- トンネル再起動時の Pages 同期は不要。トンネルにはサービス専用の接続用トークンのみを渡し、GitHub 認証や初期設定用 API トークンは渡さない
- Caddy の外部ネットワークは使用しない。トンネルは API の Compose ネットワークに参加する
- API が Pages origin の CORS を許可する。WebSocket アップロードと HTTP ポーリングを使用する

## 共有ボリューム

```
shared_splatoon-battle-analyzer_splat-highlight-pilot_media (Docker volume)
+-- uploads/                     <- アップロード動画（処理後削除）
|   +-- {job_id}_{filename}      <- 一時ファイル
+-- results/                     <- 成果物
    +-- {job_id}.zip             <- マルチマッチハイライト zip（v0.4.0〜）
    +-- {job_id}.mp4             <- 旧形式：単一ハイライトクリップ動画（後方互換）
    +-- {job_id}_analysis.json   <- 旧形式：分析データ（後方互換）
```

zip 内構造（デフォルト: 統合モード）:

```
highlight.mp4              <- 全試合のハイライトを1本に結合（ハイライト0件時は省略）
analysis/
  match.json               <- 試合境界情報（match_number, start/end_seconds, duration_type, knockout）
  analysis-match-1.json    <- 試合1の分析データ（ハイライト有無に関わらず全試合分出力）
  analysis-match-2.json    <- 試合2の分析データ
  ...
```

zip 内構造（per_match=true: 試合別モード）:

```
highlight-match-1.mp4      <- 試合1のハイライト（ハイライト0件の試合は省略）
highlight-match-2.mp4      <- 試合2のハイライト
analysis/
  match.json               <- 試合境界情報
  analysis-match-1.json    <- 試合1の分析データ（ハイライト有無に関わらず全試合分出力）
  analysis-match-2.json    <- 試合2の分析データ
  ...
```

### ボリュームマウント設定

各サービスの docker-compose.yml で同一ボリュームをマウントする必要がある:

```yaml
# orchestrator (splat-highlight-pilot)
volumes:
  - shared-data:/shared-data

# analyzer (splatoon-battle-analyzer)
volumes:
  - shared-data:/shared-data
```

両サービスは同じ Docker Engine 上の外部ボリュームを `/shared-data` にマウントします。
新規構築では初回起動前に一度だけ作成します。既存の `shared-data` を引き続き使う場合は作成を省略し、両方の `.env` に `SPLAT_SHARED_VOLUME=shared-data` を設定してください。
名前を変えてもデータは移行されません。開発用・本番用ともに、連携する二つのサービスの設定をそろえてください。

```bash
docker volume create \
  --label local.vmm.volume.scope=shared \
  --label local.vmm.volume.projects=splatoon-battle-analyzer,splat-highlight-pilot \
  --label local.vmm.volume.services=splatoon-battle-analyzer/app,splat-highlight-pilot/api \
  shared_splatoon-battle-analyzer_splat-highlight-pilot_media
```

## データフロー

```
1.  [Web UI] ---(WebSocket /ws/upload)---> [orchestrator]
2.  [Web UI] ---(バイナリチャンク送信)---> [orchestrator]
3.  [orchestrator] ---(write file)---> /shared-data/uploads/{job_id}_{filename}
4.  [orchestrator] ---(job_created + close)---> [Web UI]
5.  [Web UI] ---(GET /jobs/{job_id} ポーリング)---> [orchestrator]
6.  [orchestrator] ---(POST /analyze/matches/scan/jobs)---> [analyzer]  (マッチスキャン)
7.  [orchestrator] ---(GET /analyze/matches/scan/jobs/{id} ポーリング)---> [analyzer]
8.  [analyzer] ---(完了: マッチ境界リスト)---> [orchestrator]
9.  [orchestrator] ---(マッチごとに POST /analyze/highlights/jobs)---> [analyzer]  (ハイライト分析)
10. [orchestrator] ---(GET /analyze/highlights/jobs/{id} ポーリング)---> [analyzer]
11. [analyzer] ---(完了: highlights + frames)---> [orchestrator]
12. [orchestrator] ---(マッチごとに FFmpeg clip)---> /shared-data/results/{job_id}/match_N/
13. [orchestrator] ---(zip build)---> /shared-data/results/{job_id}.zip
14. [orchestrator] ---(delete)---> 一時ファイル（uploads, match dirs）
15. [Web UI] ---(GET /download/{job_id})---> [orchestrator]  (zip or mp4)
```

### パイプライン詳細

バックグラウンドパイプライン（`_run_pipeline`）の処理順序:

1. フェーズを `scanning` に設定
2. analyzer のマッチスキャンAPI（`POST /analyze/matches/scan/jobs`）を呼び出し
3. スキャンジョブの完了をポーリングで待機（`GET /analyze/matches/scan/jobs/{id}`、3秒間隔）
4. スキャン進捗（frames_done/frames_total）をジョブストアに反映
5. マッチが検出されない場合はジョブを `failed` にして終了
6. 検出されたマッチごとに以下を順次実行:
   a. フェーズを `analyzing` に設定、match_progress を更新（N/M）
   b. 試合終了時刻（end）の計算: `start + duration_seconds` を基本とし、次の試合がある場合は `min(start + duration_seconds, 次の試合の start_seconds)` に切り詰める（KO早期終了時に余分な映像を含めないため）
   c. analyzer の非同期ジョブAPI（`POST /analyze/highlights/jobs`）を `start`/`end` 付きで呼び出し
   d. analyzer ジョブの完了をポーリングで待機
   e. ハイライト区間と分析データを蓄積
7. フェーズを `clipping` に設定
   - `per_match=false`（デフォルト）: 全試合のハイライト区間をまとめて1回のクリッピング（イントロは先頭に1回）
   - `per_match=true`: 試合ごとに個別クリッピング（各試合にイントロ付き）
8. 成果物を zip にまとめる
8. フェーズを `completed` に設定、`download_url` を設定
9. 一時ファイル（アップロード、マッチディレクトリ）を削除

## ジョブストア

`app/job_store.py` のジョブストアはメモリ上の状態を `/shared-data/.state/jobs.json` に原子的に保存し、起動時に復元する。排他所有権と復旧記録は [受付設計](admission.md) を参照。

- スレッドセーフ（`threading.Lock` で排他制御）
- ジョブは UUID で管理
- フェーズ遷移: `uploading` -> `scanning` -> `analyzing` -> `clipping` -> `completed` / `failed`
- マッチ進捗（current_match/total_matches）を追跡
- analyzer の進捗（stage, frames_done 等）をリアルタイムに更新

## 自動クリーンアップ

- lifespanで起動時照合と15秒ごとの中断復旧、定期クリーンアップを開始する
- 実行中または復旧待ちの記録がある間はファイルの期限削除を停止する
- `CLEANUP_INTERVAL`（デフォルト 3600 秒 = 1時間）ごとに実行
- `CLEANUP_MAX_AGE`（デフォルト 3600 秒 = 1時間）より古い完了済みジョブを削除
- ジョブストアからの削除と、関連ファイル（mp4, analysis JSON）の物理削除を行う

## 環境変数

| 変数名 | デフォルト | 説明 |
|---|---|---|
| ANALYZER_URL | http://analyzer:8000 | analyzer サービスの URL |
| SHARED_DATA_DIR | /shared-data | 共有ボリュームのパス |
| HTTP_TIMEOUT | 300 | 外部サービスへのタイムアウト（秒） |
| API_HOST | 0.0.0.0 | API リッスンホスト |
| API_PORT | 8000 | API リッスンポート |
| CLEANUP_INTERVAL | 3600 | クリーンアップ実行間隔（秒） |
| CLEANUP_MAX_AGE | 3600 | ジョブの最大保持時間（秒） |

## 設計方針

### 非同期パイプライン

- WebSocketの開始メッセージを検証し、空きの場合だけreadyを返す。アップロード完了後にjob_idを返す
- パイプラインはバックグラウンドタスクとして非同期実行
- クライアントは REST API でポーリングして進捗・結果を取得
- analyzer は非同期ジョブAPI を使用し、ポーリングで完了を待機
- クリッピングは内蔵 FFmpeg でスレッドプールにて実行

### 疎結合

- analyzer の API 仕様は開発中のため、レスポンスモデルで `extra = "allow"` を設定
- analyzer のエラーは RuntimeError としてラップし、ジョブを failed 状態に遷移
- クリッピングのエラーは ClipError として伝播
- analyzer の URL は環境変数で設定可能

### エラーハンドリング

- パイプライン中の例外 -> ジョブを `failed` 状態にしてエラーメッセージを記録
- 外部サービス接続エラー -> RuntimeError として伝播
- マッチ未検出 -> ジョブを `failed` 状態にして "No matches detected" を記録
- ハイライト未検出（マッチ内） -> そのマッチのクリッピングをスキップ
- ジョブ未存在 -> 404 Not Found

### 一時ファイル管理

- アップロード動画は `{job_id}_{filename}` で保存（衝突回避）
- パイプライン終了後、別サービスの実処理終了を確認してからアップロード一時ファイルを削除。状態不明・解析継続中は保持する
- 結果ファイル（zip, mp4, JSON）は自動クリーンアップで期限切れ後に削除
