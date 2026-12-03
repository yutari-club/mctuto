### @explicitHints true
# チュートリアル

## ステップ 1
コードで持続可能な家を建てましょう！このスターターコードを使って始めましょう！

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_item(SANDSTONE, 64, 1)` … スロット1に砂岩を **64** 個入れるよ。<br>
`agent.set_assist(PLACE_ON_MOVE, True)` … 動くときに通ったあとへ自動でブロックを置くよ。<br>
`agent.detect(AgentDetection.BLOCK, FORWARD)` … 前にブロックがあるかを調べるよ。

**使うブロックと向きの名前**
- `SANDSTONE` … 砂岩
- `FORWARD` … 前
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

**rl**（ブロックを持つ）、**fd**（前に進む）、**pd**（呼んで置く準備）、
**square**（四角を作る）の4つのコマンドが用意されているよ。
`agent.move` の数を変数にすると、大きさを自由に変えられるようになるよ。

```python
def on_chat():
    agent.set_item(SANDSTONE, 64, 1)
player.on_chat("rl", on_chat)
def on_chat2():
    agent.move(FORWARD, 3)
player.on_chat("fd", on_chat2)
def on_chat3():
    agent.teleport_to_player()
    agent.set_assist(PLACE_ON_MOVE, True)
player.on_chat("pd", on_chat3)
def on_chat4():
    for index in range(5):
        agent.set_item(SANDSTONE, 64, 1)
        agent.teleport_to_player()
        agent.set_assist(PLACE_ON_MOVE, True)
        agent.move(FORWARD, 3)
        agent.turn(LEFT_TURN)
        if agent.detect(AgentDetection.BLOCK, FORWARD):
            agent.turn(RIGHT_TURN)
            agent.move(FORWARD, 3)
player.on_chat("square", on_chat4)
```