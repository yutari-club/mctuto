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
エージェントが金(きん)ブロックまで前進(ぜんしん)しながら、スイカは壊(こわ)してカボチャはそのままにするようにしよう。 

### ~ tutorialhint
**コマンドの意味**(いみ)<br>
`agent.inspect(AgentInspection.BLOCK, 方向(ほうこう))` … 指定(してい)した方向(ほうこう)にあるブロックの種類(しゅるい)を調(しら)べるよ。<br>
`if 条件(じょうけん):` … 条件(じょうけん)が `True` のときだけ、その下(した)の字下(じさ)げしたコードを動(うご)かすよ。<br>
`agent.destroy(方向(ほうこう))` … 指定(してい)した方向(ほうこう)のブロックを壊(こわ)すよ。<br>
`agent.move(方向(ほうこう), 数(かず))` … エージェントを指定(してい)した方向(ほうこう)に、指定(してい)した数(かず)だけ動(うご)かすよ。

**使**(つか)**う名前**(なまえ)
- `MELON_BLOCK` … スイカ
- `FORWARD` … 前(まえ)