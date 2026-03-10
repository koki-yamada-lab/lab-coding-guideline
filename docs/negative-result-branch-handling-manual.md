# 性能向上が見られなかった機能を扱う場合の運用マニュアル
研究室向け（GitHub / Issue / Branch / PR / Tag 運用）

## 目的
研究では、ある機能や手法を実装しても性能向上が見られないことがよくあります。  
このとき重要なのは、**失敗した知見を失わないこと**と、**`main` を不要な実験コードで汚さないこと**の両立です。

このマニュアルでは、性能向上が見られなかった機能を実装したブランチについて、

- `main` にマージしない場合に何を残すか
- PR と tag でどのように記録するか
- ブランチをいつ削除してよいか
- どのような場合に branch を残すか

を定めます。

---

## 結論

### 原則
**性能向上が確認できなかった機能そのものは、原則として `main` にマージしません。**

ただし、以下は必ず残します。

- 対応 Issue
- 対応 PR
- 実験結果の要約
- 再現に必要な commit SHA
- 必要に応じて tag

### 重要な考え方
- **知見は残す**
- **本流コードには原則入れない**
- **長期保存は branch ではなく PR / tag / Issue で行う**
- **再利用価値が高い基盤改善だけは切り出して別 PR でマージしてよい**

---

## なぜ branch をそのまま残し続けないのか

性能向上が見られなかったブランチを大量に残すと、次の問題が起きます。

- どの branch が現在有効なのか分かりにくくなる
- 「保管用 branch」が増えて見通しが悪くなる
- 古い branch に誤って追加作業しやすくなる
- 実際に残すべき情報が branch 名だけに依存してしまう

branch は本来「作業中の場所」です。  
研究で長期的に残したいのは、**branch そのものではなく、その branch が表す実験知見**です。

したがって、長期保存は原則として

- Pull Request の本文
- Issue の結果記録
- tag
- 必要に応じて実験ログや成果物

で行います。

---

## 研究室の標準フロー

性能向上が見られなかった機能を扱うときは、原則として次のフローに従います。

1. Issue に基づいて branch を作る  
2. 実装・実験を行う  
3. PR を作成する（途中なら Draft でもよい）  
4. 結果を評価する  
5. 採用しないと判断したら、PR と Issue に結果を記録する  
6. 必要なら tag を打つ  
7. PR を merge せずに close する  
8. branch を削除する  
9. 再利用可能な基盤改善だけ別 branch / 別 PR で切り出す

---

## 何を残せば「十分に記録した」と言えるか

最低限、次の情報を残してください。

### 必須
- 対応 Issue 番号
- 対応 PR
- 最終 commit SHA
- 使用した config / 実験条件
- 評価指標
- ベースラインとの差分
- 「採用しない」と判断した理由

### 推奨
- 代表的なログファイルへのパス
- 可視化結果
- 使用データセット名 / バージョン
- 使用した seed
- 実行コマンド
- 実験 ID
- 必要なら tag

---

## 研究室の標準判断

### A. PR は残す
**原則として、失敗した実験でも PR は作成して残します。**

理由:
- 変更差分を GitHub 上で見返せる
- Issue と結びつけられる
- 議論やレビューコメントを残せる
- 後から「何を試したか」を確認しやすい

### B. `main` には merge しない
採用しない機能本体は `main` に入れません。

### C. branch は原則削除する
**記録が十分なら、branch は原則削除します。**

### D. tag は「後で参照しそうな失敗実験」に付ける
すべての失敗実験に tag を付ける必要はありません。  
ただし、次のような場合は tag を推奨します。

- 後で再検討する可能性が高い
- 他メンバーが参照しそう
- 論文執筆時に比較対象になる
- アブレーションの節で再利用しそう
- 実験結果が明確で、将来の再現価値が高い

---

## PR で残すべき内容

PR は merge しなくても重要な記録になります。  
性能向上が見られなかった場合は、PR 本文または最後のコメントに次を残してください。

### PR に書く内容
1. 何を試したか  
2. 何と比較したか  
3. 主な実験条件  
4. 結果  
5. 採用しない理由  
6. 再利用可能な部分があるか  
7. tag を付けた場合はその tag 名

### PR の最終コメント例

```md
## Result summary

This PR was evaluated but will **not** be merged into `main`.

### What was tested
- Added XXXX module to the encoder
- Enabled YYYY regularization during training

### Evaluation setup
- Dataset: ...
- Metric: ...
- Seed(s): ...
- Config: `configs/exp/...yaml`

### Result
- Baseline: 0.812
- This branch: 0.808
- Difference: -0.004

### Decision
Not adopted because no consistent improvement was observed.

### Reproducibility
- Final commit SHA: `abcdef1`
- Optional tag: `exp-fail-123-xxxx-20260309`
```

### PR タイトル例
```text
[Not Adopted] impl/123-add-xxxx-module
```

または

```text
[Negative Result] exp/123-xxxx-module
```

### 推奨 label
必要なら、研究室で次のような label を用意すると便利です。

- `result:negative`
- `status:not-adopted`
- `kind:experiment`
- `needs-split`（基盤改善だけ切り出したい場合）

---

## Issue に残すべき内容

Issue は「その作業が何だったか」を示す親ドキュメントです。  
PR を close しただけでは、Issue 側に結論がまとまっていないことがあります。  
そのため、Issue にも最終結果を追記してください。

### Issue 追記テンプレート

```md
## Final outcome

This approach was implemented and evaluated, but it was **not adopted**.

- PR: #456
- Final commit SHA: `abcdef1`
- Optional tag: `exp-fail-123-xxxx-20260309`

### Reason
No meaningful improvement over the baseline was observed.

### Key metrics
- Baseline: ...
- Trial: ...
- Difference: ...

### Notes
- May be worth revisiting if ...
- Reusable parts were split into PR #457
```

### Issue の閉じ方
Issue を閉じるかどうかは、研究室で次のどちらかに統一してください。

#### 推奨ルール
- **「この仮説を検証する」という作業が完了した**なら、採用しなくても Issue は閉じてよい
- ただし、close 理由が「実装完了」ではなく「不採用で終了」であることを明記する

つまり、Issue は「採用されたか」ではなく、**その作業単位が完了したか**で判断します。

---

## Tag の使い方

## tag を付ける目的
tag は「この実験状態を後で確実に参照できるようにする」ための固定点です。

branch は削除しても、tag があれば対応 commit を簡単に参照できます。

### tag を付けるべきケース
- 代表的な失敗実験
- 将来比較しそうな実験
- 他メンバーが再現する可能性がある実験
- 論文化時に補足的に見返す可能性がある実験

### tag を付けなくてよいケース
- 明らかに途中で捨てた小さな試行
- 再現価値がほぼない短命な branch
- PR / Issue の記録だけで十分なもの

---

## 推奨 tag 形式

研究室では、失敗実験用の tag を次のように統一すると便利です。

```text
exp-fail-<issue-number>-<short-slug>-<yyyymmdd>
```

### 例
```text
exp-fail-123-xxxx-module-20260309
exp-fail-208-alt-loss-20260309
exp-fail-315-probe-ablation-20260309
```

### 命名の意図
- `exp-fail` で失敗実験だと分かる
- Issue 番号で追跡しやすい
- スラッグで内容が分かる
- 日付で同種実験を区別しやすい

---

## 推奨: 注釈付き tag を使う

長期的に参照したい場合は、lightweight tag ではなく**注釈付き tag**を推奨します。  
注釈付き tag には、tagger、日付、メッセージなどの情報を持たせられます。

### 作成例

```bash
git tag -a exp-fail-123-xxxx-module-20260309 <commit-sha> -m "Negative result for issue #123: no improvement over baseline"
git push origin exp-fail-123-xxxx-module-20260309
```

### 直前の commit に付ける例

```bash
git tag -a exp-fail-123-xxxx-module-20260309 -m "Negative result for issue #123"
git push origin exp-fail-123-xxxx-module-20260309
```

---

## PR・tag・branch をどう整理するか

### 標準ケース
もっともおすすめの整理方法は次です。

1. PR を作る
2. 実験結果を PR に追記する
3. 必要なら最終 commit に tag を付ける
4. PR を merge せず close する
5. branch を削除する

これで、次の3層で情報が残ります。

- **Issue**: なぜその作業をしたか
- **PR**: 何をどう試したか
- **Tag**: どの commit を参照すればよいか

### この方法の利点
- `main` はきれいなまま
- branch 一覧が散らからない
- 後から commit を再現しやすい
- 失敗知見が GitHub 上に残る

---

## 実際の作業手順

## パターンA: GitHub UI 中心で行う場合

### 1. PR を用意する
- 対応 branch から PR を作る
- 途中なら Draft PR でもよい

### 2. 実験結果を PR に追記する
- PR 本文を更新する  
  または
- 最終コメントとして結果を追記する

### 3. 必要なら tag を作る
- CLI で tag を作成して push する
- tag 名を PR と Issue に書く

### 4. PR を close する
- merge しない
- `Close pull request` を使う

### 5. branch を削除する
- PR close 後に branch を削除する
- もし後で必要になれば、GitHub 上で branch を restore できる場合がある

---

## パターンB: Git コマンド中心で行う場合

### 1. 最終状態を確認する

```bash
git status
git log --oneline -n 5
```

### 2. 必要なら commit を追加する
結果記録用の README やメモを追加する場合:

```bash
git add .
git commit -m "docs(exp): summarize negative result for issue #123"
```

### 3. tag を打つ

```bash
git tag -a exp-fail-123-xxxx-module-20260309 -m "Negative result for issue #123"
git push origin HEAD
git push origin exp-fail-123-xxxx-module-20260309
```

### 4. PR に結果を書く
- GitHub 上で PR 本文またはコメントを更新

### 5. PR を close する
- merge しない

### 6. branch を削除する

ローカル:

```bash
git checkout main
git branch -D impl/123-add-xxxx-module
```

リモート:

```bash
git push origin --delete impl/123-add-xxxx-module
```

---

## branch を削除してよい条件

以下を満たしたら、branch は削除して構いません。

- PR が存在する
- PR に結果が記録されている
- Issue に結論が追記されている
- 最終 commit SHA を残している
- 必要なら tag を付けている
- 将来も branch 名そのものが必要、という事情がない

---

## branch を残してよい例外

次のような場合は、一定期間 branch を残してよいです。

### 1. 近いうちに再検討する予定がある
例:
- 来週のミーティングで再評価する
- 追加実験を少しだけ行う可能性が高い

### 2. 結果が微妙で、条件を変えれば採用候補になりそう
例:
- seed を増やすと逆転の可能性がある
- 評価条件がまだ十分でない

### 3. 複数人で同じ branch をベースに比較している
この場合は branch をすぐ削除すると困ることがあります。

### 4. まだ PR / Issue / tag の記録が不十分
整理が終わる前に削除しないでください。

### ただし
この場合でも、**永久保存目的で branch を残す**のは避けます。  
再検討期限を決め、最終的には PR / tag / Issue に集約してください。

---

## 基盤改善は切り出してマージしてよい

失敗した仮説そのものは不採用でも、branch 内に次のような有用差分が含まれることがあります。

- ロギング改善
- 可視化改善
- テスト追加
- 設定整理
- 共通ユーティリティの整備
- 再利用可能なリファクタ

このような部分は、**失敗した機能本体と分離して別 PR で `main` に入れてよい**です。

### 推奨手順
1. 元の失敗実験 PR は close する
2. 再利用価値のある差分だけ新しい branch に切り出す
3. 新しい Issue / PR を作る
4. その PR は通常どおりレビュー・マージする

---

## 研究室の推奨ラベル

Issue / PR に次の label があると整理しやすくなります。

### PR 用
- `kind:experiment`
- `result:negative`
- `status:not-adopted`
- `needs-split`

### Issue 用
- `type:experiment`
- `outcome:negative`
- `decision:not-adopted`

研究室で label を増やしすぎたくない場合は、最低限次の2つだけでも十分です。

- `result:negative`
- `status:not-adopted`

---

## 研究室の標準テンプレート

## PR 結果テンプレート

```md
## Result summary

- Decision: **Not adopted**
- Issue: #123
- Final commit SHA: `abcdef1`
- Optional tag: `exp-fail-123-xxxx-module-20260309`

### What was tested
- ...

### Evaluation setup
- Dataset:
- Metric:
- Seed:
- Config:

### Results
- Baseline:
- Trial:
- Difference:

### Reason for rejection
- ...

### Reusable parts
- None
```

## Issue 最終更新テンプレート

```md
## Final outcome

This issue was completed as an experiment, but the proposed change was **not adopted**.

- PR: #456
- Final commit SHA: `abcdef1`
- Optional tag: `exp-fail-123-xxxx-module-20260309`

### Result
- Baseline:
- Trial:
- Difference:

### Conclusion
No meaningful improvement was observed.
```

---

## 研究室の最終ルール

### ルール1
性能向上が確認できなかった機能そのものは、原則として `main` にマージしない。

### ルール2
不採用の実験でも、PR と Issue に結果を必ず残す。

### ルール3
長期保存は branch ではなく、PR / tag / Issue で行う。

### ルール4
branch は、記録が十分であれば原則削除する。

### ルール5
再利用価値のある基盤改善だけは切り出して別 PR でマージしてよい。

---

## 迷ったときの簡易判断表

### Q1. その機能は採用するか？
- Yes → 通常どおりレビューして `main` へ
- No → `main` には入れない

### Q2. 後で見返す可能性が高いか？
- Yes → tag を付ける
- No → PR と Issue の記録だけでもよい

### Q3. branch を残す必要があるか？
- 記録が十分なら削除する
- 近いうちに再検討するなら一時的に残してよい

### Q4. branch 内に再利用価値のある差分はあるか？
- Yes → 別 branch / 別 PR に切り出す
- No → PR close + branch delete

---

## 最小運用
迷ったら、最低限これを実施してください。

1. PR を作る  
2. 結果を書く  
3. 必要なら tag を付ける  
4. PR を close する  
5. branch を削除する  

これが、研究室で最もバランスの良い標準運用です。
