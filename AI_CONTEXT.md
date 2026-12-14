---
description: "AI entry point for the note-table-converter Alfred workflow (written in Japanese): reading order of docs, project overview and layout, applied dev-charter principles, project-specific rules, tool assignments, prohibited actions, and development commands."
---
# AI_CONTEXT.md — alfred-note-table-converter

> このファイルは開発憲章（`docs/dev-charter/`）をこのプロジェクト向けにまとめたものです。
> AIツールはセッション開始時にこのファイルを読むことで、憲章全体を参照しなくても
> プロジェクトの方針を把握できます。

## Reference Order

AI はタスク開始時に以下の順で参照する:

1. `README.md`（概要・セットアップ）
2. `DEVELOPING.md`（ビルド・実装規約・命名規則）

必要に応じて以下を参照する（順不同）:
- `CONTRIBUTING.md`（PR・Issue ルール）
- `docs/architecture.md`（モジュール・コンポーネント構造）
- `docs/specification.md`（機能仕様・データフロー）
- `docs/ui-design.md`（UI 設計・コンポーネント仕様）
- `docs/alfred-gallery-readiness.md`（Alfred Gallery 提出基準のチェックリストと未対応項目）

## Charter Lookup

作業の着手前に、次のいずれかに該当するか確認する。該当する場合は、編集の前に手順に従う。

- UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用を変更する
- 判断に迷う、または憲章に関係する不明点がある

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

---

## Project Overview

Alfred 5 Script Filter ワークフロー。クリップボード上の表を Markdown ⇄ LaTeX で相互変換する。
Go（サードパーティ依存なし）、`cmd/`+`internal/` レイアウト、CI/CD 完備。
対象: 個人〜3人規模の開発チーム。ライセンス: MIT。

```
cmd/note-table-converter-alfred/  ← Alfred が実行する唯一のバイナリ
internal/tableconv/               ← Markdown ⇄ LaTeX 変換ロジック（コア、stdlib のみ）
internal/tableconvcmd/            ← クエリディスパッチ・Script Filter 応答の組み立て
internal/scriptfilter/            ← Alfred Script Filter JSON 型
workflow/                         ← Alfred パッケージ（info.plist / icon.png）
scripts/                          ← build-workflow.sh / extract-changelog.sh
```

詳細アーキテクチャ: `docs/architecture.md`

---

## Applied Charter Principles

憲章の原則のこのプロジェクト向けの要約は [`docs/applied-charter-principles.md`](docs/applied-charter-principles.md)
に分離した。タスクの種類に応じて、該当する節を読む:

- AI コンテキストの優先順位、設計・変更原則: 変更の方針を決めるとき
- AI 協働ルール（確認事項、エラー対応、`docs/dev-charter/` を直接編集しない、Issue は `--assignee @me`）
- 言語方針（公開面は英語、日本語版が正本）、コミットは Conventional Commits、WIP 禁止
- セキュリティ（自動ブロック項目、シークレットを書かない、AI に秘密情報を渡さない）
- UI（Alfred の結果アイテムに Unicode 絵文字を使わない）、収益化、ローカライズ

要点: 変更範囲は必要最小限、YAGNI、依存を増やさない、ドキュメントは変更と同じ作業で更新する。

---

## Project-Specific Rules

### Architecture Constraints

- `cmd/note-table-converter-alfred/main.go` は Alfred が実行する**唯一のバイナリ**。ビジネスロジックを書かない
- `internal/tableconvcmd/` はクエリディスパッチ・Script Filter 応答の組み立てのみ — 変換ロジックは `internal/tableconv/` に置く
- `internal/tableconv/` は Alfred 非依存の純粋ロジック — stdlib のみ使用し、単体でテスト可能に保つ
- すべての応答は `internal/scriptfilter.Response.Write()` を経由する
- `main()` は panic を `recover()` でラップする（未捕捉 panic = Alfred が空白表示になる）

### Native vs. Go

クリップボードの読み取り（`{clipboard}` → `clipboard_text` 変数、Arguments and Variables 経由）と
変換結果の貼り付け（Copy to Clipboard の `autopaste`）はどちらもネイティブ Alfred オブジェクトが
担い、Go 側は変換ロジックとコマンドディスパッチだけを行う（`docs/architecture.md` 参照）。新しい
macOS 連携を追加する前に
[`docs/alfred-workflow-notes/workflow-object-schema.md`](docs/alfred-workflow-notes/workflow-object-schema.md)
と dev-charter の [`topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md) を確認し、ネイティブで代替できないか検討する。

### Testing Conventions

- `internal/tableconv/`・`internal/tableconvcmd/` をテスト対象とする（`go test ./...`）
- クリップボード読み取りは Alfred の `{clipboard}` プレースホルダー経由でのみ渡され、Go コードは
  `pbpaste`/`pbcopy` を一切呼ばないため、実クリップボードの退避・復元は不要
- 変換ロジック（`internal/tableconv`）は外部 I/O を行わない純粋関数としてテストする

詳細な開発フロー・命名規則・コードレビュー手順は `DEVELOPING.md` を参照する。

### Go Development Environment (GO_TOOLCHAIN)

Go のバージョン管理方針・lint/format ツール選定・テスト方針・依存関係ポリシーは
Alfred/Go ワークフロー共通の一般方針であり、二重管理しないため
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Version Policy" / "Toolchain" / "Dependency Policy" を参照する。
新しい Go コードを追加する場合、または依存関係を変更する場合はこれに従う。

### Alfred Runtime (RUNTIME)

ユニバーサル（amd64+arm64）バイナリのビルド方針（インタプリタ不要、`lipo` でのマージ）は
一般方針のため [`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Alfred Runtime" を参照する。

`workflow/info.plist` の Script Filter ノードの `script` キー（このプロジェクト固有のバイナリ名）:

```bash
./note-table-converter-alfred "$1"
```

`tbl` キーワード（Keyword input）→ Arguments and Variables（`clipboard_text` を `{clipboard}` から設定）
→ この Script Filter、という配線になっている。バイナリはクリップボードを自分で読まない。

### Configuration Management (CONFIG_BUILDER)

- **ユーザーが設定する値はすべて Config Builder に入れる** — `workflow/info.plist` の `userconfigurationconfig` 配列に追加する
- Alfred の `variables` キー（environment variable）は使わない。Config Builder で代替できる場合は必ず Config Builder を使う
- Config Builder の値は Alfred がスクリプト実行時に環境変数として自動で渡すため、スクリプト側では `os.Getenv()` で読める
- 新しい設定項目を追加するときは以下の型から選ぶ: `textfield` / `checkbox` / `select` / `file` / `password`
- 現在このワークフローに Config Builder 変数はない（`userconfigurationconfig` は空配列）

### Code Style

- コメントは **「なぜそうするか」のみ** 書く。コードから自明な処理には書かない
- `gofmt` + `go vet`。CI で強制する
- すべての exported 関数・型に doc コメントを検討する（自明でないもののみ）

命名規則・コミットメッセージ形式・PR チェックリストは `DEVELOPING.md` を参照する。

### Performance

- Script Filter のレスポンスタイム目標: **100ms 未満**（コンパイル済みバイナリのため通常余裕がある）

### Dependency Management

依存関係ポリシー（サードパーティ依存を追加しない方針）は上記「Go Development Environment
(GO_TOOLCHAIN)」が参照する `ALFRED_DEV_ENV.md` の "Dependency Policy" を参照する
（二重管理しない）。

---

## AI Tool Assignments

- **使用ツール**: Claude Code、GitHub Copilot
- **標準担当の正本**: `docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**: なし

---

## Prohibited Actions

- シークレット・認証情報・`.env` ファイルのコミット
- pre-commit フックのスキップ（`--no-verify` 禁止）
- `cmd/note-table-converter-alfred/main.go` へのビジネスロジックの追加
- テストでの実際の HTTP 通信
- デバッグ用 `fmt.Print*` 文の本番コードへの残置
- Alfred 結果アイテムへの Unicode 絵文字の使用
- ハードコードされた絶対パス（`$HOME` を使う）
- Config Builder で代替できる設定を Alfred の `variables` キー（environment variable）に直接書くこと
- AI に秘密情報を含むファイルやコードを渡すこと
- AI との会話ログのリポジトリへのコミット

---

## Development Commands and Release Process

開発フロー・コマンド一覧・リリース手順は `DEVELOPING.md` を参照する。

---

*このファイルは `docs/dev-charter/` の内容をプロジェクト向けにまとめたものです。
憲章が更新された場合（`git subtree pull` 後）は、このファイルも更新してください。*
