### @explicitHints true
### @hideIteration true 

# 春の訪れ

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
for index in range(10):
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
コーディングウィンドウに、動かないコードが用意されているよ。各行の最初と最後にある引用符(**'**)を削除してみよう。<br>
このコードは、エージェントをエリア内で行ごとに移動させながら、各草ブロックに花を植えるためのものだよ。<br>
条件文を追加して、メインループをデバッグして、コードを完成させられるかな？

### ~ tutorialhint
**コマンドの意味**<br>
`agent.inspect(AgentInspection.BLOCK, 方向)` … 指定した方向にあるブロックの種類を調べるよ。<br>
`if 条件:` … 条件が `True` のときだけ、その下の字下げしたコードを動かすよ。`if True:` はいつでも動いてしまうよ。<br>
`agent.place(方向)` … エージェントが持っているものを、指定した方向に置くよ。<br>
`agent.turn(向き)` … エージェントの向きを変えるよ。<br>
字下げ（行の最初の空白）の数がそろっていないと、正しく動かないよ。

**使****う名前**
- `GRASS` … 草ブロック
- `DOWN` … 下

```template
'for index in range(4):'
'   for index2 in range(8):'
'        if agent.inspect(AgentInspection.BLOCK, DOWN) == GRASS:'
'            agent.place(DOWN)'
'        agent.move(FORWARD, 1)'
'   agent.turn(RIGHT_TURN)'
'   agent.move(FORWARD, 1)'
'   agent.turn(RIGHT_TURN)'
'   for index3 in range(8):'
'       if True:'
'           agent.place(DOWN)'
'       agent.move(FORWARD, 1)'
'   agent.turn(LEFT_TURN)'
'   agent.move(FORWARD, 1)'
'   agent.turn(LEFT_TURN)'
```

