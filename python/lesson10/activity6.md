### @explicitHints true
### @hideIteration true 
# 地球(ちきゅう)の深(ふか)いところ 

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
エージェントに後(うし)ろのダイヤモンド鉱石(こうせき)を採掘(さいくつ)させて、採(と)れたダイヤモンドを反対側(はんたいがわ)の収集(しゅうしゅう)エリアに落(お)とさせよう。<br>
エージェントを戻(もど)して、出現(しゅつげん)するエメラルド鉱石(こうせき)を採掘(さいくつ)して、それも収集(しゅうしゅう)エリアに落(お)とさせよう。 

### ~ tutorialhint
**コマンドの意味**(いみ)<br>
`agent.destroy(方向(ほうこう))` … 指定(してい)した方向(ほうこう)のブロックを壊(こわ)すよ。<br>
`agent.collect_all()` … エージェントのまわりにあるアイテムを全部(ぜんぶ)拾(ひろ)うよ。<br>
`agent.move(方向(ほうこう), 数(かず))` … エージェントを指定(してい)した方向(ほうこう)に、指定(してい)した数(かず)だけ動(うご)かすよ。<br>
`agent.drop_all(方向(ほうこう))` … エージェントが持(も)っているアイテムを全部(ぜんぶ)、指定(してい)した方向(ほうこう)に落(お)とすよ。<br>
`loops.pause(500)` … 指定(してい)した時間(じかん)だけ待(ま)つよ（1000で1秒(びょう)）。

**使**(つか)**う方向**(ほうこう)**の名前**(なまえ)
- `FORWARD` … 前(まえ)
- `BACK` … 後(うし)ろ

