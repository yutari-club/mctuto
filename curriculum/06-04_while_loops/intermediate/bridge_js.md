### @explicitHints true
# 橋を建設: JavaScript


## ステップ 1
``||player:チャットコマンド||``を作って、**"2"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("2", function () { })` … チャットで **2** と打ったときに動くコードだよ。

Minecraftの中で **t** キーを押すとチャットが開くよ。

```javascript
player.onChat("2", function () {
})
```

## ステップ 2
``||player:チャットコマンド||``の中で、エージェントが **オークの板材** を数量 **64**、スロット **1** に設定するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setItem(PLANKS_OAK, 64, 1)` … スロット1にオークの板材を **64** 個入れるよ。

**使うブロックの名前**
- `PLANKS_OAK` … オークの板材

橋をかけるための材料を先に持たせておくよ。

```javascript
player.onChat("2", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
})
```

## ステップ 3
エージェントが **1** ブロック ``||agent:move forward||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 1)` … エージェントを前に **1** ブロック動かすよ。

がけのふちから1歩ふみ出して、橋をかけ始める場所に移動するよ。

```javascript
player.onChat("2", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
})
```

## ステップ 4

``||player:チャットコマンド||``の中で、エージェントが **下** にブロックがないかどうかをチェックする ``||loops:もし〇〇ならくりかえす||``をコードで書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`while (!(条件)) { }` … `!` は「〜でない」という意味だよ。条件が **false** の間くり返すよ。<br>
`agent.detect(AgentDetection.Block, DOWN)` … エージェントの下にブロックがあるかを調べるよ。

合わせて「下にブロックが **ない** 間くり返す」になるよ。
谷をわたりきって地面にとどいたら、自然に止まるんだ。

```javascript
player.onChat("2", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    while (!(agent.detect(AgentDetection.Block, DOWN))) {
    	
    }
})
```

## ステップ 5

``||loops:もし〇〇ならくりかえす||``の中で、エージェントが **下** にブロックを置くようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.place(DOWN)` … エージェントが持っているブロックを下に置くよ。

足もとに板材を置いて、橋の床を作っていくよ。

**使う向きの名前**
- `FORWARD` … 前
- `UP` … 上
- `DOWN` … 下
- `LEFT_TURN` … 左に回転

```javascript
player.onChat("2", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    while (!(agent.detect(AgentDetection.Block, DOWN))) {
        agent.place(DOWN)
    }
})
```

## ステップ 6

``||agent:place down||`` コマンドの後で、エージェントが **前に1ブロック** 移動するようにコードを書きます。そして ``||loops:もし〇〇ならくりかえす||``を終了します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 1)` … エージェントを前に **1** ブロック動かすよ。

「下に置く → 前に進む」をくり返すと橋がのびていくよ。
順番を逆にすると空中に取り残されるので気をつけてね。

```javascript
player.onChat("2", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    while (!(agent.detect(AgentDetection.Block, DOWN))) {
        agent.place(DOWN)
        agent.move(FORWARD, 1)
    }
})
```
## ステップ 7
**実行** ボタンを押して、Minecraftに入り、**t** を押して **build** と入力して試してみましょう。

```ghost
agent.teleportToPlayer()
```

### ~ tutorialhint
**使い方**<br>
チャットで **2** と打ってみよう。

エージェントが谷のほうを向いていないと橋がかからないよ。
下にブロックがある場所で始めると、1回も動かずに終わってしまうよ。

```javascript
player.onChat("2", function () { 
    agent.setItem(PLANKS_OAK, 64, 1) 
    agent.move(FORWARD, 1) 
    while (!(agent.detect(AgentDetection.Block, DOWN))) { 
        agent.place(DOWN) 
        agent.move(FORWARD, 1) 
    } 
}) 
```
