### @explicitHints true
# エージェント楽しい関数: JavaScript

## ステップ 1
"carrots"、"chicken"、"snowball" の ``||player:チャットコマンド||``のコードが用意されています。

```template
player.onChat("carrot", function () {
    agent.setItem(CARROTS, 64, 1)
    for (let index = 0; index < 3; index++) {
        for (let index = 0; index < 5; index++) {
            agent.till(FORWARD)
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.move(BACK, 5)
        agent.move(RIGHT, 2)
    }
})
player.onChat("chicken", function () {
    for (let index = 0; index < 15; index++) {
        mobs.spawn(CHICKEN, pos(0, 0, 0))
    }
})
player.onChat("snowball", function () {
    for (let index = 0; index < 15; index++) {
        mobs.spawn(SNOWBALL_PROJECTILE_MOB, pos(0, 10, 0))
    }
})
```

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setItem(CARROTS, 64, 1)` … スロット1にニンジンを **64** 個入れるよ。<br>
`agent.till(FORWARD)` … 前の地面を耕すよ。<br>
`mobs.spawn(CHICKEN, pos(0, 0, 0))` … 指定した位置に動物を出すよ。

**使うアイテムと動物の名前**
- `CARROTS` … ニンジン
- `CHICKEN` … ニワトリ
- `SNOWBALL_PROJECTILE_MOB` … 雪玉

3つのコマンドが用意されているよ。まずは1つずつ動かして、何が起きるか見てみよう。

## ステップ 2
**blaze rod** が ``||player: used||`` されたときに、**carrot**、**chicken**、**snowball** の ``||player:チャットコマンド||``が実行されるようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onItemInteracted(BLAZE_ROD, function () { })` … 持っているアイテムを使ったときに動くコードだよ。<br>
`player.runChatCommand("carrot")` … チャットコマンドをコードの中から実行するよ。

**使うアイテムの名前**
- `BLAZE_ROD` … ブレイズロッド

これが今回のポイントだよ。同じコードを何度も書くのではなく、
作ってあるコマンドを「呼び出す」ことでまとめて動かせるんだ。

```javascript
player.onItemInteracted(BLAZE_ROD, function () {
    player.runChatCommand("carrot")
    player.runChatCommand("chicken")
    player.runChatCommand("snowball")
})
```

## ステップ 3
**Play** ボタンを押して、Minecraftに戻り、チャットに **carrot**、**chicken**、**snowball** コマンドを入力して何が起こるか見てみましょう。

### ~ tutorialhint
**使い方**<br>
ブレイズロッドを手に持って、右クリック（長押し）してみよう。

3つのコマンドがまとめて動くよ。
チャットで **carrot**、**chicken**、**snowball** を1つずつ打って、
動きを比べてみるのもおすすめだよ。

```javascript
player.onChat("carrot", function () {
    agent.setItem(CARROTS, 64, 1)
    for (let index = 0; index < 3; index++) {
        for (let index = 0; index < 5; index++) {
            agent.till(FORWARD)
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.move(BACK, 5)
        agent.move(RIGHT, 2)
    }
})
player.onChat("chicken", function () {
    for (let index = 0; index < 15; index++) {
        mobs.spawn(CHICKEN, pos(0, 0, 0))
    }
})
player.onChat("snowball", function () {
    for (let index = 0; index < 15; index++) {
        mobs.spawn(SNOWBALL_PROJECTILE_MOB, pos(0, 10, 0))
    }
})
player.onItemInteracted(BLAZE_ROD, function () {
    player.runChatCommand("carrot")
    player.runChatCommand("chicken")
    player.runChatCommand("snowball")
})
```