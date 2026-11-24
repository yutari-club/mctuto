### @explicitHints true

# ダイヤモンドか土(つち)か？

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
コードを使(つか)ってこれらの4つの計算(けいさん)をしてみよう。エージェントを金(きん)ブロックまで行(い)かせる必要(ひつよう)があるよ。<br>
計算(けいさん)の答(こた)えに応(おう)じて、ダイヤモンドブロックか土(つち)ブロックを置(お)いてね。<br>
答(こた)えが1ならダイヤモンドブロックを置(お)き、0なら土(つち)ブロックを置(お)こう。 

### ~ tutorialhint
**コマンドの意味**(いみ)<br>
`player.say(式(しき))` … 計算(けいさん)の答(こた)えをチャットに表示(ひょうじ)するよ。<br>
`agent.move(方向(ほうこう), 数(かず))` … エージェントを指定(してい)した方向(ほうこう)に、指定(してい)した数(かず)だけ動(うご)かすよ。

**計算**(けいさん)**の記号**(きごう)
- `+` … たし算(ざん)
- `-` … ひき算(ざん)
- `*` … かけ算(ざん)
- `/` … わり算(ざん)


