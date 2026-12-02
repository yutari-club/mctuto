### @explicitHints true

# アクティビティ 1 - 水の壁を作ろう 

```python
agent.turn(LEFT_TURN)
agent.place(RIGHT)
agent.move(FORWARD, 5)
agent.detect(AgentDetection.BLOCK, FORWARD) 
while True:
      pass
```

## ステップ 1
**パート 1:** エージェントの前にレッドストーンダストがあるときに前進するコードを書いてみよう。 
### ~ tutorialhint
**コマンドの意味**<br>
`while 条件:` … 条件が `True` の間、その下の字下げしたコードをくり返すよ。<br>
`agent.detect(AgentDetection.REDSTONE, 方向)` … 指定した方向にレッドストーンダストがあるかを調べるよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**使****う名前**
- `AgentDetection.REDSTONE` … レッドストーンを調べる
- `FORWARD` … 前

## ステップ 2 
**パート 2:** エージェントが移動しながら右側に2ブロックの高さの壁を置くようにコードにシーケンスを追加しよう。 
### ~ tutorialhint
**コマンドの意味**<br>
`agent.place(方向)` … エージェントが持っているブロックを、指定した方向に置くよ。

**使****う方向****の名前**
- `RIGHT` … 右
- `UP` … 上
- `DOWN` … 下

エージェントにブロックを渡す必要はないよ。すでにインベントリに必要なブロックが入っているからね。
```template
//下の行をあなたのコードに置き換えてね #
//Whileループとエージェント検知条件 |パート 1
//エージェントに右側にブロックを置かせる         |パート 2
//エージェントを上に動かす                            |パート 2
//エージェントに右側にブロックを置かせる         |パート 2
//エージェントを下に戻す                     |パート 2
    agent.move(FORWARD, 1)
//Whileループの終わり
```
