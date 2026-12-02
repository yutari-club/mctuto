### @explicitHints true
### @hideIteration true 
# カボチャかスイカか？ 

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
エージェントが金ブロックまで前進しながら、スイカは壊してカボチャはそのままにするようにしよう。 

### ~ tutorialhint
**コマンドの意味**<br>
`agent.inspect(AgentInspection.BLOCK, 方向)` … 指定した方向にあるブロックの種類を調べるよ。<br>
`if 条件:` … 条件が `True` のときだけ、その下の字下げしたコードを動かすよ。<br>
`agent.destroy(方向)` … 指定した方向のブロックを壊すよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**使****う名前**
- `MELON_BLOCK` … スイカ
- `FORWARD` … 前