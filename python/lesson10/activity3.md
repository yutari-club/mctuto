### @explicitHints true
### @hideIteration true 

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
この4つの式の答えを計算するコードを書いてみよう。エージェントを金ブロックまで行かせる必要があるよ。<br>
式の答えに応じて、チェストからダイヤモンドブロックか土ブロックを置いてね。<br>
左から右へ、答えが1ならダイヤモンドブロックを置き、0なら土ブロックを置こう。
```python
1. 10000 / 10000 + 64.64 + 64.64 - 72 - 57.28
2. 64 / 4 + 64 / 64 - 128 / 8 - 1
3. 19283746 / 19283746 - 1 + 1000 / 100 - 9
4. 8 - 9 + 7 + 32 * 2 - 64 / 2 - 38
```

### ~ tutorialhint
**コマンドの意味**<br>
`player.say(式)` … 計算の答えをチャットに表示するよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**計算****の記号**
- `+` … たし算
- `-` … ひき算
- `*` … かけ算
- `/` … わり算

```template
//式を計算: 10000 / 10000 + 64.64 + 64.64 - 72 - 57.28
//
//式を計算: 64 / 4 + 64 / 64 - 128 / 8 - 1
//
//式を計算: 19283746 / 19283746 - 1 + 1000 / 100 - 9
//
//式を計算: 8 - 9 + 7 + 32 * 2 - 64 / 2 - 38
```

