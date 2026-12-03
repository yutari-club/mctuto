### @explicitHints true
# 螺旋アクティビティ: JavaScript


## ステップ 1
``||player:チャットコマンド||``を作って、**"3"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("3", function () { })` … チャットで **3** と打ったときに動くコードだよ。

Minecraftの中で **t** キーを押すとチャットが開くよ。

```javascript
player.onChat("3", function () {
})
```

## ステップ 2

エージェントが前にあるブロックを調べて、**金** のブロックではない間続く ``||loops:もし〇〇ならくりかえす||``をコードで書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.inspect(AgentInspection.Block, FORWARD)` … エージェントの前にあるブロックの種類を調べるよ。<br>
`!=` … 「等しくない」という意味だよ。

**使うブロックの名前**
- `GOLD_BLOCK` … 金ブロック

合わせて「前が金ブロックでない間くり返す」になるよ。
`detect`（あるか無いか）とちがって、`inspect` は種類まで分かるんだ。

```javascript
player.onChat("3", function () {
    while (agent.inspect(AgentInspection.Block, FORWARD) != GOLD_BLOCK) {
    	
    }
})
```

## ステップ 3

``||loops:もし〇〇ならくりかえす||``の中に ``||logic:もし-でなければ||`` 文をコードで書きます。エージェントが **前** にブロックを見つけない場合、**1** ブロック **前** に移動するという条件から始めます。

### ~ tutorialhint
**コマンドの意味**<br>
`if (!(条件)) { } else { }` … 条件が **false** のときは `if` の中、そうでなければ `else` の中を動かすよ。<br>
`agent.move(FORWARD, 1)` … 前に **1** ブロック動かすよ。

「前にブロックがなければ進む」という意味になるよ。
`while` の中に `if-else` を入れる形だよ。

```javascript
player.onChat("3", function () {
    while (agent.inspect(AgentInspection.Block, FORWARD) != GOLD_BLOCK) {
        if (!(agent.detect(AgentDetection.Block, FORWARD))) {
            agent.move(FORWARD, 1)
        } else {
        	
        }
    }
})
```

## ステップ 4

``||logic:if-else statement||`` の ``||logic:でなければ||`` 句で、``||agent:turns||`` **left** するように記述します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.turn(LEFT_TURN)` … エージェントを左に回転させるよ。

「進めないなら左に曲がる」ということだね。
これをくり返すと、壁ぞいをぐるぐる回って螺旋（らせん）の形になるよ。

**使う向きの名前**
- `FORWARD` … 前
- `UP` … 上
- `DOWN` … 下
- `LEFT_TURN` … 左に回転

```javascript
player.onChat("3", function () {
    while (agent.inspect(AgentInspection.Block, FORWARD) != GOLD_BLOCK) {
        if (!(agent.detect(AgentDetection.Block, FORWARD))) {
            agent.move(FORWARD, 1)
        } else {
            agent.turn(LEFT_TURN)
        }
    }
})
```

## ステップ 5
**実行** ボタンを押して、Minecraftに入り、**t** を入力して **spiral** を試してみましょう。

```ghost
agent.teleportToPlayer()
```

### ~ tutorialhint
**使い方**<br>
チャットで **3** と打ってみよう。

`agent.move(UP, 3)` で上の階に上がって、同じことをくり返しているよ。
金ブロックが置かれていないと、ループが止まらなくなるので注意してね。

```javascript
player.onChat("3", function () { 
    for (let index = 0; index < 2; index++) { 
        while (agent.inspect(AgentInspection.Block, FORWARD) != GOLD_BLOCK) { 
            if (!(agent.detect(AgentDetection.Block, FORWARD))) { 
                agent.move(FORWARD, 1) 
            } else { 
                agent.turn(LEFT_TURN) 
            } 
        } 
        agent.move(UP, 3) 
    } 
}) 
```