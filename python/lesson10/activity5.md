### @explicitHints true
### @hideIteration true 
# 行ごとに進もう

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
エージェントが回転せずに、エリア内のすべてのブロックの上を横に、行ごとに移動するようにできるかな？ 

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。向きは変わらないよ。<br>
`for i in range(回数):` … その下の字下げしたコードを、回数だけくり返すよ。

**使****う方向****の名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `LEFT` … 左
- `RIGHT` … 右