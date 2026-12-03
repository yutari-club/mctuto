### @explicitHints true
# エージェントの移動: Python

## ステップ 1
``||player:チャットコマンド||``のコードを書いて、**"tp"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("tp", on_chat)` … チャットで **tp** と打ったときに、その関数を動かすよ。

`pass` は「まだ何もしない」という意味だよ。あとで中身を書きかえるよ。

```python
def on_chat():
    pass
player.on_chat("tp", on_chat)
```

## ステップ 2

**tp** ``||player:チャットコマンド||``の中で、エージェントが ``||agent:teleport to player||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.teleport_to_player()` … エージェントを自分の位置にもどすよ。

エージェントが遠くに行ってしまったときは、これで呼びもどせるよ。

```python
def on_chat():
    agent.teleport_to_player()
player.on_chat("tp", on_chat)
```

## ステップ 3

別の ``||player:チャットコマンド||``のコードを書いて、**"fd"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat2():` … 2つ目の関数を作るよ。名前がかぶらないように数字を付けるよ。<br>
`player.on_chat("fd", on_chat2)` … チャットで **fd** と打ったときに動くコードだよ。

**fd** は forward（前）の短い形だよ。

```python
def on_chat2():
    pass
player.on_chat("fd", on_chat)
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

```python
def on_chat2():
    agent.move(FORWARD, 5)
player.on_chat("fd", on_chat2)
```

## ステップ 5

別の ``||player:チャットコマンド||``のコードを書いて、**"lt"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat3():` … 3つ目の関数を作るよ。<br>
`player.on_chat("lt", on_chat3)` … チャットで **lt** と打ったときに動くコードだよ。

**lt** は left turn（左に回る）の短い形だよ。

```python
def on_chat3():
        pass
player.on_chat("lt", on_chat3)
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

```python
def on_chat3():
        agent.turn(LEFT_TURN)
player.on_chat("lt", on_chat3)
```

## ステップ 7

さらに別の ``||player:チャットコマンド||``を作って、**rt** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat4():` … 4つ目の関数を作るよ。<br>
`player.on_chat("rt", on_chat4)` … チャットで **rt** と打ったときに動くコードだよ。

**rt** は right turn（右に回る）の短い形だよ。

```python
def on_chat4():
        pass
player.on_chat("rt", on_chat4)
```

## ステップ 8

**rt** チャットコマンドの中で、``||agent||`` が **turn right** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.turn(RIGHT_TURN)` … エージェントを右に回転させるよ。

これで前・左・右・呼びもどしの4つのコマンドがそろったね。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

```python
def on_chat4():
        agent.turn(RIGHT_TURN)
player.on_chat("rt", on_chat4)
```

## ステップ 9

**Play** ボタンを押し、Minecraftに戻り、**t** を押してチャットを開いて、コマンド **tp**、**rt**、**lt**、**fd** を一つずつ入力して何が起こるかを見てみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **tp** → **rt** → **lt** → **fd** を1つずつ打ってみよう。

打つたびにエージェントがどう動くかをよく見てね。
関数の中は字下げ（インデント）がそろっているか確認してね。

```python
def on_chat():
        agent.teleport_to_player()
player.on_chat("tp", on_chat)
def on_chat2():
    agent.move(FORWARD, 5)
player.on_chat("fd", on_chat2)
def on_chat3():
        agent.turn(LEFT_TURN)
player.on_chat("lt", on_chat3)
def on_chat4():
        agent.turn(RIGHT_TURN)
player.on_chat("rt", on_chat4)
```