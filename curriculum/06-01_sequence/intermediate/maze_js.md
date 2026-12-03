### @explicitHints true
# エージェントの迷路: JavaScript

## ステップ 1
``||player:チャットコマンド||``のコードを書いて、**tp** という名前を付けて、エージェントが ``||agent:teleport to player||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("tp", function () { })` … チャットで **tp** と打ったときに動くコードだよ。<br>
`agent.teleportToPlayer()` … エージェントを自分の位置にもどすよ。

迷路を作る前に、まずエージェントを自分の近くに呼べるようにしておくよ。

```javascript
player.onChat("tp", function () {
})
```

## ステップ 2

別の ``||player:チャットコマンド||``のコードを書いて、**side1** という名前を付けて、エージェントが ``||agent:place on move||`` するようにコードを書いて、**true** に設定しましょう。``||agent:agent set item||`` コマンドを追加し、カウントを **64** に設定します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setAssist(PLACE_ON_MOVE, true)` … エージェントが動くときに、通ったあとへ自動でブロックを置くようにするよ。<br>
`agent.setItem(GRASS, 64, 1)` … スロット1に草ブロックを **64** 個入れるよ。

**使うブロックの名前**
- `GRASS` … 草ブロック

この2つがそろうと、エージェントが歩くだけで壁が作れるよ。

```javascript
player.onChat("side1", function () { 
    agent.setAssist(PLACE_ON_MOVE, true)
    agent.setItem(GRASS, 64, 1) 
   
}) 
```

## ステップ 3

エージェントが **4** で ``||agent:move forward||`` し、次に **turn left** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 4)` … エージェントを前に **4** ブロック動かすよ。<br>
`agent.turn(LEFT_TURN)` … エージェントを左に回転させるよ。

「進む → 回る」のくり返しで迷路の形を作っていくよ。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

```javascript
player.onChat("side1", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
}) 
```

## ステップ 4

エージェントが **5** で ``||agent:move forward||``、``||agent:agent turn||`` **right**、そして再び ``||agent:移動(いどう)させる||`` **forward by 5** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 5)` … エージェントを前に **5** ブロック動かすよ。<br>
`agent.turn(RIGHT_TURN)` … エージェントを右に回転させるよ。

数と向きを1つでもまちがえると形がずれるよ。ゆっくり確認しながら書いてね。

```javascript
player.onChat("side1", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 5) 
    })
```

## ステップ 5

エージェントが ``||agent:place on move||`` し、**false** に設定するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setAssist(PLACE_ON_MOVE, false)` … 動いたときの自動ブロック置きをやめるよ。

ここから先は壁を作らずに移動したいので、いったんオフにするよ。

```javascript
player.onChat("side1", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 5) 
    agent.setAssist(PLACE_ON_MOVE, false) 
    }) 
```

## ステップ 6

エージェントが ``||agent:turn||`` **left**、``||agent:移動(いどう)させる||`` **forward by 2**、そして再び ``||agent:turn||`` **left** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.turn(LEFT_TURN)` … 左に回転させるよ。<br>
`agent.move(FORWARD, 2)` … 前に **2** ブロック動かすよ。

ブロックを置かずに移動して、次の壁を作る場所まで行くよ。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

```javascript
player.onChat("side1", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 5) 
    agent.setAssist(PLACE_ON_MOVE, false) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 2) 
    agent.turn(LEFT_TURN) 
})
```

## ステップ 7

新しい ``||player:チャットコマンド||``のコードを書いて、**side2** という名前を付けます。エージェントが ``||agent:place on move||`` を **true** にするようにコードを書きます。``||agent:agent set item||`` コマンドを追加し、カウントを **64** に設定します。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("side2", function () { })` … チャットで **side2** と打ったときに動くコードだよ。

2つ目の壁は別のコマンドに分けておくよ。
こうすると、壁を1つずつ確かめながら作れるよ。

```javascript
player.onChat("side2", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.setItem(GRASS, 64, 1) 
    }) 
```

## ステップ 8

エージェントが ``||agent:移動(いどう)させる||`` **forward by 7** し、次に ``||agent:turn||`` **left** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 7)` … エージェントを前に **7** ブロック動かすよ。<br>
`agent.turn(LEFT_TURN)` … 左に回転させるよ。

2つ目の壁も「進む → 回る」のくり返しで作るよ。

```javascript
player.onChat("side2", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 7) 
    agent.turn(LEFT_TURN) 
})
```

## ステップ 9

エージェントが ``||agent:移動(いどう)させる||`` **forward by 5** し、次に ``||agent:turn||`` **right** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 5)` … 前に **5** ブロック動かすよ。<br>
`agent.turn(RIGHT_TURN)` … 右に回転させるよ。

左と右をまちがえやすいので、画面でエージェントの向きを見ながら進めてね。

```javascript
player.onChat("side2", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 7) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
})
```

## ステップ 10

最後に、エージェントが ``||agent:移動(いどう)させる||`` **forward by 3** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 3)` … 前に **3** ブロック動かすよ。

これで2つ目の壁が完成するよ。

```javascript
player.onChat("side2", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 7) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
})
```

## ステップ 11

Minecraftに戻り、**tp** を押して「tp」と入力してから、チャット行に **side2** を押して「side2」と入力して、エージェントが2番目の壁を作るのを見てみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **tp** → **side1** → **side2** の順に打ってみよう。

先に **tp** でエージェントを自分の近くに呼んでからにしてね。
形がおかしいときは、`agent.move` の数と `agent.turn` の向きを見直してみよう。

```javascript
player.onChat("tp", function () { 
    agent.teleportToPlayer() 
}) 
player.onChat("side1", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 5) 
    agent.setAssist(PLACE_ON_MOVE, false) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 2) 
    agent.turn(LEFT_TURN) 
}) 
player.onChat("side2", function () { 
    agent.setAssist(PLACE_ON_MOVE, true) 
    agent.move(FORWARD, 7) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 3) 
})
```