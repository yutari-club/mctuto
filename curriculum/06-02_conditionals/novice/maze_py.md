### @explicitHints true
# エージェントの迷路: Python


## ステップ 1

エージェントが前方にブロックを検出するかどうかを評価する ``||logic: もし〇〇なら||`` 文を作って。**true** と評価された場合、左に曲がります。

### ~ tutorialhint
**コマンドの意味**<br>
`if 条件:` … 条件が **True**（正しい）のときだけ、その下の字下げ（インデント）したコードを動かすよ。<br>
`agent.detect(AgentDetection.BLOCK, FORWARD)` … エージェントの前にブロックがあるかを調べるよ。あれば **True** になるよ。<br>
`agent.turn(LEFT_TURN)` … エージェントを左に回転させるよ。

**使う向きの名前**
- `FORWARD` … 前
- `LEFT_TURN` … 左に回転
- `RIGHT_TURN` … 右に回転

```python
if agent.detect(AgentDetection.BLOCK, FORWARD):
    agent.turn(LEFT_TURN)
```

## ステップ 2

``||logic: if||`` 文に ``||でなければ||`` を追加し、``||agent:移動(いどう)させる||`` **forward by 1** コマンドの指示を含めます。

**NOTE:** 完全な文は ``||logic: if-else||`` 文になります。

### ~ tutorialhint
**コマンドの意味**<br>
`else:` … `if` の条件が **False**（正しくない）だったときに動くコードだよ。<br>
`agent.move(FORWARD, 1)` … エージェントを前に1ブロック動かすよ。

前にブロックが「ある」なら左に曲がる、「ない」なら前に進む。
これで壁をよけながら迷路を進めるよ。

```python
        agent.turn(LEFT_TURN)
    else:
        agent.move(FORWARD, 1)
```

## ステップ 3

``||logic: if-else||`` 文を ``||loops: forever||`` ループの中に置きます。これにより、これらのステップは停止するまで続きます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_forever():` … くり返したい中身をまとめた関数を作るよ。<br>
`loops.forever(on_forever)` … その関数の中身をずっとくり返すよ。

Pythonでは字下げ（インデント）でコードのまとまりを表すよ。ずれないように気をつけてね。

```python
def on_forever():
    if agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.turn(LEFT_TURN)
    else:
        agent.move(FORWARD, 1)
loops.forever(on_forever)
```
## ステップ 5
**Play** ボタンを押し、Minecraftでコードを試してみましょう。

```ghost
agent.teleportToPlayer()
```
### ~ tutorialhint
**コマンドの意味**<br>
`agent.teleport_to_player()` … エージェントを自分の位置にもどすよ。

うまく動かないときは、エージェントが迷路の通路を向いているか確認してね。

```python
def on_forever():
    if agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.turn(LEFT_TURN)
    else:
        agent.move(FORWARD, 1)
loops.forever(on_forever)
```