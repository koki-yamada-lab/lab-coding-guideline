# Saved repliesの設定方法

コードレビューをするときに使う，レビューコメントのラベル化の設定を行います．  
(参考: [CyberAgent AI Lab研修 / Code Review in a Team](https://speakerdeck.com/chck/code-review-in-a-team?slide=27))

## 設定方法

自分のアカウントの`Settings`を開き，左側の`Code, planning, and automaation`のところにある`Saved replies`を開きます．
そこで，`Add a saved reply`で以下の5つを登録してください．

### MUST: 必須


```
![must](https://img.shields.io/badge/review-must-red) [^1]

xxx

[^1]: 修正されないとApproveできません．修正のアクションが必要です．
```

### IMO: 提案

```
![imo](https://img.shields.io/badge/review-imo-orange.svg) [^1]

xxx

[^1]: 個人的な見解や提案です．
```

### NITS: 軽微な指摘

```
![nits](https://img.shields.io/badge/review-nits-green.svg) [^1]

xxx

[^1]: typoなどの軽微な指摘．
```

### FYI: 参考までに

```
![fyi](https://img.shields.io/badge/review-fyi-informational.svg) [^1]

xxx

[^1]: 参考までに共有します．
```

### ASK: 質問

```
![ask](https://img.shields.io/badge/review-ask-yellow.svg) [^1]

xxx

[^1]: 質問です．回答のアクションが必要です．
```