### @explicitHints true
# 農場: Python

## ステップ 1
``||player:チャットコマンド||`` を作って、名前を **tp** にします。エージェントが ``||agent:プレイヤーにテレポート||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`agent.teleport_to_player()` … エージェントを自分の位置にもどすよ。

畑を作る前に、まずエージェントを自分の近くに呼べるようにしておくよ。

```python
def on_chat():
    agent.teleport_to_player()
player.on_chat("tp", on_chat)
```

## ステップ 2
``||player:チャットコマンド||``を作って、名前を **farm** にします。

### ~ tutorialhint
**コマンドの意味**<br>
`player.on_chat("farm", on_chat)` … チャットで **farm** と打ったときに動くコードだよ。

**farm** は「農場（のうじょう）」という意味だよ。

```python
def on_chat():
    pass
player.on_chat("farm", on_chat)
```

## ステップ 3
``||agent:エージェント||`` が **ニンジン** を **64個** スロット **1** に設定するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_item(CARROTS, 64, 1)` … スロット1にニンジンを **64** 個入れるよ。

**使うアイテムの名前**
- `CARROTS` … ニンジン

植える種を先に持たせておくよ。

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
player.on_chat("farm", on_chat)
```

## ステップ 4
``||loops:for||`` ループを作って、**2回** 繰り返すようにします。

### ~ tutorialhint
**コマンドの意味**<br>
`for index in range(2):` … その下の字下げしたコードを **2** 回くり返すよ。

これは畑の「列」をくり返すためのループだよ。
2列ぶんの畑を作ることになるね。

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
    for index in range(2):
        pass
player.on_chat("farm", on_chat)
```

## ステップ 5
``||loops:for||`` ループの中で、``||agent:エージェント||`` が **後ろに7歩** 移動するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(BACK, 7)` … エージェントを後ろに **7** ブロック動かすよ。

1列ぶん進んだあと、スタート地点までもどるための動きだよ。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `RIGHT` … 右へ平行移動
- `UP` … 上
- `DOWN` … 下
- `RIGHT_TURN` … 右に回転

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
    for index in range(2):
        agent.move(BACK, 7)
player.on_chat("farm", on_chat)
```

## ステップ 6
``||agent:エージェント移動(いどう)||`` **後ろ** の後に、``||agent:エージェント||`` が **右に4歩** 移動するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(RIGHT, 4)` … エージェントを右に **4** ブロック動かすよ。

`RIGHT_TURN`（回転）とちがって、`RIGHT` は向きを変えずに横に動くよ。
もどったあと横にずれることで、となりの列に移れるんだ。

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
    for index in range(2):
        agent.move(BACK, 7)
        agent.move(RIGHT, 4)
player.on_chat("farm", on_chat)
```

## ステップ 7
``||loops:for||`` ループを作って、**7回** 繰り返すようにします。これを最初の ``||loops:for||`` ループの中に置きますが、``||agent:エージェント移動(いどう)||`` 後ろコードの上に置きます。

### ~ tutorialhint
**コマンドの意味**<br>
`for index2 in range(7):` … その下の字下げしたコードを **7** 回くり返すよ。

ループの中にループを入れることを「入れ子（いれこ）」と言うよ。
外のループより1段深く字下げするのがポイントだよ。

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
    for index in range(2):
        for index2 in range(7):
            pass
        agent.move(BACK, 7)
        agent.move(RIGHT, 4)
player.on_chat("farm", on_chat)
```

## ステップ 8
中の ``||loops:for||`` ループの中で、``||agent:耕(たがや)す||`` を使って **前** を耕すようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.till(FORWARD)` … エージェントの前の地面を耕すよ。

耕さないと種を植えられないよ。まず土を畑に変えるんだ。

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
    for index in range(2):
        for index2 in range(7):
            agent.till(FORWARD)
        agent.move(BACK, 7)
        agent.move(RIGHT, 4)
player.on_chat("farm", on_chat)
```

## ステップ 9
``||agent:耕(たがや)す||`` の後に、``||agent:エージェント||`` が **前に1歩** 移動するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, 1)` … エージェントを前に **1** ブロック動かすよ。

耕したマスの上に乗る動きだよ。これで次のマスを耕せるようになるよ。

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
    for index in range(2):
        for index2 in range(7):
            agent.till(FORWARD)
            agent.move(FORWARD, 1)
        agent.move(BACK, 7)
        agent.move(RIGHT, 4)
player.on_chat("farm", on_chat)
```

## ステップ 10
``||agent:移動(いどう)||`` 前の後に、``||agent:置(お)く||`` を使って下に置くようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.place(DOWN)` … エージェントが持っているブロックを下に置くよ。

耕したマスの上に立ってから、足もとにニンジンを植えるよ。
「耕す → 進む → 植える」の順番が大事だよ。

```python
def on_chat():
    agent.set_item(CARROTS, 64, 1)
    for index in range(2):
        for index2 in range(7):
            agent.till(FORWARD)
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.move(BACK, 7)
        agent.move(RIGHT, 4)
player.on_chat("farm", on_chat)
```

## ステップ 11
**Play** ボタンを押して、Minecraftに入って、すべてのイベントをテストしましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **tp** → **farm** の順に打ってみよう。

畑の形がおかしいときは `agent.move` の数と `range()` の回数を見直してね。
字下げがずれていると、ループの外に出てしまうので注意だよ。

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
player.on_chat("farm", on_chat)
```

