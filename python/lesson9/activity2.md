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
エージェントが歩道(ほどう)を前(まえ)に歩(ある)きながら、レッドストーンブロックの上(うえ)にレッドストーンランプを置(お)くようにしよう。

### ~ tutorialhint
**コマンドの意味**(いみ)<br>
`agent.inspect(AgentInspection.BLOCK, 方向(ほうこう))` … 指定(してい)した方向(ほうこう)にあるブロックの種類(しゅるい)を調(しら)べるよ。<br>
`agent.place(方向(ほうこう))` … エージェントが持(も)っているブロックを、指定(してい)した方向(ほうこう)に置(お)くよ。<br>
`agent.move(方向(ほうこう), 数(かず))` … エージェントを指定(してい)した方向(ほうこう)に、指定(してい)した数(かず)だけ動(うご)かすよ。<br>
`for i in range(回数(かいすう)):` … その下(した)の字下(じさ)げしたコードを、回数(かいすう)だけくり返(かえ)すよ。

**使**(つか)**う名前**(なまえ)
- `REDSTONE_BLOCK` … レッドストーンブロック
- `DOWN` … 下(した)
- `FORWARD` … 前(まえ)

エージェントはすでに必要(ひつよう)なブロックをすべてインベントリに持(も)っているよ。

