### @explicitHints true
 
# アクティビティ 2 - 左か右かな？ 

```python
agent.inspect(AgentInspection.BLOCK, FORWARD)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
```

## ステップ 1
**パート 1:** `||logic:もし〇〇なら||`条件文を使って、エージェントが看板に到達したときに左に曲がって、<br>
それから金ブロックの上に前進するコードを書いてみよう。<br>
条件として`||agent:エージェントの○○の○○[調べる]||`コマンドを使って、変数**left**と比較してみよう。<br>
`||agent:エージェントの○○の○○[調べる]||`コマンドはこんな感じだよ： 
```python
agent.inspect(AgentInspection.BLOCK, FORWARD)
```
コードにすでに用意されている変数を使ってみよう：left = BLUE_GLAZED_TERRACOTTA, right = PINK_GLAZED_TERRACOTTA
### ~ tutorialhint 
**コマンドの意味**<br>
`agent.inspect(AgentInspection.BLOCK, 方向)` … 指定した方向にあるブロックの種類を調べるよ。<br>
`if 条件:` ～ `else:` … 条件が `True` なら `if` の下、そうでなければ `else` の下のコードを動かすよ。<br>
`agent.turn(向き)` … エージェントの向きを変えるよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**使****うブロックの名前**
- `BLUE_GLAZED_TERRACOTTA` … 青色の彩釉テラコッタ（変数 `left`）
- `PINK_GLAZED_TERRACOTTA` … 桃色の彩釉テラコッタ（変数 `right`）

**使****う向****きの名前**
- `LEFT_TURN` … 左に回る
- `RIGHT_TURN` … 右に回る

2つの値が等しいかどうかをチェックするには、`==`を使ってね。

## ステップ 2
**パート 2:** エージェントが金ブロックに到達するまで両方向に曲がるようにコードを編集しよう。<br>
**if**と**else**の間に**elif**条件文を追加してやってみよう。
### ~ tutorialhint 
**コマンドの意味**<br>
`elif 条件:` … 前の `if` の条件が `False` のときに、次の条件を調べるよ。

**elif**条件文で`||agent:エージェントの○○の○○[調べる]||`コマンドを条件として使って、<br>
変数**right**と比較してみよう。

```template
left = BLUE_GLAZED_TERRACOTTA
right = PINK_GLAZED_TERRACOTTA
//下の行をあなたのコードに置き換えてね #
//下のループの値を9から21に変更                     |パート 2
//forループを9に設定                                   |パート 1
//if else条件文とエージェント検査条件 |パート 1
agent.turn(LEFT_TURN)
//elif条件文とエージェント検査条件            |パート 2
//エージェントを右に回転させる                                   |パート 2
//if else条件文のelse部分                |パート 1
//エージェントを前に動かす                         |パート 1
//ループの終わり                                         |パート 1
```
