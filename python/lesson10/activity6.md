### @explicitHints true
### @hideIteration true 
# 地球の深いところ 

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
エージェントに後ろのダイヤモンド鉱石を採掘させて、採れたダイヤモンドを反対側の収集エリアに落とさせよう。<br>
エージェントを戻して、出現するエメラルド鉱石を採掘して、それも収集エリアに落とさせよう。 

### ~ tutorialhint
**コマンドの意味**<br>
`agent.destroy(方向)` … 指定した方向のブロックを壊すよ。<br>
`agent.collect_all()` … エージェントのまわりにあるアイテムを全部拾うよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。<br>
`agent.drop_all(方向)` … エージェントが持っているアイテムを全部、指定した方向に落とすよ。<br>
`loops.pause(500)` … 指定した時間だけ待つよ（1000で1秒）。

**使****う方向****の名前**
- `FORWARD` … 前
- `BACK` … 後ろ

