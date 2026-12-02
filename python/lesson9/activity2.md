### @explicitHints true
### @hideIteration true 
# まぶしいライト 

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
エージェントが歩道を前に歩きながら、レッドストーンブロックの上にレッドストーンランプを置くようにしよう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.inspect(AgentInspection.BLOCK, 方向)` … 指定した方向にあるブロックの種類を調べるよ。<br>
`agent.place(方向)` … エージェントが持っているブロックを、指定した方向に置くよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。<br>
`for i in range(回数):` … その下の字下げしたコードを、回数だけくり返すよ。

**使****う名前**
- `REDSTONE_BLOCK` … レッドストーンブロック
- `DOWN` … 下
- `FORWARD` … 前

エージェントはすでに必要なブロックをすべてインベントリに持っているよ。

