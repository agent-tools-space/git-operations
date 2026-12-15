# git-operations

Git の `add`、`commit`、branch 作成、`push`、pull request の作成・更新を、対象リポジトリの規約と既存の作業状態・権限境界に沿って進めるスキルです。

## 構成

- [SKILL.md](SKILL.md) — 実行時の必須確認、用語と権限境界、適用規約・作業範囲、開始時の状態確認、`push` 手順、結果報告、操作別参照資料への案内
- [references/branch-rules.md](references/branch-rules.md) — branch の命名規約、作成前の確認、作業場所の選択、通常作成と stack 分岐
- [references/stacked-branches.md](references/stacked-branches.md) — `gh stack` による依存 branch の連結手順と `gh-stack v0.1.0` 仕様の根拠・検証範囲
- [references/commit-rules.md](references/commit-rules.md) — commit メッセージ表記、単位ごとの確認・ステージ分離、事後確認、hook 失敗・修正手順
- [references/pull-request-rules.md](references/pull-request-rules.md) — pull request の作成・更新準備、タイトル・本文規約、事後確認

## 対象範囲

- 対象: `add`、`commit`、branch 作成、`push`、pull request の作成・更新
- 対象外: 履歴整理、worktree 管理、詳細なコードレビュー、merge

## 使い方

Agent Skills に対応した環境のスキルディレクトリ（例: `.agents/skills/git-operations`）に配置して利用します。
