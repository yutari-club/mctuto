### @explicitHints true
### @hideIteration true 
# エージェントの迷路

```python
agent.move(FORWARD, 5)
pos(0, 0, 0)
player.say("Finished")
agent.place(LEFT)
agent.inspect(AgentInspection.BLOCK, DOWN) 
agent.turn(RIGHT_TURN)
agent.destroy(BACK)
agent.drop_all(FORWARD)
agent.collect_all()
loops.pause(500)
for i in range(10):
    pass
if True: 
    pass
else: 
    pass
elif:
    pass
while True:
    pass
```

## ステップ 1
エージェントを迷路の中を進ませよう。色のついたブロックを前、左、右の移動方向の指示として使うコードを書いてみよう。<br>
それから、色のついたブロックの上に立って、エージェントを迷路の終わりまで誘導しよう。

### ~ tutorialhint
**コマンドの意味**<br>
`while True:` … その下の字下げしたコードをずっとくり返すよ。<br>
`blocks.test_for_block(ブロック, 位置)` … 指定した位置に、そのブロックがあるかを調べるよ。<br>
`pos(0, -1, 0)` … 自分の足の下のブロックの位置だよ。<br>
`if` ～ `elif` … 1つ目の条件が `False` のとき、次の条件を調べるよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**使****う方向****の名前**
- `FORWARD` … 前
- `LEFT` … 左
- `RIGHT` … 右

色のついたブロックの名前は、色の英語（例：赤は `RED`）を打つと候補が出てくるよ。

無限に繰り返すwhileループを使ってみてね。
