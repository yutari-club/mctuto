### @explicitHints true
### @hideIteration true 

# この文法(ぶんぽう)は何(なに)だろう？ 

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
下(した)のコードには文法(ぶんぽう)が足(た)りていないよ。コーディングウィンドウで正(ただ)しい文法(ぶんぽう)を追加(ついか)して、コードが動(うご)くようにしよう。<br>
それから、対応(たいおう)する足(た)りない文法(ぶんぽう)ブロックをワールドに配置(はいち)してね。
```python
for i in range 10
    agent move FORWARD 1
player say  Finished
```

### ~ tutorialhint
**文法**(ぶんぽう)**の記号**(きごう)
- `.` … グループとコマンドの間(あいだ)に入(い)れる点(てん)（例(れい)：`agent.move`）
- `( )` … コマンドに渡(わた)す値(あたい)を囲(かこ)むかっこ
- `,` … 値(あたい)が2つ以上(いじょう)あるときに、間(あいだ)を区切(くぎ)るカンマ
- `:` … `for` や `if` の行(ぎょう)の最後(さいご)に付(つ)けるコロン
- `" "` … 文字(もじ)を囲(かこ)むダブルクォーテーション

**コマンドの意味**(いみ)<br>
`for i in range(回数(かいすう)):` … その下(した)の字下(じさ)げしたコードを、回数(かいすう)だけくり返(かえ)すよ。<br>
`agent.move(方向(ほうこう), 数(かず))` … エージェントを指定(してい)した方向(ほうこう)に、指定(してい)した数(かず)だけ動(うご)かすよ。<br>
`player.say(メッセージ)` … チャットにメッセージを表示(ひょうじ)するよ。