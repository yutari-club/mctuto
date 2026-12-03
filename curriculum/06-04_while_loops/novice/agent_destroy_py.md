### @explicitHints true
# エージェントによる通路破壊: Python


## ステップ 1
``||player:チャットコマンド||``を作成し、**"1"** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("1", on_chat)` … チャットで **1** と打ったときに動くコードだよ。

`pass` は「まだ何もしない」という意味だよ。

```python
def on_chat():
    pass
player.on_chat("1", on_chat)
```

## ステップ 2
``||player:チャットコマンド||``の中に ``||loops:もし〇〇ならくりかえす||``を入れて、エージェントが前にブロックを見つけている間、ループが続くようにします。

### ~ tutorialhint
**コマンドの意味**<br>
`while 条件:` … 条件が **True** の間、その下の字下げしたコードをくり返すよ。<br>
`agent.detect(AgentDetection.BLOCK, FORWARD)` … エージェントの前にブロックがあるかを調べるよ。

「前にブロックがある間ずっとくり返す」という意味になるよ。
ブロックがなくなったら自然に止まるのが `while` のよさだよ。

```python
def on_chat():
    while agent.detect(AgentDetection.BLOCK, FORWARD):
        pass
player.on_chat("1", on_chat)
```

## ステップ 3
``||loops:もし〇〇ならくりかえす||``の中で、エージェントが **前のブロック** を ``||agent:破壊(はかい)させる||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.destroy(FORWARD)` … エージェントの前のブロックをこわすよ。

**使う向きの名前**
- `FORWARD` … 前
- `UP` … 上
- `DOWN` … 下
- `LEFT_TURN` … 左に回転

```python
def on_chat():
    while agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.destroy(FORWARD)
player.on_chat("1", on_chat)
```

## ステップ 4

``||loops:もし〇〇ならくりかえす||``の中の ``||agent:destroy forward||`` コードの後で、エージェントが **1** ブロック ``||agent:move forward||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 1)` … エージェントを前に **1** ブロック動かすよ。

「こわす → 進む」をくり返すことで、通路をほり進んでいけるよ。
`while` の中に入れるため、字下げをそろえるのを忘れないでね。

```python
def on_chat():
    while agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
player.on_chat("1", on_chat)
```

## ステップ 5

エージェントが ``||agent:moves forward||`` した後で **上のブロック** を ``||agent:破壊(はかい)させる||`` するようにコードを書き、そして ``||loops:もし〇〇ならくりかえす||``を **終了** します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.destroy(UP)` … エージェントの上のブロックをこわすよ。

上もこわすと、自分が通れる高さ2ブロックの通路になるよ。

**使う向きの名前**
- `FORWARD` … 前
- `UP` … 上
- `DOWN` … 下
- `LEFT_TURN` … 左に回転

```python
def on_chat():
    while agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
        agent.destroy(UP)
player.on_chat("1", on_chat)
```
## ステップ 6

**実行** ボタンを押して、Minecraftに入り、**t** を押して **destroy** と入力して試してみましょう。

```ghost
agent.teleportToPlayer()
```

### ~ tutorialhint
**使い方**<br>
チャットで **1** と打ってみよう。

エージェントが壁を向いていないと、`while` の条件が最初から **False** になって
1回も動かないよ。向きを確認してね。

```python
def on_chat(): 
    while agent.detect(AgentDetection.BLOCK, FORWARD): 
        agent.destroy(FORWARD) 
        agent.move(FORWARD, 1) 
        agent.destroy(UP) 
player.on_chat("1", on_chat) 
```
