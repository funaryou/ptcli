## ptcli

プロジェクトテンプレートの作成・復元・保守を行うCLIです。Node.js 18以上で動作し、依存パッケージはありません。

## インストール

npmパッケージ名は `@funaryou/ptcli`、インストール後の実行コマンドは `ptcli` です。

Node.js 18以上とnpmが必要です。Gitによる初期化・復元を使う場合はGitも必要です。

### npmレジストリから

次のコマンドでインストールします。

```bash
npm install --global @funaryou/ptcli
ptcli --version
ptcli --help
```

インストールせずに実行する場合は次を使います。

```bash
npx @funaryou/ptcli new my-app
```

### 配布アーカイブから使う

配布されたアーカイブを保存したディレクトリで実行します。

```bash
npm install --global ./funaryou-ptcli-0.2.0.tgz
ptcli --version
```

同梱テンプレートを使うため、別のテンプレートリポジトリの取得は不要です。

### 開発用のソースから使う

初回clone時はsubmoduleも取得します。既にclone済みなら、`ptcli` のルートで `git submodule update --init --recursive` を実行してください。

```bash
git clone --recurse-submodules https://github.com/funaryou/ptcli.git
cd ptcli
npm link
ptcli --help
```

登録せずに使う場合は、このディレクトリで `node bin/ptcli.js --help` を実行します。

## 新規プロジェクトの作成

作成先の親ディレクトリで実行します。

```bash
ptcli new my-app --yes --agent codex --no-git
cd my-app
ptcli doctor
```

`--no-git` はGit初期化と初回コミットを省略します。コミット対象を確認してからGit管理を開始してください。アプリの実装先は `projects/main/` です。

## リポジトリの構成

```text
ptcli/
├── assets/template/  # project-templateリポジトリのsubmodule
│   ├── doc/       # 配布する文書テンプレート
│   └── skills/    # 配布するエージェント用スキル
├── bin/ptcli.js
├── src/
└── test/
```

CLIはこのリポジトリ、テンプレートの原本は [project-template](https://github.com/funaryou/project-template) の `doc/` と `skills/` で管理します。`assets/template/` はその特定コミットを固定するGit submodule（別リポジトリのコミットを参照する仕組み）です。開発時にはsubmoduleの取得が必要ですが、npmパッケージには文書・スキルの実ファイルを同梱するため、利用者によるGit操作や隣接リポジトリの配置は不要です。

## コマンド一覧

`[dir]` は省略可能な配置先・対象ディレクトリ、`<url>` は必須のGitリモートURLです。`new` の配置先は省略時に対話で指定し、`restore` はURLから配置先名を決めます。それ以外は省略時にカレントディレクトリを使います。

| コマンド | 用途 | 主なオプション |
|----------|------|----------------|
| `ptcli new [dir]` | プロジェクト全体を新規作成 | `--app <name>`、`--agent <name>`、`--remote <url>`、`--yes`、`--no-git` |
| `ptcli add-doc [dir]` | 既存プロジェクトへ `doc/` と `demo/` を追加 | `--no-demo`、`--agent <name>` |
| `ptcli add-agent [dir]` | AI用スキルと `AGENTS.md` の設定ブロックを追加 | `--agent <name>`、`--from <path>`、`--force` |
| `ptcli doctor [dir]` | manifestとプロジェクト構造を検証 | なし |
| `ptcli restore <url> [dir]` | Gitリモートから復元 | `--agent <name>`、`--from <path>` |
| `ptcli restore-doc [dir]` | `origin` から `doc/RESTORE.md` を更新 | なし |

`new`、`add-doc`、`add-agent`、`restore` では `--template <path>` でテンプレートを指定できます。ヘルプは `ptcli --help`、バージョン確認は `ptcli --version` です。

### よく使う実行例

```bash
# 新規プロジェクト全体を作成（Codex用スキル付き、Git初期化なし）
ptcli new my-app --yes --agent codex --no-git

# 既存プロジェクトへ doc/ と demo/ を追加
ptcli add-doc /path/to/project

# 文書・demo/ とCodex用スキルをまとめて追加
ptcli add-doc /path/to/project --agent codex

# 文書のみ追加
ptcli add-doc /path/to/project --no-demo

# OpenCode用スキルを追加（Codexとの併用も可能）
ptcli add-agent /path/to/project --agent opencode

# プロジェクト構造の検証・復元手順の更新
ptcli doctor /path/to/project
ptcli restore-doc /path/to/project

# Gitリモートから指定先へ復元
ptcli restore git@github.com:you/my-app.git restored-app
```

### AI設定の生成先

AI用スキルの配置は既存の `new`・`add-agent` に備わっている機能です。`add-doc --agent <name>` も同じスキルを配置します。

| `--agent` の値 | スキルの生成先 |
|----------------|----------------|
| `opencode` | `.opencode/skills/` |
| `codex` | `.codex/skills/` |
| `claude-code` | `.claude/skills/` |
| `cursor` | `.cursor/skills/` |
| `continue` | `.continue/skills/` |
| `windsurf` | `.windsurf/skills/` |

`add-agent` と `add-doc --agent` は `AGENTS.md` に設定ブロックも追加します。認証情報や `config.toml` などのツール本体の設定は生成しません。`new` の既定は `opencode`、`add-doc` は `--agent` を指定した場合だけAI設定を追加します。

## 生成される構成

```text
<project>/                  # 唯一のGitリポジトリ
├── .ptcli.json             # manifest
├── demo/                   # 演習・試行用
├── doc/                    # 文書（プレビューサーバーなし）
├── projects/<app>/         # アプリ本体
└── .opencode/skills/       # 選択したエージェント配下にスキルを配置
```

## 使い方

### 作成

```bash
ptcli new my-app
```

対話で次を指定します。

1. プロジェクトディレクトリ名
2. アプリ名（既定: `main`）
3. AIエージェント（既定: `opencode`）
4. GitリモートURL（空でスキップ）

非対話で作成する場合:

```bash
ptcli new my-app --yes --agent codex --no-git
```

### 復元

```bash
ptcli restore git@github.com:you/my-app.git
```

`git clone` → manifest検証 → カレントへ配置、までを実行します。ローカルの `.git` を失った場合の復元を想定しています。

### 復元手順の保存

`new` は `doc/RESTORE.md` を生成します。`--remote` または対話で指定したURLがあれば、復元コマンドとGitのcloneコマンドを記録します。URLがなければ未設定と明記し、空の構成を再作成するコマンドを記録します。

リモートを後から設定・変更した場合は、プロジェクトルートで更新してください。

```bash
ptcli restore-doc
# 別のディレクトリを指定する場合
ptcli restore-doc /path/to/my-app
```

対象には `.ptcli.json` が必要です。対象直下にGit管理情報があれば `origin` のURLを読み取ります。Git管理情報または `origin` がなければ未設定として生成します。

`doc/RESTORE.md` は毎回全体を更新します。手作業の補足は別文書に保存してください。URLに埋め込まれたパスワード、HTTPの認証情報、クエリやフラグメント、改行などは拒否し、既存文書を維持します。

生成した文書をコミット・pushし、リモートURLと手順をPC外にも保存してください。構成の再作成ではソースコードは戻りません。未pushの変更、無視されたファイル、リモート自体の消失は復元対象外です。複数アプリの構成再作成では先頭のアプリだけを生成します。

### 文書と演習用ディレクトリの後付け

既存プロジェクトのルートで実行します。空でないディレクトリにも追加できます。

```bash
ptcli add-doc                          # doc/ と demo/.gitkeep を追加
ptcli add-doc /path/to/project         # 配置先を指定
ptcli add-doc --no-demo                # doc/ のみ追加
ptcli add-doc --agent codex            # .codex/skills/ と AGENTS.md も追加
ptcli add-doc --agent opencode         # .opencode/skills/ と AGENTS.md も追加
```

文書は `new` と同じ除外ルールで配置し、既存ファイルは上書きしません。再実行時は不足しているファイルだけ追加します。`demo/` は演習用の空ディレクトリで、サンプルアプリは生成しません。`--template <path>` と `PTCLI_TEMPLATE` も利用できます。

`--agent` の省略時はAI設定を追加しません。指定時は `add-agent` と同じ処理でスキルと `AGENTS.md` の管理ブロックを追加します。既存スキルは保持します。認証情報や各ツールの設定ファイル（`config.toml` など）は生成しません。両方のAIを使う場合は、もう一方を `ptcli add-agent --agent opencode` などで追加できます。

`projects/`、`.ptcli.json`、`.gitignore`、`doc/RESTORE.md` の生成とGit初期化は行いません。既存の `.ptcli.json` があれば、`--agent` 指定時にエージェント情報を更新します。manifest（構成情報ファイル）のないプロジェクトにも利用できますが、`doctor` はmanifestを必要とするため、このコマンド単独の検証には使えません。

### エージェントの後付け

```bash
ptcli add-agent --agent claude-code
ptcli add-agent --agent codex --force   # 既存スキルを上書き（バックアップあり）
```

既存スキルは内容が同じならスキップし、異なる場合は `--force` がない限り上書きしません。上書き時は `.ptcli/backup/<timestamp>/` に退避します。

### 検証

```bash
ptcli doctor
```

manifest、アプリのパス、スキル、`demo/`、`.git` を検査します。エラーがあれば終了コード1を返します。

## テンプレートの解決順

`new`、`add-agent`、`add-doc` は次の順でテンプレートを探します。

1. `--template <path>`
2. 環境変数 `PTCLI_TEMPLATE`
3. 同梱の `assets/template`

## manifest

```json
{
  "templateVersion": "2.0.0",
  "apps": [{ "name": "main", "path": "projects/main" }],
  "agent": "opencode",
  "agentDir": ".opencode",
  "docPreview": false,
  "createdAt": "2026-11-21T00:00:00.000Z"
}
```

## 開発

```bash
npm test
node bin/ptcli.js --help
```

`npm test` は、npmパッケージを一時ディレクトリに展開した状態での新規作成・AI設定追加も検証します。外部リモートへの接続は不要です。

## 変更する場所と確認方法

| 変更内容 | 編集先 | 確認方法 |
|----------|--------|----------|
| CLIのコマンド・処理 | `src/`、`bin/` | 対応する `test/` のテストと `npm test` で確認します |
| 配布する文書・スキル | `project-template` リポジトリの `doc/`、`skills/` | submoduleの参照を更新し、`npm test` でnpm同梱内容と動作を確認します |
| 利用手順・対応状況 | この `README.md` | コマンド名、オプション、実装状況をコードと照合します |

`assets/template/` の変更は新しく生成するプロジェクトに反映されます。既存の生成済みプロジェクトへ自動同期はしません。`add-agent --force` はスキルの更新に使えますが、文書全体を同期する `update-doc` は未実装です。

### テンプレートの変更と取り込み

1. `project-template` の作業コピーで `doc/`、`skills/`、`.agents/` を編集し、変更をコミットして `master` へpushします。
2. push を契機に `notify-ptcli.yml` が `repository_dispatch`（`template-updated`）を送信し、このリポジトリの `release` ワークフローが submodule更新 → テスト → バージョン更新・タグpush を実行します。タグpushで `publish` が公開します。
3. dispatch が届かなかった場合は、`release` ワークフローを手動実行するか、次の手順で submodule を更新します。

```bash
git submodule update --init --remote -- assets/template
git diff --submodule=log
npm test
git add assets/template
git commit -m "chore: update bundled template"
```

通常のclone・CIは記録済みのコミットを取得します。`--remote` はテンプレート更新を取り込むときだけ使用してください。

`assets/template` 内で直接編集した場合も、テンプレート側のコミットを先に原本リポジトリへpushし、続いてCLI側で参照コミットを記録します。原本へpushされていないコミットを参照すると、他の環境やCIで取得できません。

submoduleを初期化していないGitHubのソースZIPなどではテンプレートを利用できません。ソースから開発する場合は `git clone --recurse-submodules`、通常の利用にはnpmパッケージを使ってください。

## CI/CD（自動テストとnpm公開）

GitHub Actionsで次を実行します。

| ワークフロー | 起動条件 | 処理 |
|---------------|----------|------|
| `.github/workflows/ci.yml` | PR、mainへのpush | Node.js 18・24で全テストを実行 |
| `.github/workflows/release.yml` | `template-updated` の dispatch、手動実行 | submodule更新 → テスト → バージョン更新・タグpush |
| `.github/workflows/check-template-pin.yml` | 週次、手動実行 | submoduleの固定コミットが原本の master より古ければ失敗 |
| `.github/workflows/publish.yml` | `v*` タグのpush | バージョンと公開先を検証 → 全テスト → 配布内容の確認 → npm公開 |

CI・公開ワークフローはsubmoduleの固定コミットも取得します。テンプレートの `doc/`、`skills/`、`.agents/` を配布対象とし、Git管理情報や原本側の `project/` は同梱しません。原本ルートのREADMEはnpmの仕様により同梱されます。

依存パッケージとビルド工程がないため、`npm ci` とビルドは実行しません。公開はNode.js 24とnpmのTrusted Publishing（GitHub Actionsの実行元を確認する認証方式）を使い、`NPM_TOKEN` は不要です。mainへのpushだけでは公開しません。タグと `package.json` のバージョンが違う場合、プレリリース版の場合、テストが失敗した場合は公開しません。

### 初回のnpm側設定

1. このワークフローを `funaryou/ptcli` のGitHubリポジトリへpushします。
2. npmの `@funaryou/ptcli` のSettings → Trusted publishingでGitHub Actionsを追加します。パッケージがまだ存在しない場合は、下記の手動公開で初回版を作成してから設定します。
3. 次の値を登録し、直接公開する `npm publish` を許可します。

| 項目 | 値 |
|------|----|
| Organization or user | `funaryou` |
| Repository | `ptcli` |
| Workflow filename | `publish.yml`（パスは含めません） |
| Environment | 空欄 |
| Allowed actions | `npm publish` を許可 |

新しいTrusted Publisher設定は、作成から2日以内に最初の公開を成功させる必要があります。設定保存だけでは認証の成功は確認できません。

公式手順: [npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers/)

### 自動 release 用トークン（初回設定）

`release` ワークフローはタグpushで `publish` を起動する必要があるため、`GITHUB_TOKEN` では動きません（`GITHUB_TOKEN` が起こしたイベントは新しいワークフローを起動しません）。次の fine-grained PAT を用意します。

| Secret | 設定先リポジトリ | 権限 |
|--------|------------------|------|
| `PTCLI_DISPATCH_TOKEN` | `project-template` | `ptcli` の Contents: Read and write |
| `RELEASE_TOKEN` | `ptcli` | `ptcli` の Contents: Read and write |

`PTCLI_DISPATCH_TOKEN` は project-template から `repository_dispatch` を送るため、`RELEASE_TOKEN` は main とタグを push するために使います。mainへの直接pushをブランチ保護で禁止している場合は、このトークンのユーザーを例外にしてください。有効期限が切れると dispatch や push が失敗するため、`check-template-pin.yml` の週次チェックと合わせて期限を管理します。

### 通常のリリース（手動）

release ワークフローを使わずに公開する場合の手順です。

公開したい変更と上記の公開設定をコミット済みで、作業ツリーが空の状態で実行します。

```bash
# 機能追加の場合。バージョン更新・コミット・タグ作成を行います
npm version minor

# mainと今回のリリースタグをまとめて送信します
# バージョンに合わせてタグ名を指定します
git push --atomic origin main v0.2.0
```

修正のみなら `npm version patch` を使い、pushするタグも生成されたバージョンに合わせます。GitHub Actionsの「Publish to npm」で完了を確認してください。既に公開された同じバージョンは再公開できません。失敗原因を直した結果、配布内容が変わる場合は新しいバージョンで公開します。

公開後、利用者は次で最新版へ更新できます。

```bash
npm install --global @funaryou/ptcli@latest
ptcli --version
```

npm側のTrusted Publisher設定、GitHub上のCI実行、実際の自動公開はローカルのテストでは確認できません。

## npmへの公開手順

このディレクトリで実行します。npmへの認証はGitHubの認証とは別です。使用するnpmアカウントを確認してから公開してください。

```bash
npm login
npm whoami
npm publish --dry-run
npm publish
```

`prepublishOnly` で、パッケージを実際にグローバルインストールし、新規作成・AI設定追加が動作するテストを実行します。公開先はnpmの公開レジストリ、公開範囲はpublicです。認証トークンはリポジトリに保存しないでください。

公開にはnpmアカウントの2段階認証（2FA）が必要です。公開後は `npm view @funaryou/ptcli version` と、別の環境での `npm install --global @funaryou/ptcli` で確認します。

## 未対応

- `migrate`（既存プロジェクトのv2移行）
- `update-doc`（docテンプレートの同期）
- `backup`（アーカイブ退避）
