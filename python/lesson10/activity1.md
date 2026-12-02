### @explicitHints true
### @hideIteration true 

# この文法は何だろう？ 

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
下のコードには文法が足りていないよ。コーディングウィンドウで正しい文法を追加して、コードが動くようにしよう。<br>
それから、対応する足りない文法ブロックをワールドに配置してね。
```python
for i in range 10
    agent move FORWARD 1
player say  Finished
```

### ~ tutorialhint
**文法****の記号**
- `.` … グループとコマンドの間に入れる点（例：`agent.move`）
- `( )` … コマンドに渡す値を囲むかっこ
- `,` … 値が2つ以上あるときに、間を区切るカンマ
- `:` … `for` や `if` の行の最後に付けるコロン
- `" "` … 文字を囲むダブルクォーテーション

**コマンドの意味**<br>
`for i in range(回数):` … その下の字下げしたコードを、回数だけくり返すよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。<br>
`player.say(メッセージ)` … チャットにメッセージを表示するよ。