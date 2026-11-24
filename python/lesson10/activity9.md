### @explicitHints true
### @hideIteration true 
# エージェントの迷路(めいろ)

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
エージェントを迷路(めいろ)の中(なか)を進(すす)ませよう。色(いろ)のついたブロックを前(まえ)、左(ひだり)、右(みぎ)の移動(いどう)方向(ほうこう)の指示(しじ)として使(つか)うコードを書(か)いてみよう。<br>
それから、色(いろ)のついたブロックの上(うえ)に立(た)って、エージェントを迷路(めいろ)の終(お)わりまで誘導(ゆうどう)しよう。

### ~ tutorialhint
**コマンドの意味**(いみ)<br>
`while True:` … その下(した)の字下(じさ)げしたコードをずっとくり返(かえ)すよ。<br>
`blocks.test_for_block(ブロック, 位置(いち))` … 指定(してい)した位置(いち)に、そのブロックがあるかを調(しら)べるよ。<br>
`pos(0, -1, 0)` … 自分(じぶん)の足(あし)の下(した)のブロックの位置(いち)だよ。<br>
`if` ～ `elif` … 1つ目(め)の条件(じょうけん)が `False` のとき、次(つぎ)の条件(じょうけん)を調(しら)べるよ。<br>
`agent.move(方向(ほうこう), 数(かず))` … エージェントを指定(してい)した方向(ほうこう)に、指定(してい)した数(かず)だけ動(うご)かすよ。

**使**(つか)**う方向**(ほうこう)**の名前**(なまえ)
- `FORWARD` … 前(まえ)
- `LEFT` … 左(ひだり)
- `RIGHT` … 右(みぎ)

色(いろ)のついたブロックの名前(なまえ)は、色(いろ)の英語(えいご)（例(れい)：赤(あか)は `RED`）を打(う)つと候補(こうほ)が出(で)てくるよ。

無限(むげん)に繰(く)り返(かえ)すwhileループを使(つか)ってみてね。
