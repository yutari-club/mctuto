### @explicitHints true
# エージェントの迷路: Javascript

## ステップ 1

エージェントが前方にブロックを検出するかどうかを評価する ``||logic:もし〇〇なら||`` コマンドを作って。**true** と評価された場合、左に曲がります。

### ~ tutorialhint
**コマンドの意味**<br>
`if (条件) { }` … 条件が **true**（正しい）のときだけ、カッコの中のコードを動かすよ。<br>
`agent.detect(AgentDetection.Block, FORWARD)` … エージェントの前にブロックがあるかを調べるよ。あれば **true** になるよ。<br>
`agent.turn(LEFT_TURN)` … エージェントを左に回転させるよ。

**使う向きの名前**
- `FORWARD` … 前
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

```javascript
if (agent.detect(AgentDetection.Block, FORWARD)) {
        agent.turn(LEFT_TURN)
    }
```

## ステップ 2

``||logic: if-statement||`` に ``||でなければ||`` 文を追加し、その中に ``||agent:移動(いどう)させる||`` **forward by 1** の指示を含めます。

**NOTE:** 完全な文は ``||logic: if else||`` 文になります。

### ~ tutorialhint
**コマンドの意味**<br>
`else { }` … `if` の条件が **false**（正しくない）だったときに動くコードだよ。<br>
`agent.move(FORWARD, 1)` … エージェントを前に1ブロック動かすよ。

前にブロックが「ある」なら左に曲がる、「ない」なら前に進む。
これで壁をよけながら迷路を進めるよ。

```javascript
if (agent.detect(AgentDetection.Block, FORWARD)) {
        agent.turn(LEFT_TURN)
    } else {
        agent.move(FORWARD, 1)
    }
```

## ステップ 3

``||logic: if-else||`` 文を ``||loops: forever||`` ループの中に置きます。これにより、これらのステップは停止するまで続きます。

### ~ tutorialhint
**コマンドの意味**<br>
`loops.forever(function () { })` … カッコの中のコードを、ずっとくり返すよ。止めるまで終わらないよ。

`if-else` をまるごと `forever` の中に入れるのがポイントだよ。

```javascript
loops.forever(function () {
    if (agent.detect(AgentDetection.Block, FORWARD)) {
        agent.turn(LEFT_TURN)
    } else {
        agent.move(FORWARD, 1)
    }
})
```

## ステップ 5
**Play** ボタンを押し、Minecraftでコードを試してみましょう。

```ghost 
agent.teleportToPlayer()
```
### ~ tutorialhint
**コマンドの意味**<br>
`agent.teleportToPlayer()` … エージェントを自分の位置にもどすよ。

うまく動かないときは、エージェントが迷路の通路を向いているか確認してね。

```javascript
loops.forever(function () {
    if (agent.detect(AgentDetection.Block, FORWARD)) {
        agent.turn(LEFT_TURN)
    } else {
        agent.move(FORWARD, 1)
    }
})
```