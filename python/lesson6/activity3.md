### @explicitHints true
### @hideIteration true 
# アクティビティ 3 - 通り抜けよう 

```python
agent.detect(AgentDetection.BLOCK, FORWARD) 
agent.turn(LEFT_TURN)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
```

## ステップ 1
エージェントがコースを進む間に、ランダムに置かれたブロックを見つけて避けるようなコードを書いてみよう。<br>
そのためには、`||logic:もし〇〇なら||`条件文と**elif**条件文を組み合わせて使おう。<br>
**if**条件では、2つの`||agent:〇〇がある[見つける]||`コマンドを**and not**演算子でつなげて使おう。<br>
**elif**条件では、2つの`||agent:〇〇がある[見つける]||`コマンドを**and**演算子でつなげて使おう。<br>
**and not**演算子を使った2つの条件の例：
```python
agent.detect(AgentDetection.BLOCK, DIRECTION) and not agent.detect(AgentDetection.BLOCK, DIRECTION)
```

### ~ tutorialhint
**コマンドの意味**<br>
`agent.detect(AgentDetection.BLOCK, 方向)` … 指定した方向にブロックがあるかを調べるよ。<br>
`条件A and 条件B` … AもBも `True` のときに `True` になるよ。<br>
`条件A and not 条件B` … Aが `True` で、Bが `False` のときに `True` になるよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**使****う方向****の名前**（`DIRECTION` の部分に入れるよ）
- `FORWARD` … 前
- `LEFT` … 左
- `RIGHT` … 右

複数の条件を一緒に使うときは、**and**や**and not**を使って複数の状態をチェックできるよ。 

```template
//下の行をあなたのコードに置き換えてね #
//forループを23に設定
//if else条件文、2つのエージェント検知コマンドをand not演算子でつなぐ
agent.move(LEFT, 1)
//elif条件文、2つのエージェント検知コマンドをand演算子でつなぐ
agent.move(RIGHT, 2)
//else if条件文のelse部分
agent.move(FORWARD, 1)
//ループの終わり
```
