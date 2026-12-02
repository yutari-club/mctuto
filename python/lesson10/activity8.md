### @explicitHints true
### @hideIteration true 
# ダイヤモンドラッシュ 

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
各行の最初と最後にある引用符(**'**)を削除してみよう。<br>
エージェントが金ブロックに向かって移動しながら、通り過ぎたダイヤモンドブロックの数を数えるようにコードを完成させよう。<br>
最後に、エージェントが金ブロックに到達したら、通り過ぎたダイヤモンドブロックの数だけ、前に1つずつブロックを置くようにしよう。<br>
これらのブロックはピストンで自動的に積み重なるよ。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.inspect(AgentInspection.BLOCK, 方向)` … 指定した方向にあるブロックの種類を調べるよ。<br>
`if 条件:` … 条件が `True` のときだけ、その下の字下げしたコードを動かすよ。<br>
`diamond += 1` … 変数 `diamond` の値を1増やすよ。<br>
`for i in range(diamond):` … 変数 `diamond` の数だけくり返すよ。

**使****う名前**
- `DIAMOND_BLOCK` … ダイヤモンドブロック
- `DOWN` … 下

```template
'diamond = 0'
'for index in range(11):'
'    agent.move(FORWARD, 1)'
'for index2 in range(diamond):'
'    agent.place(FORWARD)'
'    loops.pause(500)'
```