# claude-multi

Claude Code CLI を複数アカウントで使い分けるためのラッパー生成ツール。

`claudeb`、`claudec` のようなコマンドを追加すると、それぞれが別アカウントの Claude Code として動きます。既存の `~/.claude` の認証には触らないので、素の `claude` は今まで通りのアカウントのままです。

シェルスクリプト 1 ファイル。依存なし。macOS / Linux、zsh / bash 対応。

## なぜ必要か

Claude Code の認証は既定で 1 つだけです。macOS では Keychain の `Claude Code-credentials` に入っており、ログインし直すと前のアカウントは失われます。仕事用と個人用を両方持っていても、実質どちらか片方しか使えません。

`claude-multi` は `CLAUDE_CONFIG_DIR` を差し替えたコマンドを作ることで、この制約を回避します。

なお Claude デスクトップアプリは別のストアを使っているため、元から CLI と混ざりません。このツールが解決するのは CLI 側で複数アカウントを持てない問題です。

## インストール

```bash
curl -fsSL https://raw.githubusercontent.com/nynynakazawa/claude-multi/main/claude-multi -o /tmp/claude-multi && bash /tmp/claude-multi add claudeb
```

ダウンロードから PATH 設定、認証までこの 1 コマンドで完了します。認証画面では、今使っているのとは別のアカウントでサインインしてください。認証は既定で長期トークン（1 年有効）になります（[認証](#認証)）。

## 使い方

```bash
claudeb                       # 追加したアカウントで Claude Code を起動
claude                        # 素の claude は元のアカウントのまま
claude-multi all              # どのコマンドがどのアカウントか一覧
claude-multi add claudec      # アカウントを増やす
claude-multi delete claudeb   # 撤去（PATH の追記も元に戻る）
```

`claudeb` は透過ラッパーなので、`claude` のサブコマンドとオプションはすべてそのまま使えます。

```bash
claudeb -p "テストを直して"
claudeb --resume
```

## 複数アカウントの同時実行

アカウントごとにコマンドが分かれているため、同時に走らせられます。レート制限は各アカウントに別々に乗ります。

```bash
claudeb -p "APIのテストを直して" &
claudec -p "READMEを更新して" &
wait
```

`CLAUDE.md` に書いておくと、Claude 自身がサブエージェントを起動するときにアカウントを振り分けられます。

```markdown
## 並列実行

独立したタスクを同時に走らせるときは、アカウントごとに別コマンドを使う。

- `claudeb -p "<タスク>"`
- `claudec -p "<タスク>"`

同じファイルや同じ作業ツリーを触るタスクは直列にする。
```

## 認証

既定では、`claude setup-token` で作る長期トークン（1 年有効）を使います。

1. `add` または `login` を実行すると `claude setup-token` が起動します。ブラウザで、そのコマンド用のアカウントで認証してください。ブラウザが開かない環境（SSH 先など）では、表示される URL を手元のブラウザで開き、コードを貼り付けます。
2. 表示されたトークン（`sk-ant-oat…`）を、続けて出るプロンプトに貼り付けます。画面には表示されません。
3. トークンは `~/.claude-homes/<名前>/.oauth-token`（権限 600）に保存され、Haiku に短い依頼を 1 回送って使えることを確かめます。

ラッパーは起動のたびにこのファイルを読み、`CLAUDE_CODE_OAUTH_TOKEN` として `claude` に渡します。Keychain を使わないので、SSH や launchd、cron からでもそのまま動きます。通常のログインのように数週間で切れることもありません。

`claude-multi all` には期限（保存した日から 1 年）が出ます。期限が近づいたら `claude-multi login <名前>` で作り直してください。

従来のログイン（`claude auth login`）を使うときは `--session` を付けます。`--console` と `--sso` も従来のログインになります。

```bash
claude-multi add claudeb --session
```

## コマンド

### 管理コマンド

| コマンド | 説明 |
|---|---|
| `claude-multi all` | 登録済みコマンドとログイン状態の一覧 |
| `claude-multi add <名前>` | コマンドを作成し、長期トークンで認証 |
| `claude-multi delete <名前>` | コマンド・設定ディレクトリ・PATH 追記を撤去 |
| `claude-multi login <名前>` | ログインし直す |
| `claude-multi logout <名前>` | そのアカウントだけログアウト |
| `claude-multi which <名前>` | そのアカウントの `CLAUDE_CONFIG_DIR` を表示 |
| `claude-multi help` | ヘルプ |

`all` は `list` / `ls`、`delete` は `remove` / `rm` でも同じです。

### オプション

管理コマンドに付けられます。位置は任意です。

| オプション | 説明 |
|---|---|
| `--yes` / `-y` | `delete` の確認プロンプトを省略 |
| `--no-login` | `add` で認証をスキップ（あとで `login` する） |
| `--session` | 長期トークンではなく通常のログイン（`claude auth login`）を使う |
| `--console` | Claude サブスクではなく Anthropic Console で認証（通常のログインになる） |
| `--sso` | SSO ログインフローを強制（通常のログインになる） |
| `--no-exec` | `add` の最後にシェルを起動し直さない |

### 環境変数

| 変数 | 既定値 | 説明 |
|---|---|---|
| `CLAUDE_MULTI_BIN` | `~/bin` | コマンドの設置先 |
| `CLAUDE_MULTI_ROOT` | `~/.claude-homes` | 各アカウントの `CLAUDE_CONFIG_DIR` の置き場所 |

## 仕組み

Claude Code は設定ディレクトリを `CLAUDE_CONFIG_DIR`（既定 `~/.claude`）で決めています。Keychain のエントリ名もこの設定ディレクトリの sha256 で名前空間が分かれるため、ディレクトリを分けると認証も完全に独立します。

```
$ claude auth status --json
{ "loggedIn": true, "email": "you@example.com", ... }

$ CLAUDE_CONFIG_DIR=/tmp/empty claude auth status --json
{ "loggedIn": false, "authMethod": "none" }
```

| 入口 | CLAUDE_CONFIG_DIR |
|---|---|
| 素の `claude` | 未設定（既定 `~/.claude`） |
| `claudeb` | `~/.claude-homes/claudeb` |
| `claudec` | `~/.claude-homes/claudec` |

`claudeb` も `claudec` も実体は同じ `claude-multi` ファイルへの symlink で、`$0` を見てどのアカウントかを判断します。

### 共有される設定

`CLAUDE.md`、`commands/`、`agents/`、`skills/` は `~/.claude` から symlink されるので、どのアカウントでも同じものが使えます。

`settings.json` は初回にコピーされ、以後は独立します。権限の許可リストがアカウント間で漏れないようにするためです。

会話履歴（`projects/`、`sessions/`、`history.jsonl`）は共有されません。

## 注意点

- `CLAUDE_CONFIG_DIR` に既定値と同じ `~/.claude` を明示設定しないでください。判定はパスの内容ではなく変数が設定されているかどうかなので、未設定のときとは別の Keychain 名前空間になり未ログイン扱いになります
- `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` が設定されていると保存済みの認証より優先されるため、追加アカウントのログインが無視されます。起動時に警告が出ます
- `CLAUDE_CODE_OAUTH_TOKEN` はラッパーが差し替えます。長期トークンがあるアカウントではそのトークンを、無いアカウントでは変数を外してから `claude` を起動するので、既定アカウント用にシェルで設定していても混ざりません
- 長期トークンは平文のファイルです。権限 600 で保存しますが、バックアップや同期の対象から外してください。漏れたときは claude.ai の設定から無効にできます
- 同じアカウントで大量に並列実行するとレート制限に当たります。並列度はアカウント数までを目安に
- 対応シェルは zsh / bash です。それ以外は PATH の追記を手動で行うよう案内が出ます

## 関連

Codex CLI 向けの同じ仕組み: [codex-multi](https://github.com/nynynakazawa/codex-multi)

## ライセンス

MIT
