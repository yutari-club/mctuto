### @explicitHints true

# ダイヤモンドか土か？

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
コードを使ってこれらの4つの計算をしてみよう。エージェントを金ブロックまで行かせる必要があるよ。<br>
計算の答えに応じて、ダイヤモンドブロックか土ブロックを置いてね。<br>
答えが1ならダイヤモンドブロックを置き、0なら土ブロックを置こう。 

### ~ tutorialhint
**コマンドの意味**<br>
`player.say(式)` … 計算の答えをチャットに表示するよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**計算****の記号**
- `+` … たし算
- `-` … ひき算
- `*` … かけ算
- `/` … わり算


