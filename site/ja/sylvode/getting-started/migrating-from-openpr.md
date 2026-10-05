---
title: OpenPR からの移行
description: Sylvode の旧名称は OpenPR です。このページでは、名称が変わったもの、変わらない識別子、非推奨期間、競合時のルール、アップグレード手順をまとめています。
---

# OpenPR からの移行

Sylvode の旧名称は **OpenPR** です。製品本体、コマンドラインツール、設定ファイル、compose 変数、MCP リソース URI、リリースアーカイブ、プロトコルヘッダー、付属の Webhook サービスは、現在すべて Sylvode の名称を使用しています。データの移行は不要です。REST API、MCP ツール名、データベースオブジェクト、プラグイン ABI は既存の識別子のままで、データベースやデータディレクトリの名前を変更する必要もありません。

## 互換性の期間

- 以下に挙げる旧名称は**1.x 系列の間はすべて引き続き動作**し、対応する新名称と同じコードパスを通ります。
- **v1.0** 以降、旧名称を使用すると**非推奨警告**が出力されます。警告には旧名称、代替名称、最も早い削除バージョンが記載されます。
- 旧名称の削除は**早くても v2.0** であり、別途承認された削除の決定が必要です。

警告が出る場所：

| 使用した旧名称 | 警告 |
|---|---|
| `mcp-server` の名前で CLI サブコマンドを実行 | プロセスごとに stderr へ 1 行。標準出力はバイト単位で変わりません。 |
| `mcp-server serve` | 警告なし。サービス形態の実行ファイル名は安定したサービスラベルです。 |
| デフォルト探索で `config/openpr.toml` が見つかった場合 | プロセスごとに起動時に `warn` ログを 1 行。`--config <旧パス>` を明示した場合は警告しません。 |
| `OPENPR_*` または `MCP_SERVER_PORT` の compose 変数 | `scripts/start.sh` が変数ごとに stderr へ 1 回通知します。 |
| `openpr://` の MCP リソース URI | レスポンスに `replaced_by` と `earliest_removal: "2.0"` を含む `_meta.deprecation` が付きます。リソース本文は変わらず、list エンドポイントは `sylvode://` の URI のみを返します。 |

警告によって終了コードが変わることはなく、警告の出力に失敗してもコマンドは失敗しません。

## 名称が変わったもの

### 製品のエントリーポイント

| 旧名称 | 新名称 |
|---|---|
| CLI として使う `mcp-server` | `sylvode` |
| `config/openpr.toml`、`config/openpr.compose*.toml`（デフォルト探索） | `config/sylvode.toml`、`config/sylvode.compose*.toml` |
| `OPENPR_BIND_HOST`、`OPENPR_API_PORT`、`OPENPR_FRONTEND_PORT`、`MCP_SERVER_PORT`、`OPENPR_RUNTIME_BASE`、`OPENPR_FRONTEND_DOCKERFILE`、`OPENPR_WEBHOOK_PORT`、`OPENPR_WEBHOOK_IMAGE`、`OPENPR_WEBHOOK_CONFIG`（compose 変数） | `SYLVODE_BIND_HOST`、`SYLVODE_API_PORT`、`SYLVODE_FRONTEND_PORT`、`SYLVODE_MCP_PORT`、`SYLVODE_RUNTIME_BASE`、`SYLVODE_FRONTEND_DOCKERFILE`、`SYLVODE_WEBHOOK_PORT`、`SYLVODE_WEBHOOK_IMAGE`、`SYLVODE_WEBHOOK_CONFIG` |
| `openpr://` の MCP リソース URI | `sylvode://` |
| `openpr-<target>` のリリースアーカイブ | `sylvode-<target>` |
| リポジトリ `https://github.com/openprx/openpr` | `https://github.com/openprx/sylvode` |

関係する環境変数は上記の compose 変数だけです。`api`、`worker`、`mcp-server` は環境変数を一切読まず、すべての設定を TOML 設定ファイルから取得します。Webhook サービス独自の `OPENPR_WEBHOOK_SAFE_MODE` スイッチは compose 変数ではなく、今回の名称変更の対象外です。

### Webhook サービス

| 旧名称 | 新名称 |
|---|---|
| 表示名 OpenPR-Webhook | Sylvode Webhook |
| 実行ファイル `openpr-webhook` | `sylvode-webhook` |
| イメージ `ghcr.io/openprx/openpr-webhook` | `ghcr.io/openprx/sylvode-webhook` |
| 受信署名ヘッダー `x-openpr-signature` | `x-sylvode-signature` |

### プロトコルヘッダー

| 対象 | 新しい識別子 | 互換性 |
|---|---|---|
| MCP から API への帰属ヘッダー | `X-Sylvode-MCP-Tool`、`X-Sylvode-MCP-Surface` | 1.x 系列の間、MCP サーバーは同じ値の `X-OpenPR-MCP-Tool` と `X-OpenPR-MCP-Surface` も送信します。API は両方を受け付けます。 |
| 添付ファイル数のレスポンスヘッダー | `X-Sylvode-Attachment-Count`、`X-Sylvode-Attachment-File-Count` | API は同じ値の `X-OpenPR-Attachment-Count` と `X-OpenPR-Attachment-File-Count` も返します。 |
| 送信 Webhook の `User-Agent` | `Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` | 旧トークンはコメント部分に残ります。後述の[動作の変更](#user-agent)を参照してください。 |

## 変わらないもの

以下は安定した識別子です。名称は変わらず、削除の予定もありません。

- REST API のプレフィックス `/api/v1` とスキーマ識別子
- MCP ツール名とその入力・出力スキーマ
- データベース、ロール、テーブル、カラムの名前とマイグレーション履歴（例：`openpr` という名前のデータベースとロール）
- プラグイン ABI：`openpr_alloc`、`openpr_invoke`、`openpr_plugin_abi_version`、`openpr-plugin-v1.wit`
- ボットトークンのプレフィックス `opr_`
- compose のサービスラベル `api`、`worker`、`mcp-server`、`frontend` と compose ネットワーク名
- サービス用実行ファイル `mcp-server serve`

## 競合時のルール

新旧の入力が食い違う場合、Sylvode は推測せずに拒否します。

- **設定ファイルが両方存在する。** `config/sylvode.toml` と `config/openpr.toml` が両方ある場合、起動は失敗します。両方を残しておく間は `--config <パス>` でどちらかを明示的に指定してください。
- **compose 変数の競合。** `SYLVODE_*` 変数と対応する旧変数の両方が異なる値で設定されている場合、`scripts/start.sh` はエラーで停止します。値が同じなら受け付けます。
- **帰属ヘッダーの競合。** 新旧の MCP 帰属ヘッダーを異なる値で同時に含むリクエストは拒否されます。

## 動作の変更：Webhook の User-Agent {#user-agent}

`User-Agent` ヘッダーは 1 つの値しか持てないため、新旧両方の名前で送ることはできません。送信 Webhook は現在、次の値を送ります。

```
User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)
```

ペイロード内に記載される `User-Agent` フィールドは、実際に送信されるヘッダーと一致します。

- ヘッダーの**どこかに** `OpenPR-Webhook/1.0` が含まれるかを調べる受信側は、そのまま動作します。
- ヘッダーを `OpenPR-Webhook/1.0` と**完全一致**で比較する受信側や、`OpenPR-Webhook/` で**始まるか**を確認する受信側は一致しなくなります。送信側をアップグレードする前に、`Sylvode-Webhook/` を受け付けるよう受信側を更新してください。

## アップグレード手順

1. データベースと既存の設定をバックアップします。
2. 新しいバイナリをインストールします。名称を変更する前から、既存の `mcp-server` の呼び出しと旧設定ファイルは引き続き動作します。
3. 旧設定を Sylvode のファイル名にコピーし（例：`config/openpr.toml` を `config/sylvode.toml` に）、両者を比較してから、デフォルト探索に頼る前に旧ファイルを削除またはアーカイブします。
4. compose 変数を `SYLVODE_*` の名前に移行します。競合する値を定義しないでください。データディレクトリやデータベースの名前変更は不要です。
5. データベースマイグレーションとヘルスチェックを実行し、既存のワークスペースポリシーに従って Flow を有効にします。

ロールバックは安全です。以前のリリースでは旧名称がそのまま動作し、新しいヘッダーは無視されます。
