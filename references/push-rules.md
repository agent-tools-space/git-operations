# pushの規約と手順

## 依頼範囲と実行前の確認

- pushは、明示的に依頼されている場合か、確認済みの依頼を実現する通常の手順として公開まで許可されている場合に行う。

- pull requestの作成を依頼された場合は、そのpull requestに必要なbranch公開が依頼範囲に含まれるかを会話と対象から判断する。
- 公開先・公開範囲が未確定なら、どのremote・branchへ、どのcommitを送信してよいかをユーザーに尋ねる。
- 新規pull requestの作成に伴うpushの前には、[作成・更新の準備](pull-request-rules.md#作成更新の準備)へ進む。

- 公開先remote、対象branch、送信するcommit一覧を調べ、依頼範囲外のcommitが混在していないことを確かめる。
- 混在している場合は履歴を整理せず、送信する範囲をユーザーに尋ねる。
- 通常は対象を明示してforceオプションを付けずにpushする。

## 履歴を書き換えたbranchの公開

- 既に許可された履歴整理等で書き換えたbranchを公開する場合は、書き換え前に記録したremote先端の完全なSHAを期待値とする。
  - push直前に`git ls-remote <remote> refs/heads/<branch>`でその値との一致を確かめ、検証済みの新HEADの完全なSHAを送る。

```text
git push --force-with-lease=refs/heads/<branch>:<old-fullSHA> <remote> <verified-new-fullSHA>:refs/heads/<branch>
```

- 書き換えの承認と公開操作の承認は、それぞれ共通の依頼範囲の規則で確認する。
- 実行環境が操作を拒否した場合は迂回せず、旧・新SHAを埋めたコマンドと検証結果をユーザーへ渡す。

## 事後確認

- 実行後はremote先端のSHAと送信結果を確認する。
- pushでremote branchの先端が更新されたことを確認したら、そのbranchをheadとする既存のopenなpull requestごとに、最新の本文を取得する。[本文の記載規約](pull-request-rules.md#本文)に沿って、push後のpull request全体の差分と実施済みの検証結果に本文が合っているか確認する。
  - 修正が必要で、本文の更新も明示的に依頼されている場合は、修正を反映して[事後確認](pull-request-rules.md#事後確認)を行う。pushだけの依頼では、対象のpull requestのURL、修正理由、修正案を報告する。
  - 修正が不要なら、対象のpull requestのURLとその旨を報告する。対象のpull requestの特定や本文・差分の取得ができなかった場合は、確認できなかった範囲を報告する。

## 拒否・競合時の対応

- 拒否や競合が起きたら出力とリモートの状態から原因を調べる。
- 期待したremote先端との不一致やleaseの拒否では、期待値を更新して再試行せず、差分と対応案をユーザーに示す。
- それ以外は許可された範囲で修正・再試行する。
- pullによる統合、別branchへの送信、通常pushから履歴書き換えへの切り替えを再試行のために自動実行しない。
- mergeが必要なら別作業として相談し、送信先の変更が必要なら変更先と送信範囲を示して判断を求める。
