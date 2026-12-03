### @explicitHints true
# エージェント楽しい関数: Python

## ステップ 1
ヒントに "carrots"、"chicken"、"snowball" の ``||player:チャットコマンド||``のコードが用意されています。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_item(CARROTS, 64, 1)` … スロット1にニンジンを **64** 個入れるよ。<br>
`agent.till(FORWARD)` … 前の地面を耕すよ。<br>
`mobs.spawn(CHICKEN, pos(0, 0, 0))` … 指定した位置に動物を出すよ。

**使うアイテムと動物の名前**
- `CARROTS` … ニンジン
- `CHICKEN` … ニワトリ
- `SNOWBALL_PROJECTILE_MOB` … 雪玉

3つの関数が用意されているよ。まずは1つずつ動かして、何が起きるか見てみよう。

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
```

## ステップ 2
blaze rod が ``||player:○○が使(つか)われた時(とき)||`` されたときに、**carrot**、**chicken**、**snowball** の ``||player:チャットコマンド||``が実行されるようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def item_interacted_blaze_rod():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_item_interacted(BLAZE_ROD, item_interacted_blaze_rod)` … アイテムを使ったときにその関数を動かすよ。<br>
`player.run_chat_command("carrot")` … チャットコマンドをコードの中から実行するよ。

**使うアイテムの名前**
- `BLAZE_ROD` … ブレイズロッド

これが今回のポイントだよ。同じコードを何度も書くのではなく、
作ってあるコマンドを「呼び出す」ことでまとめて動かせるんだ。

```python
def item_interacted_blaze_rod():
    player.run_chat_command("carrot")
    player.run_chat_command("chicken")
    player.run_chat_command("snowball")
player.on_item_interacted(BLAZE_ROD, item_interacted_blaze_rod)
```

## ステップ 3
**Play** ボタンを押して、Minecraftに戻り、チャットに **carrot**、**chicken**、**snowball** コマンドを入力して何が起こるか見てみましょう。


### ~ tutorialhint
**使い方**<br>
ブレイズロッドを手に持って、右クリック（長押し）してみよう。

3つのコマンドがまとめて動くよ。
チャットで **carrot**、**chicken**、**snowball** を1つずつ打って、
動きを比べてみるのもおすすめだよ。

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