### @explicitHints true
### @hideIteration true 
# 行(ぎょう)ごとに進(すす)もう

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
エージェントが回転(かいてん)せずに、エリア内(ない)のすべてのブロックの上(うえ)を横(よこ)に、行(ぎょう)ごとに移動(いどう)するようにできるかな？ 

### ~ tutorialhint
**コマンドの意味**(いみ)<br>
`agent.move(方向(ほうこう), 数(かず))` … エージェントを指定(してい)した方向(ほうこう)に、指定(してい)した数(かず)だけ動(うご)かすよ。向(む)きは変(か)わらないよ。<br>
`for i in range(回数(かいすう)):` … その下(した)の字下(じさ)げしたコードを、回数(かいすう)だけくり返(かえ)すよ。

**使**(つか)**う方向**(ほうこう)**の名前**(なまえ)
- `FORWARD` … 前(まえ)
- `BACK` … 後(うし)ろ
- `LEFT` … 左(ひだり)
- `RIGHT` … 右(みぎ)