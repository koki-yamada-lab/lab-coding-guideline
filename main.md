---
marp: true
paginate: true
theme: default
size: 4:3
transition: "none"
style: |
    section {
        justify-content: start;
        font-size: 22px;
    }
    section.title{
        justify-content: center;
        text-align: center;
        font-size: 29px;
    }
---

<!-- コメント：画像を中央に配置する centerコマンドを有効に -->
<style>
img[alt~="center"] {
  display: block;
  margin: 0 auto;
}
</style>

<!--_class: title-->

# 研究室のコーディングガイドライン     (GitHubの運用・コードレビュー)

(2026年3月作成)

東京農工大学大学院先進学際科学府
山田宏樹

---

# コーディングガイドライン作成の意図



- 研究コードを再現可能にし，引き継ぎ・共同開発・論文化を円滑にする  
- 研究での手戻りを防ぐ
- コードの品質を保てる開発習慣 (lintやテスト，バージョン管理など) の定着
- 指導教員のフィードバックを受けやすくする

## 研究室メンバー全員がこのガイドラインを遵守すること

相当注意しないとコードの再現性は担保されなくなります．**ルールを遵守することで，研究を始めたての学生でも，コードの品質を高め，再現性を担保できるようになることを目指しています**．

「守破離」という言葉があるように，まずは**ルールを遵守することで実装の「型」を身につけ，応用できるようになること**を目指しましょう．ルールを課している意図がわからない・運用上問題が発生している場合は，適宜指導教員に伝えてください．場合によっては，ガイドラインの変更を検討します．


---

# 前提知識

以下の講義資料を学んでいることを前提としています．

- [Git・GitHubの実践 - 人工知能応用特論Ⅰ 第2回](https://www.docswell.com/s/2625216247/KJQVWN-tuat_ais_mlds2)
- [uvを使ったPython環境構築-人工知能応用特論Ⅰ 第3回](https://www.docswell.com/s/2625216247/Z2Q3YV-2025-10-22-170737)
- [Dev Containerによる開発環境の構築-人工知能応用特論I 第4回](https://www.docswell.com/s/2625216247/KEYDXG-2025-11-02-173012)
- [VS Codeを活用した開発 -人工知能応用特論Ⅰ 第5回](https://www.docswell.com/s/2625216247/ZX6764-2025-11-06-190151)
- [読みやすいPythonコードの書き方 (Ruff・命名規則・型ヒント) - 人工知能応用特論Ⅰ 第6回](https://www.docswell.com/s/2625216247/52Q6J9-2025-11-11-194450)
- [pytestを使ったテストコードの書き方 - 人工知能応用特論Ⅰ 第7回](https://www.docswell.com/s/2625216247/5EY3VN-2025-11-27-194038)
- [機械学習プロジェクトにおける実験管理](https://www.docswell.com/s/2625216247/ZQXY9J-2026-02-02-185832)


---

# 目次

## [GitHubの運用ルール](#githubの運用)

- リポジトリのルール
- GitHub flowに基づく開発

## コードレビュー

- Copilotによるコードレビュー
- 教員によるコードレビュー

## 運用例: 研究における実装の流れ

## ディレクトリ構成

- Pythonの場合
- Matlabの場合

---

# GitHubの運用

---

# GitHubの運用の意図

## 1. "Working Out Loud"の思想

- 自身の作業プロセス，思考，困り事等をチームへオープンに共有する仕事術
- 作業が途中であってもチームメンバーの目に触れる場所にアウトプットする

研究室で`esa`を導入して進捗報告等を共有しているのも，これが理由です．
**GitHubでは，実装の作業プロセスやコードを共有します**

### メリット

- 作業が可視化される → 早期にフィードバックを得やすくなる
- 作業の結果だけでなく過程における思考のプロセスも可視化される
- リモートワーク環境でも，チーム内での知識共有がしやすくなる

### 参考になるサイト

- [Working Out Loud 大声作業（しなさい）、チームメンバー同士でのトレーニング文化の醸成](https://blog.studysapuri.jp/entry/2018/11/14/working-out-loud)
- [自分が大切にしている Working Out Loud という考え方](https://developers.freee.co.jp/entry/working-out-loud)

---

## 2. コードの品質の担保

研究における成果物は主に「論文」と「コード」
しかし，卒業生のコードが失われていたり，再現性がないのはよく見る光景...
→ **GitHubを普段から使っておけば，こういった問題を回避できる**

### Git/GitHubでコードを管理する方法を学ぶ

- Git/GitHubはソフトウェア開発において必須のツール
- 昨今注目を集めている`Claude Code`や`Codex`を使った開発でも必須
- 学生のうちから，これらを活用した開発方法を身につけましょう．

**研究でGit/GitHubを使っていけば，自然とスキルが身についてきます**！

---

# GitHubリポジトリのルール

## 研究室のリポジトリテンプレートを利用する

新しくリポジトリを作るときには，研究室のテンプレートを使いましょう．テンプレートリポジトリを開き右上の緑色の`Use this template`を選ぶとこのテンプレートを使ってリポジトリを作ることができます．

### `lab-template-python`

python用のテンプレート．パッケージ管理は`uv`で行う．デフォルトで`ruff`, `pytest`が入っている．`pyproject.toml`，`vscode`のデバッグや保存時に`ruff`が自動で走る設定等がなされている．

### `lab-template-python-devcontainer`

`devcontainer`の設定がなされたpython用のテンプレート．深層学習を使うプロジェクトだと`cuda`をdockerで指定できて何かと便利なので，このテンプレートを推奨．このテンプレートを使う場合はdockerの設定をしておく必要がある．

---

### `lab-template-matlab`

MATLAB用のテンプレート．MATLABのProject機能を使うようにしており，Pathの設定が楽になる．

---

## リポジトリ名は小文字+ハイフン区切りで統一する

理由としては，**リポジトリのURLが読みやすくなるため**です．
Google Search CentralはURL中の単語区切りとしてアンダースコアではなくハイフンを推奨しています．

参考：[ハイフンなの!?アンダースコアなの!?](https://qiita.com/west-hiroaki/items/2724a7bafd97c8f1a1ed)

ただし，pythonのパッケージ名は`snake_case`とするようにしましょう．
例を挙げると，以下のようにしましょう:

- GitHubリポジトリ名: `lab-code-guide`
- `pyproject.toml`のproject名: `lab-code-guide`
- package名（srcレイアウトで使うディレクトリ名）: `lab_code_guide`

## リポジトリはprivateにする

研究のコードは論文がオープンになってから公開しましょう．`public`にしてしまうと誰でもプロジェクトの中身が見られるようになってしまいます．

---

## Pull Requestの設定をする

研究室ではmerge方法を「Squash merge」とし, 「merge後は作業ブランチを削除」する運用にしています．この運用のために以下の設定を行います．

## 設定手順

1. 自分のリポジトリをGitHubで開き，`Settings → General`を開く
2. `Pull Requests`の項目で，`Allow merge commits`と`Allow rebase merging`のチェックを外し，`Allow squash merging`にチェックを入れる
3. `Automatically delete head branches`にチェックを入れる

![w:400 bg right:40%](figs/setting_pull_requests.png)

---

## `main`への直接pushを禁止する

研究室では`GitHub flow`に基づいた開発を行うので，`main`への直接pushを禁止しています．これは，`main`を常にバグのない綺麗な状態に保つためです．
(GitHub OrganizationのTeam planへの加入が必須．教育機関は申請すれば無料)

## 設定手順

1. 自分のリポジトリをGitHubで開き，`Settings → Rules → Rulesets`で右上の緑のボタンの`New ruleset`をクリックし`New branch ruleset`を選ぶ
2. Ruleset Nameを`protect_main`とします
3. `Enforcement status`をActiveにします．
4. Target branchesで`Add target`で`include default branch`を追加する
（これで`main`ブランチが対象となる）．
5. `Branch rules`で`Restrict deletions`と，`Require a pull request before merging`，`Block force pushes`をチェックを入れる．ただし，`Require a pull request before merging`で`Required approvals`は0にする（approvalの強制をするとそれがボトルネックになってしまうため）．

---

# GitHub flowで開発を進める

研究室ではGitHub flowに基づいて実装を行います．

## 1. Issueを作成する

実装をするときにはまずissueを作成します．これは作業を明確化したり，作業内容を整理するのに役立ちます．また作業を追跡しやすくもなります．

Issueの作成手順: 作業するリポジトリの`Issues`から`New issue`をクリック

![w:500 center](figs/issue_template.png)

---

表示されるissueのテンプレートから作業内容に沿ったものを選んで記入する

- 実装 [IMPL]：機能の追加や修正，リファクタリングするときはこれを選ぶ
- 実験 [EXP]：性能評価や可視化をする時にはこれを選ぶ
- スパイク [SPIKE]：実装に必要な文献の調査や試作を行う
- バグ報告 [BUG]：直さないといけないバグを見つけたときに選ぶ
- ドキュメント [DOCS]：まとまったドキュメンテーションを行う時に選ぶ

### Issueのタイトル

Issueのタイトルは[上記のテンプレートのラベル] 作業内容としてください．
例えば

- `[IMPL] 計測データの読み込みの実装`
- `[EXP] CNNベースの手法の計測データに対する性能評価`

### Issueの規模

Issueは最大でも1週間で終わる作業内容にしましょう．それ以上かかるタスクであれば，issueを分割しましょう．

---

### 補足: Issueテンプレートについて

- Issueのテンプレートは`.github`リポジトリの`.github/ISSUE_TEMPLATE`で設定することで，Organization全体のリポジトリでIssueのテンプレートが使えるようになっています．
（`.github`リポジトリはpublicにしないと設定は反映されないはず）
- 個別のリポジトリに`.github/ISSUE_TEMPLATE`を置くと，Organizationの設定よりもリポジトリ内の設定が優先される仕様です．

---

## 2. ブランチを作成する

先ほど作ったIssueを開くと右側に`Create a branch for this issue or link a pull request`をクリックするとブランチを作成できます．

### ブランチの命名規則

作業ブランチは次の形式に統一します

```
<type>/<issue-number>-<short-title>
```

`<type>`: issueでつけたラベル`impl`, `exp`, `spike`, `bug`, `docs`
`<issue-number>`: デフォルトのブランチ名に入っている数字がIssue number
`<short-title>`: 作業内容を英語で短く書く

例：

- `impl/1-add-ptycho-loader`
- `exp/12-ablation-cnn-classification`

---

`Create a branch for this issue or link a pull request`からブランチを作成すると，GitHub上でブランチが作成される．その際，以下のようなコマンドが表示されるので，ローカルリポジトリのターミナルで実行し，ローカルリポジトリにブランチを同期させる．

```
git fetch origin
git checkout <branch-name>
```

---

## 3. 作成したブランチで作業を進める

Issueで記述した内容について実装を進めていきます．ここで大事なのが，
**Issueに記述した実装のみを行い，スコープ外の項目に関して実装はしない**
ことです．これが守られないと以下の不都合が生じます

- Issue (やるべき作業の定義)，ブランチ（そのIssueを実装する場所），Pull Request (そのIssueがどう解決されたか)の対応が崩れる
- やるべき作業のテスト等がおろそかになる
- レビュー負荷が上がる．どこが本来の目的の実装が不明瞭になる
- バグ発生時の切り戻しが難しくなる

なので，

**1つのブランチ / PR では，原則として対応する Issue に明記されたスコープだけを扱う．追加作業が必要になった場合は，Issue を更新するか，別 Issue・別ブランチに分ける**

ことを徹底してください．

---

### コミットについて

研究室でのGitHub flowでは，Squash mergeをすることをルールとしています．
(`main` の履歴をsquash merge 後の PR 単位で管理したいため)

なので，**コミットは厳密に美しく保つ必要はないですが，少なくとも作業内容が分かるメッセージを付ける**ようにしましょう．

以下のようなコミットメッセージをつけることを推奨します．

- `feat: add load function` (`feat`は機能追加を表す)
- `chore: fix typos` (`chore`は軽微な修正を表す)
- `wip: implement baseline` (`wip`は作業途中 (work in progress)を表す)
- `fix: shape bug` (`fix`はバグ修正を表す)
- `docs: add readme for experiments` (`docs`はドキュメントの変更を表す)
- `test: test_load_data` (`test`はテストコードの追加を表す)

[参考: semantic commit messages](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)
[参考: Commit Message Format](https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md)

---

## 補足：実装・検証していらないとわかった機能をどうするか？

例えば，「性能向上すると思って実装した前処理手法が全然意味がなかった」ということが研究ではよく起こります．このような場合，**その機能は`main`にマージしない方が良い**です．今後使わない機能が`main`に紛れこむと，他の人がコードを読むときに混乱してしまいます．ですが，PRやIssueに知見は残しましょう．

その機能を採用しないと判断をしたら，

1. Pull Request (PR) とIssueに結果を記録する
2. 必要ならtagを打つ
3. PRをmergeせずにcloseする
4. branchを削除する

手順が多いので，詳細は[こちら]()を参照してください．

---

## 4. Pull requestを作成する

実装とテストが完了したら，Pull Request (PR) を作成しましょう．
リポジトリの`Pull requests → New pull request`から作成できます．
PRのテンプレートを設定しているので，書かれている項目を記載しましょう．

[研究室のPRテンプレート](https://github.com/koki-yamada-lab/.github/blob/main/.github/PULL_REQUEST_TEMPLATE.md)

### PRのタイトルの命名規則

PRのタイトルは以下の形式で統一します:

```
<type>(<scope>): <summary>
```

`<type>`: issueでつけたラベル`impl`, `exp`, `spike`, `bug`, `docs`と同じものを選ぶ
`<scope>`: 作業の中心となるスコープを書く
`<summary>`: merge後に何が追加されるのかを書く

例：

- `impl(data): add data loader of measured data`
- `exp(synthetic_data): experiments sparse regularization`

---

### PRの記載に関する注意事項

- 作業内容の種別を「実装」か「実験」を選んで，それに紐づく入力項目を記載しましょう．
- PR内で`Fixes #<issue-number>`を記載しておくと，mergeされたタイミングで自動で対象のissueがcloseされます．なので，「関連Issue」の項目で`<issue-number>`を忘れずに記載しましょう．
- セルフチェックをして，記載事項が守れているかを確認しましょう．

---

## (補足) Draft pull requestについて

ブランチで作業しているときに，まだ作業は完了していないけどPRを出して，他のメンバーや教員に意見を聞きたい場合があると思います．その時は**draft pull request**を出しましょう．

### Draft Pull Request

Draft PRは通常のPRと違って，作業途中に出すPRです．Draft PRの場合，mergeができないようになっており，`CODEOWNERS`による自動レビュー依頼もでません．

[参考: ドラフトプルリクエスト](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#draft-pull-requests)


### 作成方法

通常のPRと作成方法は同じで，緑のボタンをプルダウンして`Create draft pull request`を選べば，Draft PRが作られます．

![w:250 bg right:25%](figs/draft_pull_request.png)

---

## 5. コードレビューを受ける

コードレビューに関しては，あとでまとめて説明をします．


---

## 6. `main`へmergeする

コードレビューも完了したら，`main`へmergeしましょう．[Pull Requestの設定](#pull-requestの設定をする)でしたように，merge方法は`squash merge`になっています．また，merge後は自動で作業ブランチが削除されます．

### mergeの手順

1. 対象のpull requestを開く
2. コードレビューに対応したことを確認する
3. 下の方にある緑色のボタン`Squash and merge`をクリックする
4. `Commit message`はPRタイトルと同じにし，`Extended description`は原則空白のままで良いです．必要であれば1-3行の短い補足を書きます．
5. `merge`後は自動で作業ブランチが削除されます．

マージ後にブランチを自動で消す設定にしているのは，**ブランチが残っているとどれがアクティブなブランチなのかわかりにくくなる**ためです．

---

## ここまでで研究室のGitHub flowの1サイクルが完了です．この1-6の手順を繰り返していくことで，実装を進めていきます．

### 実装の流れのおさらい

1. Issueを作成する
2. ブランチを作成する
3. 作成したブランチで作業を進める
4. Pull requestを作成する
5. コードレビューを受ける
6. `main`へmergeする

---

# コードレビューについて

---

# コードレビューの意図

研究室に入ったばかりの学生は，研究においてどうプログラムを書いていけば良いかわからず，よく知られたアンチパターンを踏んでしまいがちです（山田もそうでした）．コードレビューが受けられる環境だと，研究の手戻りが発生しにくくなったり，コードの再現性も保たれやすくなります．

### コードレビューを阻む壁

**レビュー可能なメンバーの不足**: 企業だとシニアエンジニア等がレビューを担当してくれますが，うちの研究室だと人手が足りません（ビッグラボなら可能?）

**レビューがボトルネック化**: コードレビューを待っている時間がボトルネックになってしまいます．1人のPIが全メンバーのコードレビューを担うのは非現実的ですし，コードレビューが遅れると形骸化しそうです


### → AIによるレビュー + 教員によるレビューのハイブリッドで運用します

---

# コードレビューの運用方法

## GitHub Copilotによるレビュー

Pull requestでreviewerとしてCopilotを割り当てることができます．最近のAIレビューの進歩はすごいので，十分良い精度でレビューを行ってくれます．**Mergeを行う前にPull requestでcopilotに必ずレビューしてもらいましょう**．

## Pull requestでCopilotをReviewerに割り当てる

Pull requestの画面右あたりに`Reviewers`というセクションがあるので，そこでCopilotを割り当てるとコードレビューが利用できるようになります．

[参考：GitHub Copilot を使ったコードレビュー](https://docs.github.com/ja/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review)

![w:200 bg right:20%](figs/copilot_review.png)

---

## (補足) Copilotによる自動コードレビューをする設定

`main`ブランチに直接pushを禁止する設定`protect_main`の中に，`Automatically request Copilot code review`という項目があるので，これをチェックするとそのリポジトリではpull requestが作られると自動でcopilotによるレビューが実行されます．

[参考: Configuring automatic code review for a single repository](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/configure-automatic-review#configuring-automatic-code-review-for-a-single-repository)


## GitHub Copilotの仕様

GitHubのProプランでGitHub Copilotのレビューを利用できます．1回のレビューごとにPremium rquestを1つ消費します．これは，GitHub Organizationではなく，個人のアカウントに対してPremium rquestが消費されます．Premium rquestは月あたり300あるので，レビューを利用しすぎなければ十分足ります．GitHubのProプランはGitHub Educationで申請すれば学生・教員は無料で使えます．
(2026年3月の情報です)

[参考: About GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agents/code-review)

---

## (補足) GitHubのBudgetについて

GitHub Copilotにお願いしすぎてPremium rquestを使い切っても，Budgetが正しく設定されていれば追加請求されることはありません．自分のGithubアカウントの`settings → Billing and licensing → Budgets and alerts`のところで，以下のように全ての項目のbudgetが0になっていたら追加請求されることは無いです．デフォルトではbudgetが0円になっているはずですが，確認しておきましょう．

![w:500 center](figs/budgets.png)

---

# 教員によるレビュー

教員が全メンバーの全PRにコードレビューするのは不可能なので，教員によるレビューを以下のタイミングで依頼してください．

### 1. GitHub flowを初めて実践するメンバーの最初の3回のPR

正しくGitHub flowが実行できてるか？，PRの粒度は適切か？
などをチェックし，フィードバックするためです．

### 2. 研究対象とする課題のベースライン手法の実装を完了したとき

研究では，まず対象とするタスクに対して，ベースラインとなる手法の実装に取り組むことが多いです．例えば，X線ナノイメージングにおける位相回復では，「計測データの読み込み」，「変数・アルゴリズムの初期化」，「ベースラインとなる位相回復手法」，「可視化」，「性能評価」を実装する必要があり，これら一連のパイプラインを実装してようやく提案手法の検証等を行えるようになります．この一連のパイプラインが完成したタイミングでコードレビューを行うことで，致命的な勘違いや実装ミスがないかをチェックし，どうモジュール化していけば良いかをフィードバックします．

---

### 3. 提案手法がおおよそ固まり，本格的に論文に載せる実験を開始するとき

論文に載せる実験は特に再現性を担保することが重要なので，本格的に実験を開始するときにコードレビューを行います．以下の項目について確認し，フィードバックします．

- 実験設定がconfig化されているか？
- 実験の再現に必要な情報が保存されているか？
- 必要な中間ファイル等が保存されているか？
- tainなどのメインの処理と図の作成のプログラムが分離されているか？

### もちろん上記以外のタイミングでもレビューして欲しい内容があれば，PRやdraft PRを出して，slackの`#実装関連`に連絡してくれれば対応します！

---

# レビューのお作法

## Reviewer (レビューする人)

- 人ではなくコード/設計/再現性にコメントしましょう．**攻撃的なコメントは絶対NGです**．
- 指摘は「理由＋提案」をセットで書きましょう．
- コメントに対してラベルをつけましょう．(後述します)

## Reviewee (レビューを受ける人)

- Pull requestを出す前にちゃんとセルフレビューをしましょう．
- レビューコメントを受け入れる場合には，忘れずちゃんと対応しましょう．対応が完了したら，レビューコメントに対して「修正しました」等のメッセージを入れることで忘れづらくはなると思います．
- レビューコメントを受け入れない場合には，レビューコメントに対して自分の考えをコメントしましょう．このときも**攻撃的なコメントは絶対NG**です．

---

# レビューコメントのラベル化

レビューコメントにラベルをつけることで，重要度・優先順位が伝わりやすくなります．([参考：CyberAgent AI Lab研修 / Code Review in a Team](https://speakerdeck.com/chck/code-review-in-a-team?slide=27))


- `must`: 必須．修正のアクションが必要です．
- `ask`: 質問．回答のアクションが必要です．
- `imo`: 提案．個人的な見解や提案です．
- `nits`: 軽微な指摘．typoなどの軽微な指摘です．
- `fyi`: 参考情報．参考までに情報を共有します．

### ラベルを`Saved replies`に設定する

これらのラベルをGitHubの`Saved replies`に登録すると，レビューコメントをするときに便利です．設定方法は[こちら]()にまとめています．


---

# レビューの観点

[Google's Engineering Practices documentation 日本語訳](https://fujiharuka.github.io/google-eng-practices-ja/ja/review/)より引用

- **設計**: コードはうまく設計され、そのシステムにとって適切か？
- **機能性**: コードは作成者の意図通りに動作するか？ユーザーにとってコードの挙動は適切か？
- **複雑さ**: コードはもっとシンプルにできるか？コードを作成した開発者があとになってもう一度そのコードに触れたとき、理解しやすく使いやすいか？
- **テスト**: そのコードには、正確で、うまく設計され、自動化されたテストがあるか？
- **命名**: 変数名、クラス名、メソッド名などに明解な名前を選んだか？
- **コメント**: コメントは明解で有益か？
- **スタイル**: コードはスタイルガイドに準拠しているか？
- **ドキュメント**: 関連するドキュメントも更新してあるか？

---



---

# Pull requestの参考資料

以下の資料が参考になります．

[GitHub Docs: pull requestを作成](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
GitHub公式サイトでpull requestの作成方法が説明されています

[GitHub Docs: pull requestでの変更をレビューする](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)
GitHub公式サイトでpull requestでの変更をレビューする方法が説明されています

[CyberAgent AI Lab研修 / チーム開発から学ぶコードレビューのお作法](https://speakerdeck.com/chck/code-review-in-a-team)
CyberAgentのAI Labの研修資料が公開されています．コードレビューのお作法やベストプラクティスがまとまっているので，チーム開発をする人は必見です

---


---

