### @explicitHints true
# 木を切る: Python

## ステップ 1

``||player:チャットコマンド||``を作って、**"tp"** という名前を付けましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("tp", on_chat)` … チャットで **tp** と打ったときに、その関数を動かすよ。

Minecraftの中で **t** キーを押すとチャットが開くよ。

```python
def on_chat():
    pass
player.on_chat("tp", on_chat)
```

## ステップ 2

``||player:chat||`` コマンドの中で、エージェントがプレイヤーに ``||agent:teleport||`` するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.teleport_to_player()` … エージェントを自分の位置にもどすよ。

エージェントが遠くに行ってしまったときは、これで呼びもどせるよ。

```python
def on_chat2():
    agent.teleport_to_player()
player.on_chat("tp", on_chat)
```

## ステップ 3

別の ``||player:chat||`` コマンドを作って、**"chop"** という名前を付けましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.on_chat("chop", on_chat3)` … チャットで **chop** と打ったときに動くコードだよ。

さっきと同じコマンドだけど、名前がちがえばいくつでも作れるよ。

```python
def on_chat3():
    pass
player.on_chat("chop", on_chat)
```

## ステップ 4

新しい ``||variable:variable||`` を作って、**height** という名前を付けて、**0** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`height = 0` … **height** という名前の変数を作って、**0** を入れるよ。

変数は数を覚えておく箱だよ。ここでは木の高さを数えるのに使うよ。

```python
height = 0
def on_chat():
    agent.turn(LEFT_TURN)
player.on_chat("lt", on_chat)
def on_chat2():
    agent.teleport_to_player()
player.on_chat("tp", on_chat2)
def on_chat3():
    height = 0
player.on_chat("chop", on_chat3)
```

## ステップ 5

**chop** ``||player:チャットコマンド||``の中の **height** 変数の直下に、**while the agent detects a block forward** で始まる ``||loops:もし〇〇ならくりかえす||``を作って。

### ~ tutorialhint
**コマンドの意味**<br>
`while 条件:` … 条件が **True** の間、その下の字下げしたコードをくり返すよ。<br>
`agent.detect(AgentDetection.BLOCK, FORWARD)` … エージェントの前にブロックがあるかを調べるよ。

「前に木がある間ずっとくり返す」という意味になるよ。

```python
def on_chat3():
    height = 0
    while agent.detect(AgentDetection.BLOCK, FORWARD):
        pass
player.on_chat("chop", on_chat3)
```

## ステップ 6

``||loops:もし〇〇ならくりかえす||``を追加して、**height** ``||variable:variable||`` を **height plus 1** の値に変更します。

### ~ tutorialhint
**コマンドの意味**<br>
`height += 1` … **height** の値を1増やすよ。`height = height + 1` と同じ意味だよ。

くり返すたびに1増えるので、木の高さが数えられるよ。

```python
    while agent.detect(AgentDetection.BLOCK, FORWARD):
        height += 1
player.on_chat("chop", on_chat3)
```

## ステップ 7

``||loops:もし〇〇ならくりかえす||``の中で、変数 **height** の下に、エージェントが **destroy up** するようにコードを書きましょう。

また、**agent move up by 1** の行を追加します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.destroy(UP)` … エージェントの上のブロックをこわすよ。<br>
`agent.move(UP, 1)` … エージェントを上に1ブロック動かすよ。

**使う向きの名前**
- `UP` … 上
- `DOWN` … 下
- `FORWARD` … 前

こわして上がる、をくり返して木を上までのぼるよ。

```python
        height += 1
        agent.destroy(UP)
        agent.move(UP, 1)
player.on_chat("chop", on_chat3)
```

## ステップ 8

``||loops:もし〇〇ならくりかえす||``の後に ``||loops:for||`` ループを追加しましょう。**height** 変数を ``||loops:くりかえし○○回(かい)||`` ループの **times** 引数に挿入しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index in range(height):` … その下の字下げしたコードを **height** 回くり返すよ。

`index` は何回目かを数える変数だよ。**0** から始まるよ。

```python
    for index in range(height):
```

## ステップ 9

``||loops:for||`` ループの内側に、**agent move down by 1** と **agent destroy forward** の行を追加します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(DOWN, 1)` … エージェントを下に1ブロック動かすよ。<br>
`agent.destroy(FORWARD)` … エージェントの前のブロックをこわすよ。

のぼった分だけ下りながら、前のブロックをこわしていくよ。

```python
    for index in range(height):
        agent.move(DOWN, 1)
        agent.destroy(FORWARD)
    player.on_chat("chop", on_chat3)
```

## ステップ 10

``||loops:for||`` ループの後に、エージェントが ``||agent:collect all||`` するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.collect_all()` … エージェントのまわりに落ちているアイテムを全部拾うよ。

こわした木が地面に落ちているので、最後に拾い集めるよ。

```python
    for index in range(height):
        agent.move(DOWN, 1)
        agent.destroy(FORWARD)
    agent.collect_all()
player.on_chat("chop", on_chat3)
```

## ステップ 11

Minecraftに入り、**t** を押して**tp** と入力し、**chop** と入力してチャットコマンドをテストしてみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **tp** → **chop** の順に打つよ。

先に **tp** でエージェントを自分の近くに呼んでから **chop** するのがポイントだよ。
エージェントが木を向いていないと動かないので、向きも確認してね。

```python
def on_chat(): 

    agent.set_item(CARROTS, 64, 1) 
```