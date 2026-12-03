# 木を切る: Javascript

## ステップ 1

``||player:チャットコマンド||``を作って、**"tp"** という名前を付けましょう。

```javascript
player.onChat("tp", function () {
})
```

## ステップ 2

``||player:チャットコマンド||``の中で、エージェントがプレイヤーに ``||agent:teleport||`` するようにコードを書きましょう。

```javascript
player.onChat("tp", function () {
    agent.teleportToPlayer()
})
```

## ステップ 3

別の ``||player:チャットコマンド||`` を作って、**"chop"** という名前を付けましょう。

```javascript
player.onChat("chop", function () {
})
```

## ステップ 4

新しい ``||variable: variable||`` を作って、**height** という名前を付けて、**0** に設定しましょう。

```javascript
let height = 0
player.onChat("lt", function () {
    agent.turn(LEFT_TURN)
})
player.onChat("tp", function () {
    agent.teleportToPlayer()
})
player.onChat("chop", function () {
    height = 0
})
```

## ステップ 5

**chop** ``||player:チャットコマンド||``の中の **height** 変数の直下に、**while the agent detects a block forward** で始まる ``||loops:もし〇〇ならくりかえす||``を作って。

```javascript
player.onChat("chop", function () {
    height = 0
    while (agent.detect(AgentDetection.Block, FORWARD)) {
    	
    }
```

## ステップ 6

``||loops:もし〇〇ならくりかえす||``に追加して、**height** ``||variable: variable||`` を **height plus 1** の値に変更します。

```javascript
    while (agent.detect(AgentDetection.Block, FORWARD)) {
        height += 1
    }
```

## ステップ 7

``||loops:もし〇〇ならくりかえす||``の中で、変数 **height** の下に、エージェントが **destroy up** するようにコードを書きましょう。

また、**agent move up by 1** の行を追加します。

```javascript
    height += 1
        agent.destroy(UP)
        agent.move(UP, 1)
    }
```

## ステップ 8

``||loops:もし〇〇ならくりかえす||``の後に ``||loops:for||`` ループを追加しましょう。**height** 変数を ``||loops:くりかえし○○回(かい)||`` ループの **times** 引数に挿入しましょう。

```javascript
for (let index = 0; index < height; index++) {
    } 
```

## ステップ 9

``||loops:for||`` ループの内側に、**agent move down by 1** と **agent destroy forward** の行を追加します。

```javascript
for (let index = 0; index < height; index++) {
        agent.move(DOWN, 1)
        agent.destroy(FORWARD)
    }
```

## ステップ 10

``||loops:for||`` ループの後に、エージェントが ``||agent:collect all||`` するようにコードを書きましょう。

```javascript
    }
    agent.collectAll()
})
```

## ステップ 11

Minecraftに入り、**t** を押して**tp** と入力し、**chop** と入力してチャットコマンドをテストしてみましょう。

```javascript
player.onChat("farm", function () { 
    agent.setItem(CARROTS, 64, 1) 
    for (let index = 0; index < 3; index++) { 
        for (let index = 0; index < 5; index++) { 
            agent.till(FORWARD) 
            agent.move(FORWARD, 1) 
            agent.place(FORWARD) 

        } 
        agent.move(BACK, 5) 
        agent.move(RIGHT, 2) 

    } 

}) 
```