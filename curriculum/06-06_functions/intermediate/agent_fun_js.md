### @explicitHints true
# エージェント楽しい関数の改造: JavaScript

## ステップ 1
``||player:チャットコマンド||`` **carrot**、``||player:チャットコマンド||`` **chicken**、``||player:チャットコマンド||`` **snowball** が用意されています。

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

前のアクティビティで作ったコードが用意されているよ。
今回はこれを作りかえていくよ。

## ステップ 2
用意されている **carrot** ``||player:チャットコマンド||``の名前を **torches** に変更します。``||agent:スロットに設定(せってい)させる||`` を **Torch** に変更し、数を **32** 個、スロット **1** に設定します。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("torches", function () { })` … コマンドの名前を **torches** に変えるよ。<br>
`agent.setItem(TORCHES, 32, 1)` … スロット1にたいまつを **32** 個入れるよ。

**使うアイテムの名前**
- `TORCHES` … たいまつ

名前と中身を書きかえると、動きが変わるよ。
`player.runChatCommand` で呼ぶ名前も合わせて変える必要があるよ。

```javascript
player.onChat("torches", function () {
    agent.setItem(TORCHES, 32, 1)
})
```

## ステップ 3

既存の ``||loops:for||`` ループを変更して、12回の植え付けサイクルを完了します。

**注意**: これは (4x3) または (3x4) のループで実現できます。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let index = 0; index < 4; index++) { }` … **4** 回くり返すよ。

外のループ × 内のループ = ぜんぶの回数になるよ。
**4 × 3 = 12** でも **3 × 4 = 12** でも12回になるね。
かけ算で考えるのがポイントだよ。

```javascript
player.onChat("torches", function () {
    agent.setItem(TORCHES, 32, 1)
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 3; index++) {
        	
        }
        agent.move(BACK, 5)
        agent.move(RIGHT, 2)
    }
})
```

## ステップ 4
blaze rod が ``||player:○○が使(つか)われた時(とき)||`` されたときのコードを変更して、3つの ``||player:チャットコマンド||`` **carrot**、**chicken**、**snowball** すべてが **carrot** チャットコマンドの代わりに **torches** ``||player:on chat|`` コマンドを実行するようにしましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.runChatCommand("torches")` … **torches** コマンドを呼び出すよ。

ステップ2で名前を変えたので、呼び出す側も **carrot** から **torches** に
直す必要があるよ。片方だけ直すと動かないから気をつけてね。

```javascript
player.onItemInteracted(BLAZE_ROD, function () { 
    player.runChatCommand("torches") 
    player.runChatCommand("chicken") 
    player.runChatCommand("snowball") 
})
```

## ステップ 5
**Play** ボタンを押して、Minecraftに戻り、チャットに **torches**、**chicken**、**snowball** コマンドを入力して何が起こるか見てみましょう。

### ~ tutorialhint
**使い方**<br>
ブレイズロッドを使うか、チャットで **torches**、**chicken**、**snowball** を打ってみよう。

たいまつが置かれるようになったか確認してね。

## ステップ 6
**Play** ボタンを押して、コードを書くところに戻り、用意されている他の ``||player:チャットコマンド||`` **chicken** と **snowball** を変更しましょう。

### ~ tutorialhint
**ヒント**<br>
`mobs.spawn` の動物を別のものに変えたり、`for` の回数を変えたりしてみよう。

**使える動物の名前の例**
- `COW` … ウシ
- `PIG` … ブタ
- `SHEEP` … 羊
- `WOLF` … オオカミ

数を大きくしすぎると重くなるので、少しずつ試してね。

## ステップ 7
Minecraftに戻り、チャットに **chicken** と **snowball** コマンドを入力して何が起こるか見てみましょう。
### ~ tutorialhint
**使い方**<br>
チャットで **chicken** と **snowball** を打って、変えたところを確かめよう。

思ったとおりに動かないときは、`for` の回数と `mobs.spawn` の中身を見直してね。
