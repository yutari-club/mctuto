### @explicitHints true
### @hideIteration true 

# チュートリアル

## ステップ 1
エージェントが一列に自動で農業をするようにプログラムを作ります。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.till(FORWARD)` … エージェントの前の地面を耕すよ。<br>
`agent.place(FORWARD)` … 持っているブロックを前に置くよ。<br>
`while (agent.detect(AgentDetection.Block, FORWARD)) { }` … 前にブロックがある間くり返すよ。<br>
`while (!(agent.inspect(AgentInspection.Block, FORWARD) == GRASS)) { }` … 前が草ブロックでない間くり返すよ。

**使うブロックと向きの名前**
- `GRASS` … 草ブロック
- `FORWARD` … 前
- `LEFT_TURN` … 左に回転

「耕す → 種を置く → 前に進む」を `while` でくり返すと、一列ぜんぶ畑にできるよ。
`while` は回数が決まっていないときに便利だよ。畑のはしに着いたら自然に止まるんだ。

```javascript
player.onChat("run", function () {
	
})
agent.teleportToPlayer()
agent.turn(LEFT_TURN)
agent.setAssist(PLACE_ON_MOVE, false)
agent.till(FORWARD)
agent.setItem(GRASS, 1, 1)
agent.move(FORWARD, 1)
agent.place(FORWARD)
for (let index = 0; index < 4; index++) {
	
}
while (agent.detect(AgentDetection.Block, FORWARD)) {
    agent.destroy(FORWARD)
}
while (!(agent.inspect(AgentInspection.Block, FORWARD) == GRASS)) {
	
}
```