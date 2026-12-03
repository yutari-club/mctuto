### @explicitHints true
# チュートリアル

## ステップ 1
コードで持続可能な家を建てましょう！このスターターコードを使って始めましょう！

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setItem(SANDSTONE, 64, 1)` … スロット1に砂岩を **64** 個入れるよ。<br>
`agent.setAssist(PLACE_ON_MOVE, true)` … 動くときに通ったあとへ自動でブロックを置くよ。<br>
`agent.detect(AgentDetection.Block, FORWARD)` … 前にブロックがあるかを調べるよ。

**使うブロックと向きの名前**
- `SANDSTONE` … 砂岩
- `FORWARD` … 前
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

**rl**（ブロックを持つ）、**fd**（前に進む）、**pd**（呼んで置く準備）、
**square**（四角を作る）の4つのコマンドが用意されているよ。
`agent.move` の数を変数にすると、大きさを自由に変えられるようになるよ。

```javascript
player.onChat("rl", function () {
    agent.setItem(SANDSTONE, 64, 1)
})
player.onChat("fd", function () {
    agent.move(FORWARD, 3)
})
player.onChat("pd", function () {
    agent.teleportToPlayer()
    agent.setAssist(PLACE_ON_MOVE, true)
})
player.onChat("square", function () {
    for (let index = 0; index < 5; index++) {
        agent.setItem(SANDSTONE, 64, 1)
        agent.teleportToPlayer()
        agent.setAssist(PLACE_ON_MOVE, true)
        agent.move(FORWARD, 3)
        agent.turn(LEFT_TURN)
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.turn(RIGHT_TURN)
            agent.move(FORWARD, 3)
        }
    }
})
```