### @explicitHints true
### @hideIteration true 
# アクティビティ 2 - 防火帯を作ろう 

```python
agent.turn(LEFT_TURN)
agent.place(RIGHT)
agent.move(FORWARD, 5)
agent.detect(AgentDetection.BLOCK, FORWARD) 
while True:
      pass
```

## ステップ 1
エージェントの前にレッドストーンダストがあるときに前進するコードを書いてみよう。<br>
前進しながら、エージェントが左側に1ブロックの高さの壁を作るようにしよう。<br>
地形の高さが変わったときは、エージェントが上に移動して壁を続けるようにしよう。

### ~ tutorialhint
**コマンドの意味**<br>
`while 条件:` … 条件が `True` の間、その下の字下げしたコードをくり返すよ。<br>
`agent.detect(AgentDetection.REDSTONE, 方向)` … 指定した方向にレッドストーンダストがあるかを調べるよ。<br>
`agent.detect(AgentDetection.BLOCK, 方向)` … 指定した方向にブロックがあるかを調べるよ。<br>
`agent.place(方向)` … エージェントが持っているブロックを、指定した方向に置くよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**使****う方向****の名前**
- `FORWARD` … 前
- `LEFT` … 左
- `UP` … 上

```template
//下の行をあなたのコードに置き換えてね #
//Whileループ1とエージェントのレッドストーン検知条件
//Whileループ2とエージェントのブロック検知条件
agent.place(LEFT)
//エージェントを上に動かす
//エージェントに左側にブロックを置かせる
//エージェントを前に動かす
//Whileループ2の終わり
//エージェントに左側にブロックを置かせる
//エージェントを前に動かす
//Whileループ1の終わり
```