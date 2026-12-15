---
name: git-operations
description: Gitのadd、commit、branch作成、push、pull requestの作成・更新を、対象リポジトリの規約と既存の作業状態・権限に沿って進める。add、commit、pushなど単一のGit操作だけを依頼された場合も、該当するGitコマンドを実行する前に使用する。履歴整理、worktree管理、詳細なコードレビュー、mergeは対象外。
allowed-tools:
  - 'Read'
---

# Git Operations

依頼された範囲で、対象の変更と既存の変更を区別して Git 操作を進める。

## 実行時の必須確認

- [ ] 依頼範囲（branch 作成・commit・push・pull request の作成/更新）と適用規約（`AGENTS.md`・README・テンプレート等）を確認した。
- [ ] 開始時の状態（進行中操作・競合・detached HEAD の有無、既存変更とステージ状態）を確認・記録した。
- [ ] 依頼範囲に含まれる操作の節と、その節で指定された参照資料だけを読み、規約・手順に従った。
- [ ] 公開操作を行う場合は、公開先・公開範囲・既存状態（remote / upstream / 既存 pull request）とユーザーの同意を確認した。
- [ ] 結果報告で、実施した到達点・検証結果・失敗/未実施・残件を区別して示した。

## 用語と権限境界

- **公開操作** — `push` や pull request の作成・更新など、remote の状態を変更する操作。
- Claude Code の `allowed-tools` では `Read` だけを事前許可し、Git・pull request の操作など他のツールは実行環境の通常の許可設定に従う。
- ツールの実行権限とユーザーが依頼した作業範囲への同意を区別し、この Skill の利用だけで公開操作への同意を推定しない。

## 適用規約と作業範囲

### 作業範囲の判断

- ユーザーの依頼と既存の会話から、branch 作成、commit、push、pull request の作成・更新のどこまでが依頼範囲かを読み取る。
- 確認済みの意向や承認は、同じ操作・対象・範囲に限って引き継ぎ、同じ確認を繰り返さない。
- commit の依頼だけでは push しない。
- pull request の作成・更新は明示的に依頼された場合だけ行い、commit や push だけの依頼には含めない。
- 実装依頼だけを、公開操作への包括的な許可と解釈しない。

### 規約の参照と優先順位

- 対象リポジトリと作業場所を特定し、適用される `AGENTS.md`、README、貢献ガイド、branch・commit 規約、pull request のテンプレートを読む。プロジェクト固有のルールはその正本を参照し、この Skill や参照資料へ転記しない。
- 依頼範囲に含まれる操作の節だけを選び、その節で指定した参照資料を必ず読む。実施しない操作の資料まで一括して読む必要はない。
- 命名、共同著者・生成表記、権限には、同梱の規約より、適用されるユーザー・リポジトリ・実行環境の指示を優先する。
- 共同著者・生成表記の規約と Git の暗号学的署名の規約は区別する。
- 競合は指示の優先順位に従って解決し、優先順位や適用条件では解決できず、結果が変わる競合だけを具体的に示してユーザーに判断を求める。

## 開始時の状態確認

### 全操作共通の確認

1. `git status`、`git status --short --branch`、現在の branch、`git diff`、`git diff --cached`、必要な範囲のログを確認する。
   - merge・rebase・cherry-pick などの進行中の操作、未解決の競合、detached HEAD がある場合は、通常の branch 作成・commit・push へ進まない。必要な完了・中止・復旧処理を別作業として扱うようユーザーに相談する。
2. 開始時の変更とステージ状態を記録し、依頼対象、既存のユーザー変更、混在箇所を区別する。
   - 作業ツリー・インデックス・未追跡ファイルにある既存変更を、依頼範囲外で消失・改変させない。
   - 無関係な変更があるだけで作業全体を止めず、分離できる対象は進める。

### 公開操作を行う場合の追加確認

1. push や pull request を扱うときは、公開先の remote、upstream（現在の branch が追跡する branch）、公開予定の commit 範囲、既存の pull request を調べる。
   - pull request では、base（比較先 branch）と head（変更を含む branch）を特定する。
   - remote や base を名前だけから推測しない。
2. 公開前には、対象ホストに対応した接続済みサービスのツールやコマンドラインツールで、関係するリモート branch と既存の pull request の状態を調べる。
   - 手元の情報だけでは公開先や commit 範囲を確定できない場合は、必要に応じて `git fetch` でリモート branch の情報を取得する。
   - 情報の取得はネットワーク利用の制約内で行い、制約により取得できない場合は、未確認の情報と、実行できない操作をユーザーに伝える。

## branch作成

- branch を新規作成するとき、または現在の branch の再利用可否を確認するときは、[branch規約と手順](references/branch-rules.md)を読み、その規約と手順に従って進める。

## commit

- commit を作成・修正するときは、[commit規約と手順](references/commit-rules.md)を読み、その規約と手順に従って進める。

## push

### 公開前の確認と実行条件

- push は、明示的に依頼されている場合か、確認済みの依頼を実現する通常の手順として公開まで許可されている場合に行う。
- pull request の作成を依頼された場合は、その pull request に必要な branch 公開が依頼範囲に含まれるかを会話と対象から判断する。
- 公開先・公開範囲が未確定なら、どの remote・branch へ、どの commit を送信してよいかをユーザーに尋ねる。
- 新規 pull request の作成に伴う push の前には、[作成・更新の準備](references/pull-request-rules.md#作成更新の準備)へ進む。
- 公開先 remote、対象 branch、送信する commit 一覧を調べ、依頼範囲外の commit が混在していないことを確かめる。混在している場合は履歴を整理せず、送信する範囲をユーザーに尋ねる。

### 通常の push

- 履歴を書き換えていない場合は、対象を明示して force オプションを付けずに push する。
- 実行後は remote 先端の SHA と送信結果を確認する。

### 履歴書き換え後の push

既に許可された履歴整理等で書き換えた branch を公開する場合は、書き換え前に記録した remote 先端の完全な SHA を期待値として次の順で進める（書き換えの承認と公開操作の承認は、それぞれ共通の依頼範囲の規則で確認する）。

1. push 直前に `git ls-remote <remote> refs/heads/<branch>` で期待値との一致を確かめる。
2. 検証済みの新 HEAD の完全な SHA を指定して実行する。

```text
git push --force-with-lease=refs/heads/<branch>:<old-fullSHA> <remote> <verified-new-fullSHA>:refs/heads/<branch>
```

3. 実行環境が操作を拒否した場合は迂回せず、旧・新 SHA を埋めたコマンドと検証結果をユーザーへ渡す。
4. 実行後は remote 先端の SHA と送信結果を確認する。

### 拒否・競合時の対応

- 拒否や競合が起きたら出力とリモートの状態から原因を調べる。
- 期待した remote 先端との不一致や lease の拒否では、期待値を更新して再試行せず、差分と対応案をユーザーに示す。
- それ以外は許可された範囲で修正・再試行する。
- pull による統合、別 branch への送信、通常 push から履歴書き換えへの切り替えを再試行のために自動実行しない。
- merge が必要なら別作業として相談し、送信先の変更が必要なら変更先と送信範囲を示して判断を求める。

## pull requestの作成・更新

- pull request を作成または更新するときは、[pull requestの規約と手順](references/pull-request-rules.md)を読み、その規約と手順に従って進める。

## 結果報告

- 実施した到達点、branch 名、作成した commit、push 先または pull request の URL、検証結果を該当する範囲で示す。
- 失敗した操作と未実施の操作を成功扱いにしない。
- 残った変更や未解決事項があれば具体的に伝える。
