### @explicitHints true
# オセロットの囲い: JavaScript

## ステップ 1
``||player:チャットコマンド||``のコードを書いて、**fence** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("fence", function () { })` … チャットで **fence** と打ったときに動くコードだよ。

**fence** は「さく（フェンス）」という意味だよ。

```javascript
player.onChat("fence", function () {
})
```

## ステップ 2

世界位置 **-695, 9, 880** で **West** を向いた ``||builder:builder teleport||`` のコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`builder.teleportTo(world(x, y, z))` … ビルダーを指定した座標に移動させるよ。<br>
`builder.face(WEST)` … ビルダーを西向きにするよ。

**使う方角の名前**
- `NORTH` … 北
- `SOUTH` … 南
- `EAST` … 東
- `WEST` … 西

ビルダーはエージェントとちがって、見えないまま線を引ける道具だよ。

```javascript
player.onChat("1", function () {
    builder.teleportTo(positions.createWorld(-18, 4, -50))
    builder.face(WEST)
})
```

## ステップ 3

ビルダーを **forward by 21** で ``||builder:Move||`` します。

### ~ tutorialhint
**コマンドの意味**<br>
`builder.move(FORWARD, 21)` … ビルダーを前に **21** ブロック動かすよ。

この時点ではまだブロックは置かれないよ。あとでまとめて置くからだよ。

```javascript
    builder.face(WEST) 
    builder.move(FORWARD, 21) 
}) 
```

## ステップ 4

ビルダーを **right** に ``||builder:Turn||`` します。

### ~ tutorialhint
**コマンドの意味**<br>
`builder.turn(RIGHT_TURN)` … ビルダーを右に回転させるよ。

長方形を作るには、角で向きを変える必要があるね。

```javascript
    builder.move(FORWARD, 21)
    builder.turn(RIGHT_TURN)
    
})
```

## ステップ 5

ビルダーを **forward by 9** で ``||builder:Move||`` し、**right** に ``||builder:turn||`` します。

### ~ tutorialhint
**コマンドの意味**<br>
`builder.move(FORWARD, 9)` … ビルダーを前に **9** ブロック動かすよ。<br>
`builder.turn(RIGHT_TURN)` … 右に回転させるよ。

**21** と **9** が長方形の2つの辺の長さになるよ。

```javascript
    builder.turn(RIGHT_TURN)
    builder.move(FORWARD, 9)
    builder.turn(RIGHT_TURN)
    })
```

## ステップ 6

ビルダーを **forward by 21** で ``||builder:Move||``、**right** に ``||builder:turn||``、そして **forward by 9** で ``||builder:move||`` します。

### ~ tutorialhint
**コマンドの意味**<br>
`builder.move(FORWARD, 21)` … 前に **21** ブロック動かすよ。

これで長方形の4辺を1周したことになるよ。
向かい合う辺は同じ長さ（**21** と **21**、**9** と **9**）になっているか確認してね。

```javascript
    builder.turn(RIGHT_TURN)
    builder.move(FORWARD, 21)
    builder.turn(RIGHT_TURN)
    builder.move(FORWARD, 9)
})
```

## ステップ 7

長方形の周りにフェンスを置くには、ビルダーが **Oak Fence** で構築しながら以前のパスを ``||builder:trace||`` するコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`builder.tracePath(OAK_FENCE)` … ビルダーが通ってきた道すじに、まとめてブロックを置くよ。

**使うブロックの名前**
- `OAK_FENCE` … オークのさく

これが今回のポイントだよ。先に道すじを作って、最後に一気にさくを立てるんだ。

```javascript
    builder.move(FORWARD, 9)
    builder.tracePath(OAK_FENCE)
})
```

## ステップ 8

作ったばかりのフェンスの中に1匹の **ocelot** をランダムに ``||mobs:spawn||`` しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(OCELOT, randpos(world(...), world(...)))` … 2つの座標で囲んだ四角の中の、どこかランダムな場所に動物を出すよ。

**使う動物の名前**
- `OCELOT` … オセロット（ヤマネコ）
- `WOLF` … オオカミ

`randpos` の2つの座標は、さくの内側になるようにしてね。

```javascript
    builder.tracePath(OAK_FENCE)
    mobs.spawn(OCELOT, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
})
```

## ステップ 9

作ったばかりのフェンスの中に別の **ocelot** をランダムに ``||mobs:spawn||`` しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(OCELOT, randpos(...))` … もう1匹オセロットを出すよ。

同じコマンドをもう一度書くだけで2匹目が出せるよ。
出てくる場所はランダムなので、毎回ちがう場所になるよ。

```javascript
    mobs.spawn(OCELOT, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
    mobs.spawn(OCELOT, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
})
```

## ステップ 10

作ったばかりのフェンスの中に2匹のオオカミをランダムに ``||mobs:spawn||`` しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(WOLF, randpos(...))` … オオカミを出すよ。

**使う動物の名前**
- `WOLF` … オオカミ

2匹出したいので、同じ行を2回書くよ。
オセロットとオオカミを同じさくに入れると何が起きるか、見てみよう。

```javascript
    mobs.spawn(OCELOT, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
    mobs.spawn(WOLF, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
    mobs.spawn(WOLF, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
})
```

## ステップ 11

Minecraftに戻り、コードをテストしてみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **fence** と打ってみよう。

さくの形がおかしいときは `builder.move` の数を、動物が外に出てしまうときは
`randpos` の座標がさくの内側になっているかを見直してね。

```javascript
player.onChat("fence", function () {
    builder.teleportTo(positions.createWorld(-695, 9, 880))
    builder.face(WEST)
    builder.move(FORWARD, 21)
    builder.turn(RIGHT_TURN)
    builder.move(FORWARD, 9)
    builder.turn(RIGHT_TURN)
    builder.move(FORWARD, 21)
    builder.turn(RIGHT_TURN)
    builder.move(FORWARD, 9)
    builder.tracePath(OAK_FENCE)
    mobs.spawn(OCELOT, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
    mobs.spawn(OCELOT, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
    mobs.spawn(WOLF, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
    mobs.spawn(WOLF, randpos(
    world(-698, 9, 870),
    world(-715, 9, 880)
    ))
})
```