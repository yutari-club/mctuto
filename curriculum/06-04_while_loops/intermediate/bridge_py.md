### @explicitHints true
# 橋を建設: Python


## ステップ 1
``||player:チャットコマンド||``を作って、**"2"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("2", on_chat)` … チャットで **2** と打ったときに動くコードだよ。

`pass` は「まだ何もしない」という意味だよ。

```python
def on_chat():
    pass
player.on_chat("2", on_chat)
```

## ステップ 2
``||player:チャットコマンド||``の中で、エージェントが **オークの板材** を数量 **64**、スロット **1** に設定するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_item(PLANKS_OAK, 64, 1)` … スロット1にオークの板材を **64** 個入れるよ。

**使うブロックの名前**
- `PLANKS_OAK` … オークの板材

橋をかけるための材料を先に持たせておくよ。

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
player.on_chat("2", on_chat)
```

## ステップ 3
エージェントが **1** ブロック ``||agent:move forward||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 1)` … エージェントを前に **1** ブロック動かすよ。

がけのふちから1歩ふみ出して、橋をかけ始める場所に移動するよ。

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
player.on_chat("2", on_chat)
```

## ステップ 4

``||player:チャットコマンド||``の中で、エージェントが **下** にブロックがないかどうかをチェックする ``||loops:もし〇〇ならくりかえす||``をコードで書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`while not (条件):` … `not` は「〜でない」という意味だよ。条件が **False** の間くり返すよ。<br>
`agent.detect(AgentDetection.BLOCK, DOWN)` … エージェントの下にブロックがあるかを調べるよ。

合わせて「下にブロックが **ない** 間くり返す」になるよ。
谷をわたりきって地面にとどいたら、自然に止まるんだ。

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    while not (agent.detect(AgentDetection.BLOCK, DOWN)):
        pass
player.on_chat("2", on_chat)
```

## ステップ 5

``||loops:もし〇〇ならくりかえす||``の中で、エージェントが **下** にブロックを置くようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.place(DOWN)` … エージェントが持っているブロックを下に置くよ。

足もとに板材を置いて、橋の床を作っていくよ。

**使う向きの名前**
- `FORWARD` … 前
- `UP` … 上
- `DOWN` … 下
- `LEFT_TURN` … 左に回転

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    while not (agent.detect(AgentDetection.BLOCK, DOWN)):
        agent.place(DOWN)
player.on_chat("2", on_chat)
```

## ステップ 6

``||agent:place down||`` コマンドの後で、エージェントが **前に1ブロック** 移動するようにコードを書き、そして ``||loops:もし〇〇ならくりかえす||``を終了します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 1)` … エージェントを前に **1** ブロック動かすよ。

「下に置く → 前に進む」をくり返すと橋がのびていくよ。
`while` の中に入れるため、字下げをそろえるのを忘れないでね。

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    while not (agent.detect(AgentDetection.BLOCK, DOWN)):
        agent.place(DOWN)
        agent.move(FORWARD, 1)
player.on_chat("2", on_chat)
```
## ステップ 7

**実行** ボタンを押して、Minecraftに入り、**t** を押して **build** と入力して試してみましょう。

```ghost
agent.teleportToPlayer()
```

### ~ tutorialhint
**使い方**<br>
チャットで **2** と打ってみよう。

エージェントが谷のほうを向いていないと橋がかからないよ。
下にブロックがある場所で始めると、1回も動かずに終わってしまうよ。

```python
def on_chat(): 
    agent.set_item(PLANKS_OAK, 64, 1) 
    agent.move(FORWARD, 1) 
    while not (agent.detect(AgentDetection.BLOCK, DOWN)): 
        agent.place(DOWN) 
        agent.move(FORWARD, 1) 
player.on_chat("2", on_chat) 
```
