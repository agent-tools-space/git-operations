---
name: git-operations
description: Gitのadd、commit、branch作成、push、pull requestの作成・更新を、対象リポジトリの規約と既存の作業状態・権限に沿って進める。add、commit、pushなど単一のGit操作だけを依頼された場合も、該当するGitコマンドを実行する前に使用する。履歴整理、worktree管理、詳細なコードレビュー、mergeは対象外。
allowed-tools:
  - 'Read'
---

# Git Operations

- 依頼された範囲で、対象の変更と既存の変更を区別してGit操作を行う。

- このSkillでは、pushやpull requestの作成・更新など、remoteの状態を変更する操作を公開操作と呼ぶ。

- Claude Codeの`allowed-tools`では`Read`だけを事前許可する。
- Git・pull requestの操作など、他のツールは実行環境の通常の許可設定に従う。
- ツールの実行権限と、ユーザーが依頼した作業範囲への同意を区別し、Skillの利用だけで公開操作への同意を推定しない。

## 適用規約と作業範囲

1. ユーザーの依頼と既存の会話から、branch作成、commit、push、pull requestの作成・更新のどこまでが依頼範囲かを読み取る。
   - 確認済みの意向や承認は、同じ操作・対象・範囲に限って引き継ぎ、同じ確認を繰り返さない。
   - commitの依頼だけではpushしない。
   - pull requestの作成・更新は明示的に依頼された場合だけ行い、commitやpushだけの依頼には含めない。
   - 実装依頼だけを、公開操作への包括的な許可と解釈しない。
2. 対象リポジトリと作業場所を特定し、適用される`AGENTS.md`、README、貢献ガイド、branch・commit規約、pull requestのテンプレートを読む。
   - プロジェクト固有のルールはその正本を参照し、このSkillや参照資料へ転記しない。
3. 依頼範囲に含まれる操作の節だけを選び、その節で指定した参照資料を必ず読む。
   - 実施しない操作の資料まで一括して読む必要はない。
4. 命名、共同著者・生成表記、権限には、同梱の規約より、適用されるユーザー・リポジトリ・実行環境の指示を優先する。
   - 共同著者・生成表記の規約とGitの暗号学的署名の規約は区別する。
   - 競合は指示の優先順位に従って解決し、優先順位や適用条件では解決できず、結果が変わる競合だけを具体的に示してユーザーに判断を求める。

## 開始時の状態確認

1. `git status`、`git status --short --branch`、現在のbranch、`git diff`、`git diff --cached`、必要な範囲のログを確認する。
   - merge・rebase・cherry-pickなどの進行中の操作、未解決の競合、detached HEADがある場合は、通常のbranch作成・commit・pushへ進まない。
   - 必要な完了・中止・復旧処理を別作業として扱うようユーザーに相談する。

2. pushやpull requestを扱うときは、公開先のremote、upstream（現在のbranchが追跡するbranch）、公開予定のcommit範囲、既存のpull requestも調べる。
   - pull requestでは、base（比較先branch）とhead（変更を含むbranch）を特定する。
   - remoteやbaseを名前だけから推測しない。

3. 公開前には、対象ホストに対応した接続済みサービスのツールやコマンドラインツールで、関係するリモートbranchと既存のpull requestの状態を調べる。
   - 手元の情報だけでは公開先やcommit範囲を確定できない場合は、必要に応じて`git fetch`でリモートbranchの情報を取得する。
   - 情報の取得はネットワーク利用の制約内で行い、制約により取得できない場合は、未確認の情報と、実行できない操作をユーザーに伝える。

4. 開始時の変更とステージ状態を記録し、依頼対象、既存のユーザー変更、混在箇所を区別する。
   - 作業ツリー・インデックス・未追跡ファイルにある既存変更を、依頼範囲外で消失・改変させない。
   - 無関係な変更があるだけで作業全体を止めず、分離できる対象は進める。

## branch作成

- [branch規約と手順](references/branch-rules.md)を読み、その規約と手順に従って進める。

## commit

- [commit規約と手順](references/commit-rules.md)を読み、その規約と手順に従って進める。

## push

- pushは、明示的に依頼されている場合か、確認済みの依頼を実現する通常の手順として公開まで許可されている場合に行う。

- pull requestの作成を依頼された場合は、そのpull requestに必要なbranch公開が依頼範囲に含まれるかを会話と対象から判断する。
- 公開先・公開範囲が未確定なら、どのremote・branchへ、どのcommitを送信してよいかをユーザーに尋ねる。
- 新規pull requestの作成に伴うpushの前には、[作成・更新の準備](references/pull-request-rules.md#作成更新の準備)へ進む。

- 公開先remote、対象branch、送信するcommit一覧を調べ、依頼範囲外のcommitが混在していないことを確かめる。
- 混在している場合は履歴を整理せず、送信する範囲をユーザーに尋ねる。
- 通常は対象を明示してforceオプションを付けずにpushする。

- 既に許可された履歴整理等で書き換えたbranchを公開する場合は、書き換え前に記録したremote先端の完全なSHAを期待値とする。
  - push直前に`git ls-remote <remote> refs/heads/<branch>`でその値との一致を確かめ、検証済みの新HEADの完全なSHAを送る。

```text
git push --force-with-lease=refs/heads/<branch>:<old-fullSHA> <remote> <verified-new-fullSHA>:refs/heads/<branch>
```

- 書き換えの承認と公開操作の承認は、それぞれ共通の依頼範囲の規則で確認する。
- 実行環境が操作を拒否した場合は迂回せず、旧・新SHAを埋めたコマンドと検証結果をユーザーへ渡す。
- 実行後はremote先端のSHAと送信結果を確認する。

- 拒否や競合が起きたら出力とリモートの状態から原因を調べる。
- 期待したremote先端との不一致やleaseの拒否では、期待値を更新して再試行せず、差分と対応案をユーザーに示す。
- それ以外は許可された範囲で修正・再試行する。
- pullによる統合、別branchへの送信、通常pushから履歴書き換えへの切り替えを再試行のために自動実行しない。
- mergeが必要なら別作業として相談し、送信先の変更が必要なら変更先と送信範囲を示して判断を求める。

## pull requestの作成・更新

- [pull requestの規約と手順](references/pull-request-rules.md)を読み、その規約と手順に従って進める。

## 結果報告

- 実施した到達点、branch名、作成したcommit、push先またはpull requestのURL、検証結果を該当する範囲で示す。
- 失敗した操作と未実施の操作を成功扱いにしない。
- 残った変更や未解決事項があれば具体的に伝える。
