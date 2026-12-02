### @explicitHints true
### @hideIteration true 

# リストに書き出す必要がある？ 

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
リストが与えられているよ。各行の最初と最後にある引用符(**'**)を削除してみよう。<br>
エージェントが立つべきブロックタイプを見つけるには、リストをアルファベット順に**ソート**して、リストの**2番目**のブロックを取得しよう。<br>
正しいブロックタイプの上に立って、ボタンを押してエージェントをそこにテレポートさせよう。<br>
プレイヤーが立つべきブロックタイプを見つけるには、リストを**逆順**にして、リストの**4番目**のブロックを**ポップ**しよう。<br>
リストの**6番目**のブロックを取得して、そのブロックの上に立とう。

### ~ tutorialhint
**コマンドの意味**<br>
`リスト.sort()` … リストの中身をアルファベット順に並べ替えるよ。<br>
`リスト.reverse()` … リストの中身を逆の順番にするよ。<br>
`リスト.pop(位置)` … リストから、指定した位置の値を取り除くよ。<br>
`リスト[位置]` … リストの、その位置の値だよ。位置は0から数えるよ。<br>
`player.say(値)` … チャットに値を表示するよ。

```template
'block_list = ["DIAMOND", "ICE", "EMERALD", "STONE", "WOOD", "GOLD", "QUARTZ"]'
```