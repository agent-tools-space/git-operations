# 依存するbranchのstack連結

- 新しいbranchが必要で、先行branchの変更に依存する作業では、`gh stack`で親branchと新しい子branchを連結する。
- branch名は、呼び出し元の[branch規約と手順](branch-rules.md)に従う。

## 前提と状態確認

- GitHub CLIと`gh-stack`拡張が必要となる。
- 利用できない場合は、その旨と、拡張を導入して進めるか通常のbranch作成へ切り替えるかの選択肢をユーザーに示す。
- 導入や切り替えは、依頼範囲と許可を確認してから行う。

- 実行時は`gh stack --version`と`gh stack --help`、使用する`init`、`add`、`view`のヘルプを確認する。
- この手順は`github/gh-stack v0.1.0`のローカルヘルプと同版の公式資料に基づく。
- 導入済みの版が異なる場合は、その版のヘルプと公式資料で、コマンド、フラグ、副作用、判定に使う出力がこの手順と同等かを確認する。
- 同等と確認できない操作は実行せず、確認できなかった挙動をユーザーに伝える。
- 最新版の説明から導入済みの版の挙動を推測したり、無断で更新したりしない。

- 現在のbranch、親にする先行branch、stackの基点となるbranch（trunk）を確認する。
- 親と連結対象は、呼び出し元のbranch規約で確認した依存関係に従う。
- trunkは適用されるプロジェクト規約とユーザーの指定に従う。
- 指定がなければ、既存stackのメタデータ、親branchの分岐元や既存pull requestのbase、remoteのHEADやホスト側の既定branchを調べ、親branchに適した基点を特定する。
- 候補が食い違う場合や特定できない場合は、どのbranchをtrunkにするかユーザーに確認する。
- `main`や`develop`という名前だけで決めない。

- 既存の変更とステージ状態を保護できることを確かめて、親branchへ切り替える。
- 保護したまま切り替えられない場合は、その問題を説明し、ローカル変更の扱いと作業場所をユーザーに確認する。
- 切り替えのためにstashやresetなどを便宜的に使わない。

- 親branch上で`gh stack view --json`を実行し、その親のstack登録状態と順序を確認してから、以下の手順を選ぶ。
- 未登録かどうかは、非ゼロの終了コードと`current branch "<branch>" is not part of a stack`というメッセージを照合して判定する。
- 終了コードの数値だけで未登録と判定しない。
- 出力中のbranch名と実際の現在branchを照合し、読み込み失敗など別のエラーが出ていないことを確かめる。
- 複数のstackから選択を求められた場合は対象を特定し、未登録と確認できないエラーでは初期化を続けない。

- v0.1.0の実装では、JSONの`currentBranch`が現在のbranch名、`branches[].name`が下位から上位へのbranch名の並びである。
- 指定した親がその並びに含まれるか、親より後ろに子があるかを調べ、親が最上位か途中の層かを判定する。
- JSONの`head`と`base`はcommitのSHAであり、branch名として扱わない。
- 他の版で項目や順序を確認できない場合は推測せず、その版のヘルプと実装・公式資料で確かめる。

- 登録済みのstackに対する`view --json`は、pull request情報の同期やローカルメタデータの保存を行う場合がある。
- 参照目的の実行でも、ローカル状態の読み取りだけで完結すると想定しない。

## 親の登録状態に応じた作成

- 親がまだstackに登録されていない場合は、trunkと親を明示して初期化する。

```text
gh stack init --base <trunk> <existing-parent> <new-child>
```

- branchは下位から上位へ、親、子の順に指定する。
- `init`は既存branchを取り込み、存在しないbranchを作成する。

- `init`は、競合の解消方法を記録して再利用する`git rerere`を有効にする。
- 実行前に`git config --show-origin --get rerere.enabled`で現在の設定と設定元を調べる。
- 有効化の設定変更が必要な場合は、その影響をユーザーに説明し、既に得ている許可で実行できるかを確認する。
- 許可を確認できなければ、rerereを有効にしてよいかユーザーに確認してから`init`を実行する。
- 確認済みの許可を再度求めない。

- 親が既にstackの最上位にある場合は、親branch上で、明示した名前の子を追加する。

```text
gh stack add <new-child>
```

- `add`は現在のstackの最上位からbranchを作成する。
- 親が途中の層にある場合は、最上位へ連結せず、どの親子関係にするかをユーザーに確認する。
- 履歴や既存の層を編集して合わせる手順は、ここでは扱わない。

- branch作成とcommitは分ける。
- `add`の`-A`、`-u`、`-m`を使って変更を追加・commitせず、既存のユーザー変更を保つ。

## 作成後の確認と公開操作

- `gh stack view --json`、現在のbranch、`git status`を確認する。
- 期待した親子の順序とbranchが作成され、既存の変更・ステージ状態が保たれたことを確かめる。
- 期待と異なる場合は、実際のbranchと順序、変更・ステージ状態を調べ、原因と期待との差、対処方針と作成済みbranchの扱いをユーザーに確認する。
- stackの親子関係や層の再編成は、この手順では扱わない。

- 公開操作の定義と実行条件は[Skill本文](../SKILL.md)に従う。
- stackの連結だけを依頼された場合は、作成と確認で終える。
- 公開操作、`gh stack sync`などの独立した同期コマンド、履歴編集、mergeなどを、branch作成の続きとして実行しない。
- 確認に使う`view --json`内部の情報同期は、この独立した同期コマンドとは区別する。

- `submit`はstack全体のpush、pull requestの作成、既存のpull requestのbase変更、GitHub上のstackの作成・更新をまとめて行う。
- stack全体の公開を明示的に依頼された場合も、実行前に[pushの規約と手順](push-rules.md)と[pull requestの規約と手順](pull-request-rules.md)を必ず読み、両方を適用する。
- そのうえで、各branchの送信範囲と依頼外のcommit、各pull requestのbase/head、タイトル、本文、下書き状態を確認する。

- v0.1.0の`submit`は内部でfetchしたSHAを`--force-with-lease`の期待値に使い、書き換え前に記録したremote先端のSHAを固定して渡せない。
- 公開済み履歴を書き換えたbranchでは`submit`を使わず、[履歴を書き換えたbranchの公開](push-rules.md#履歴を書き換えたbranchの公開)に従って固定した期待値によるpushをbranchごとに行い、許可されたpull request操作を個別に行う。
- 他の公開コマンドも、記録した期待値を固定できなければ履歴書き換えの公開には使わない。

- v0.1.0の`submit`は、非対話端末では`--auto`と同様に編集画面を省略してタイトルを自動生成し、`--open`を指定しなければ新しいpull requestを下書きで作成する。
- 実行方法にかかわらず、各pull requestの内容と状態は通常のpull request規約に従って準備し、`submit`の自動生成値をそのまま採用しない。

- 準備した内容と状態が反映され、同規約を満たせることを実行前に確かめる。
- 確認できなければ`submit`を実行せず、満たせない規約と実行上の制約をユーザーに伝える。
- 実行後も同規約の事後確認を行う。

- `link`も指定branchのpushやpull requestの自動作成を伴うため、連結を確認する目的だけで実行しない。

- 公開操作を依頼された場合は、Skill本文の依頼範囲と同意の確認に加え、公開先で`gh-stack`による公開操作が利用できるかを確認する。
- v0.1.0の公式資料では、GitHubのprivate previewでstack機能が有効なリポジトリであることを、公開操作の利用条件としている。
- GitHub Enterpriseでの公開操作は未確認である。
- 利用可否を確認できない環境では、その点をユーザーに伝え、通常のpushなどへ切り替えるかを確認する。
- ローカルでbranchを連結するだけの場合、公開操作の利用条件を調べるための外部問い合わせは不要である。
- ただし、前述の`view --json`自体が行う情報同期とは区別する。

## 根拠と検証範囲

- [gh-stack v0.1.0の公式資料](https://github.com/github/gh-stack/tree/v0.1.0)
- [initの実装](https://github.com/github/gh-stack/blob/v0.1.0/cmd/init.go)
- [addの実装](https://github.com/github/gh-stack/blob/v0.1.0/cmd/add.go)
- [viewの実装](https://github.com/github/gh-stack/blob/v0.1.0/cmd/view.go)
- [stackの順序と親の実装](https://github.com/github/gh-stack/blob/v0.1.0/internal/stack/stack.go)
- [submitの実装](https://github.com/github/gh-stack/blob/v0.1.0/cmd/submit.go)
- [pushとleaseの実装](https://github.com/github/gh-stack/blob/v0.1.0/internal/git/gitops.go)

- 確認したのは、導入済み拡張の版、ローカルヘルプ、同版の公式資料・実装と、stack未登録のbranchに対する`view --json`の出力である。
- 登録済みstackのJSON項目と順序は同版の実装で確認した仕様であり、実際の出力は今回確認していない。
- 終了コードはPowerShellで実行直後の`$LASTEXITCODE`から取得し、今回の環境では2だった。
- この数値を他の版や環境へ一般化しない。
- stackの初期化・追加・公開操作は実行していない。
