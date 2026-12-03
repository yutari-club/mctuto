### @explicitHints true
# エージェント楽しい関数の改造: Python

## ステップ 1
``||player:チャットコマンド||`` **carrot**、``||player:チャットコマンド||`` **chicken**、``||player:チャットコマンド||`` **snowball** が用意されています。ヒントを確認してください。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_item(CARROTS, 64, 1)` … スロット1にニンジンを **64** 個入れるよ。<br>
`agent.till(FORWARD)` … 前の地面を耕すよ。<br>
`mobs.spawn(CHICKEN, pos(0, 0, 0))` … 指定した位置に動物を出すよ。

**使うアイテムと動物の名前**
- `CARROTS` … ニンジン
- `CHICKEN` … ニワトリ
- `SNOWBALL_PROJECTILE_MOB` … 雪玉

前のアクティビティで作ったコードが用意されているよ。
今回はこれを作りかえていくよ。

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
    for index in range(3):
        for index2 in range(5):
            agent.till(FORWARD)
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.move(BACK, 5)
        agent.move(RIGHT, 2)
player.on_chat("carrot", on_chat)
def on_chat2():
    for index3 in range(15):
        mobs.spawn(CHICKEN, pos(0, 0, 0))
player.on_chat("chicken", on_chat2)
def on_chat3():
    for index4 in range(15):
        mobs.spawn(SNOWBALL_PROJECTILE_MOB, pos(0, 10, 0))
player.on_chat("snowball", on_chat3)
def item_interacted_blaze_rod():
    player.run_chat_command("carrot")
    player.run_chat_command("chicken")
    player.run_chat_command("snowball")
player.on_item_interacted(BLAZE_ROD, item_interacted_blaze_rod)
```

## ステップ 2
用意されている **carrot** ``||player:チャットコマンド||``の名前を **torches** に変更します。``||agent:スロットに設定(せってい)させる||`` を **Torch** に変更し、数を **32** 個、スロット **1** に設定します。

### ~ tutorialhint
**コマンドの意味**<br>
`player.on_chat("torches", on_chat)` … コマンドの名前を **torches** に変えるよ。<br>
`agent.set_item(TORCH, 32, 1)` … スロット1にたいまつを **32** 個入れるよ。

**使うアイテムの名前**
- `TORCH` … たいまつ

名前と中身を書きかえると、動きが変わるよ。
`player.run_chat_command` で呼ぶ名前も合わせて変える必要があるよ。

```python
def on_chat():
    agent.set_item(TORCH, 32, 1)
player.on_chat("torches", on_chat)
```

## ステップ 3

既存の ``||loops:for||`` ループを変更して、12回の植え付けサイクルを完了します。

**注意**: これは (4x3) または (3x4) のループで実現できます。

### ~ tutorialhint
**コマンドの意味**<br>
`for index in range(3):` と `for index2 in range(4):` … 外側と内側のループだよ。

外のループ × 内のループ = ぜんぶの回数になるよ。
**4 × 3 = 12** でも **3 × 4 = 12** でも12回になるね。
かけ算で考えるのがポイントだよ。

```python
def on_chat():
    agent.set_item(TORCH, 32, 1)
    for index in range(3):
        for index2 in range(4):
            agent.till(FORWARD)
            agent.move(FORWARD, 1)
            agent.place(FORWARD)
        agent.move(BACK, 5)
        agent.move(RIGHT, 2)
player.on_chat("torches", on_chat)
```

## ステップ 4
blaze rod が ``||player:○○が使(つか)われた時(とき)||`` されたときのコードを変更して、3つの ``||player:チャットコマンド||`` **carrot**、**chicken**、**snowball** すべてが **carrot** チャットコマンドの代わりに **torches** ``||player:on chat|`` コマンドを実行するようにしましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.run_chat_command("torches")` … **torches** コマンドを呼び出すよ。

ステップ2で名前を変えたので、呼び出す側も **carrot** から **torches** に
直す必要があるよ。片方だけ直すと動かないから気をつけてね。

```python
def item_interacted_blaze_rod():
    player.run_chat_command("torches")
    player.run_chat_command("chicken")
    player.run_chat_command("snowball")
player.on_item_interacted(BLAZE_ROD, item_interacted_blaze_rod)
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
`mobs.spawn` の動物を別のものに変えたり、`range()` の回数を変えたりしてみよう。

**使える動物の名前の例**
- `COW` … ウシ
- `PIG` … ブタ
- `SHEEP` … 羊
- `WOLF` … オオカミ

数を大きくしすぎると重くなるので、少しずつ試してね。

## ステップ 7
**Play** ボタンを押して、Minecraftに戻り、チャットに **chicken** と **snowball** コマンドを入力して何が起こるか見てみましょう。
### ~ tutorialhint
**使い方**<br>
チャットで **chicken** と **snowball** を打って、変えたところを確かめよう。

思ったとおりに動かないときは、`range()` の回数と `mobs.spawn` の中身を見直してね。
