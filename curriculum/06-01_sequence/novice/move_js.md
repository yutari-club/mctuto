### @explicitHints true
# エージェントの移動: JavaScript

## ステップ 1
``||player:チャットコマンド||``のコードを書いて、**"tp"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("tp", function () { })` … チャットで **tp** と打ったときに動くコードだよ。

Minecraftの中で **t** キーを押すとチャットが開くよ。

```javascript
player.onChat("tp", function () {
})
```

## ステップ 2

**tp** ``||player:チャットコマンド||``の中で、エージェントが ``||agent:teleport to player||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.teleportToPlayer()` … エージェントを自分の位置にもどすよ。

エージェントが遠くに行ってしまったときは、これで呼びもどせるよ。

```javascript
player.onChat("tp", function () {
    agent.teleportToPlayer()
})
```

## ステップ 3

別の ``||player:チャットコマンド||``のコードを書いて、**"fd"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("fd", function () { })` … チャットで **fd** と打ったときに動くコードだよ。

**fd** は forward（前）の short（短い形）だよ。名前がちがえばいくつでも作れるよ。

```javascript
player.onChat("fd", function () {
})
```

## ステップ 4

``||player:チャットコマンド||`` **fd** コマンドの中で、エージェントが ``||agent:移動(いどう)させる||`` するようにコードを書いて、**forward by 5** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 5)` … エージェントを前に **5** ブロック動かすよ。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

```javascript
player.onChat("fd", function () {
    agent.move(FORWARD, 5)
})
```

## ステップ 5

別の ``||player:チャットコマンド||``のコードを書いて、**"lt"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("lt", function () { })` … チャットで **lt** と打ったときに動くコードだよ。

**lt** は left turn（左に回る）の短い形だよ。

```javascript
player.onChat("lt", function () {
})
```

## ステップ 6

``||player:チャットコマンド||`` **lt** コマンドの中で、エージェントが ``||agent:turn||`` するようにコードを書いて、**turn left** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.turn(LEFT_TURN)` … エージェントを左に回転させるよ。

回転だけで、場所は動かないよ。向きを変えてから `agent.move` で進むのがコツだよ。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

```javascript
player.onChat("lt", function () {
    agent.turn(LEFT_TURN)
})
```

## ステップ 7

さらに別の ``||player:チャットコマンド||``を作って、**"rt"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("rt", function () { })` … チャットで **rt** と打ったときに動くコードだよ。

**rt** は right turn（右に回る）の短い形だよ。

```javascript
player.onChat("rt", function () {
    agent.turn(RIGHT_TURN)
})
```

## ステップ 8

**rt** チャットコマンドの中で、``||agent:agent||`` が **turn right** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.turn(RIGHT_TURN)` … エージェントを右に回転させるよ。

これで前・左・右・呼びもどしの4つのコマンドがそろったね。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

```javascript
player.onChat("rt", function () {
    agent.turn(RIGHT_TURN)
})
```

## ステップ 9

**Play** ボタンを押し、Minecraftに戻り、**t** を押してチャットを開いて、コマンド **tp**、**rt**、**lt**、**fd** を一つずつ入力して何が起こるかを見てみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **tp** → **rt** → **lt** → **fd** を1つずつ打ってみよう。

打つたびにエージェントがどう動くかをよく見てね。
コマンドを組み合わせると、思った場所まで動かせるようになるよ。

```javascript
player.onChat("lt", function () {
    agent.turn(LEFT_TURN)
})
player.onChat("fd", function () {
    agent.move(FORWARD, 5)
})
player.onChat("tp", function () {
    agent.teleportToPlayer()
player.onChat("rt", function () { 
    agent.turn(RIGHT_TURN) 

})
```