### @explicitHints true
# エージェントの迷路: Python

## ステップ 1
``||player:チャットコマンド||``のコードを書いて、**tp** という名前を付けて、エージェントが ``||agent:teleport to player||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`agent.teleport_to_player()` … エージェントを自分の位置にもどすよ。

迷路を作る前に、まずエージェントを自分の近くに呼べるようにしておくよ。

```python
def on_chat():
    pass
player.on_chat("fence", on_chat)
```

## ステップ 2

別の ``||player:チャットコマンド||``のコードを書いて、**side1** という名前を付けて、エージェントが ``||agent:place on move||`` するようにコードを書いて、**true** に設定しましょう。``||agent:set item||`` コマンドを追加し、カウントを **64** に設定します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_assist(PLACE_ON_MOVE, True)` … エージェントが動くときに、通ったあとへ自動でブロックを置くようにするよ。<br>
`agent.set_item(GRASS, 64, 1)` … スロット1に草ブロックを **64** 個入れるよ。

**使うブロックの名前**
- `GRASS` … 草ブロック

Pythonでは **True**・**False** の最初の文字が大文字になるよ。

```python
def on_chat():
    agent.set_assist(PLACE_ON_MOVE, True)
    agent.set_item(GRASS, 64, 1)
player.on_chat("side1", on_chat)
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

```python
def on_chat2(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
player.on_chat("side1", on_chat2)
```

## ステップ 4

エージェントが **5** で ``||agent:move forward||``、``||agent:turn||`` **right**、そして再び ``||agent:移動(いどう)させる||`` **forward by 5** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 5)` … エージェントを前に **5** ブロック動かすよ。<br>
`agent.turn(RIGHT_TURN)` … エージェントを右に回転させるよ。

数と向きを1つでもまちがえると形がずれるよ。ゆっくり確認しながら書いてね。

```python
def on_chat2(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 5) 
 player.on_chat("side1", on_chat2)
```

## ステップ 5

エージェントが ``||agent:place on move||`` し、**false** に設定するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_assist(PLACE_ON_MOVE, False)` … 動いたときの自動ブロック置きをやめるよ。

ここから先は壁を作らずに移動したいので、いったんオフにするよ。

```python
def on_chat2(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 5) 
    agent.set_assist(PLACE_ON_MOVE, False) 
 player.on_chat("side1", on_chat2)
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

```python
def on_chat2(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 5) 
    agent.set_assist(PLACE_ON_MOVE, False) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 2) 
    agent.turn(LEFT_TURN) 
player.on_chat("side1", on_chat2)
```

## ステップ 7

新しい ``||player:チャットコマンド||``のコードを書いて、**side2** という名前を付けます。エージェントが ``||agent:place on move||`` を **true** にするようにコードを書きます。``||agent:set item||`` コマンドを追加し、カウントを **64** に設定します。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat3():` … 3つ目の関数を作るよ。<br>
`player.on_chat("side2", on_chat3)` … チャットで **side2** と打ったときに動くコードだよ。

2つ目の壁は別のコマンドに分けておくよ。

```python
def on_chat3(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.set_item(GRASS, 64, 1)
 player.on_chat("side2", on_chat3)
```

## ステップ 8

エージェントが ``||agent:移動(いどう)させる||`` **forward by 7** し、次に ``||agent:turn||`` **left** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 7)` … エージェントを前に **7** ブロック動かすよ。<br>
`agent.turn(LEFT_TURN)` … 左に回転させるよ。

2つ目の壁も「進む → 回る」のくり返しで作るよ。

```python
def on_chat3(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 7) 
    agent.turn(LEFT_TURN) 
player.on_chat("side2", on_chat3)
```

## ステップ 9

エージェントが ``||agent:移動(いどう)させる||`` **forward by 5** し、次に ``||agent:turn||`` **right** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 5)` … 前に **5** ブロック動かすよ。<br>
`agent.turn(RIGHT_TURN)` … 右に回転させるよ。

左と右をまちがえやすいので、画面でエージェントの向きを見ながら進めてね。

```python
def on_chat3(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 7) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
player.on_chat("side2", on_chat3)
```

## ステップ 10

最後に、エージェントが ``||agent:移動(いどう)させる||`` **forward by 3** するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 3)` … 前に **3** ブロック動かすよ。

これで2つ目の壁が完成するよ。

```python
def on_chat3(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 7) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 3) 
player.on_chat("side2", on_chat3)
```

## ステップ 11

Minecraftに戻り、**tp** を押して「tp」と入力してから、チャット行に **side2** を押して「side2」と入力して、エージェントが2番目の壁を作るのを見てみましょう。

### 完全なコード:

### ~ tutorialhint
**使い方**<br>
チャットで **tp** → **side1** → **side2** の順に打ってみよう。

先に **tp** でエージェントを自分の近くに呼んでからにしてね。
関数の中の字下げ（インデント）がそろっているかも確認してね。

```python
def on_chat(): 
    agent.teleport_to_player() 
player.on_chat("tp", on_chat) 
def on_chat2(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 4) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 5) 
    agent.set_assist(PLACE_ON_MOVE, False) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 2) 
    agent.turn(LEFT_TURN) 
player.on_chat("side1", on_chat2) 
def on_chat3(): 
    agent.set_assist(PLACE_ON_MOVE, True) 
    agent.move(FORWARD, 7) 
    agent.turn(LEFT_TURN) 
    agent.move(FORWARD, 5) 
    agent.turn(RIGHT_TURN) 
    agent.move(FORWARD, 3) 
player.on_chat("side2", on_chat3)
```