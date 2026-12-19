# git-operations

Git の branch、commit、push、pull request 操作を、対象リポジトリの規約と現在の作業状態に沿って進めるためのSkillです。

## 概要

- branch、commit、push、pull requestごとに、適用する規約と実行手順を分けています。
- 作業ツリー、ステージ、未追跡ファイル、既存変更を区別します。
- リモートや公開操作は、明示された依頼または確認済みの依頼範囲でのみ行います。

## 規約

- `SKILL.md`: Skill全体の適用条件と作業範囲
- `references/branch-rules.md`: branch作成
- `references/commit-rules.md`: commit
- `references/push-rules.md`: pushと履歴を書き換えたbranchの公開
- `references/pull-request-rules.md`: pull requestの作成・更新
- `references/stacked-branches.md`: stackされたbranchの管理
