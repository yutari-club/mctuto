### @explicitHints true

# アクティビティ 1 - 止まって進もう

```python
loops.pause(2000)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
agent.detect(AgentDetection.BLOCK, FORWARD)
```

## ステップ 1
**パート 1:** エージェントの左側にブロックが**ある**ときだけ動くようなコードを書いてみよう。<br>
条件には`||agent: agent detect||`コマンドを使ってみよう： 
```python
agent.detect(AgentDetection.BLOCK, LEFT)
```
### ~ tutorialhint
**コマンドの意味**<br>
`agent.detect(AgentDetection.BLOCK, 方向)` … 指定した方向にブロックがあるかを調べるよ。あれば `True`、なければ `False` になるよ。<br>
`if 条件:` … 条件が `True` のときだけ、その下の字下げしたコードを動かすよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。<br>
`for i in range(回数):` … その下の字下げしたコードを、回数だけくり返すよ。

**使****う方向****の名前**
- `LEFT` … 左
- `FORWARD` … 前

## ステップ 2
**パート 2:** エージェントの左側にブロックが**ない**ときに動くようにコードを編集しよう。<br>
条件の前に**not**演算子を追加してやってみよう。 
### ~ tutorialhint
**記号****の意味**<br>
`not 条件` … 条件の `True` と `False` を反対にするよ。「〜がない」ときに使えるよ。

## ステップ 3
**パート 3:** `||loops:pause||`コマンドの後で、最後の金ブロックに到達するためにエージェントを再び動かしてみよう。

### ~ tutorialhint
**コマンドの意味**<br>
`loops.pause(2000)` … 指定した時間だけ待つよ。

**1000**msは**1**秒だよ。

```template
//下の行をあなたのコードに置き換えてね #
//forループを7に設定                            |パート 1
//下の条件にNOT演算子を追加          |パート 2
//if条件文とエージェント検知条件|パート 1
//エージェントを前に動かす                  |パート 1
//if条件文とエージェント検知条件                |パート 3
loops.pause(2000)
//エージェントを前に動かす                                  |パート 3
//ループの終わり
```
