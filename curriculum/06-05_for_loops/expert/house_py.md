### @explicitHints true
# 家のForループ: Python

## ステップ 1
``||player:チャットコマンド||``を作って、``||agent:エージェントがプレイヤーにテレポート||`` するようにします。名前を **tp** にします。 

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`agent.teleport_to_player()` … エージェントを自分の位置にもどすよ。

家を建てる前に、まずエージェントを自分の近くに呼べるようにしておくよ。

```python
def on_chat():
    agent.teleport_to_player()
player.on_chat("tp", on_chat)
```

## ステップ 2
別の ``||player:チャットコマンド||``を作って、名前を **walls** にします。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat2():` … 2つ目の関数を作るよ。<br>
`player.on_chat("walls", on_chat2)` … チャットで **walls** と打ったときに動くコードだよ。

**walls** は「壁（かべ）」という意味だよ。
壁と屋根を別のコマンドに分けておくと、1つずつ確かめられるよ。

```python
def on_chat2():
    pass
player.on_chat("walls", on_chat2)

```

## ステップ 3
**walls** の ``||player:チャットコマンド||`` の中で、``||agent:エージェントブロックまたはアイテム設定(せってい)||`` を使って **アカシアの木の板** を数 **64** でスロット **1** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_item(PLANKS_ACACIA, 64, 1)` … スロット1にアカシアの木の板を **64** 個入れるよ。

**使うブロックの名前**
- `PLANKS_ACACIA` … アカシアの木の板
- `BRICKS_SLAB` … レンガのハーフブロック

```python
def on_chat2():
    agent.set_item(PLANKS_ACACIA, 64, 1)
player.on_chat("walls", on_chat2)
```

## ステップ 4
**walls** の ``||player:チャットコマンド||``の中で、``||agent:移動(いどう)||`` **上に1歩** を **3回** 繰り返す ``||loops:for||`` ループを作りましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index in range(3):` … その下の字下げしたコードを **3** 回くり返すよ。<br>
`agent.move(UP, 1)` … エージェントを上に **1** ブロック動かすよ。

これが壁の「高さ」のループだよ。3段ぶんの壁を作ることになるね。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `RIGHT` … 右へ平行移動
- `UP` … 上
- `DOWN` … 下
- `RIGHT_TURN` … 右に回転

```python
 def on_chat2():
    agent.set_item(PLANKS_ACACIA, 64, 1)
    for index in range(3):
        agent.move(UP, 1)
player.on_chat("walls", on_chat2)
```

## ステップ 5
最初の ``||loops:for||`` ループの中で、``||agent:移動(いどう)||`` コードの下に、``||agent:エージェント右(みぎ)に回転(かいてん)||`` を **4回** 繰り返す別の ``||loops:for||`` ループを作りましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index2 in range(4):` … その下の字下げしたコードを **4** 回くり返すよ。<br>
`agent.turn(RIGHT_TURN)` … エージェントを右に回転させるよ。

これが壁の「4つの面」のループだよ。
1面作って右に曲がる、を4回くり返すと四角い部屋になるよ。

```python
def on_chat2():
    agent.set_item(PLANKS_ACACIA, 64, 1)
    for index in range(3):
        agent.move(UP, 1)
        for index2 in range(4):
            agent.turn(RIGHT_TURN)
player.on_chat("walls", on_chat2)
```

## ステップ 6
2番目の ``||loops:for||`` ループの中で、``||agent:右(みぎ)に回転(かいてん)||`` コードの上に、``||agent:置(お)く||`` 下と ``||agent:移動(いどう)||`` **前に1歩** を **4回** 繰り返す3番目の ``||loops:for||`` ループを作りましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index3 in range(4):` … さらに内側のループだよ。<br>
`agent.place(DOWN)` … 持っているブロックを下に置くよ。<br>
`agent.move(FORWARD, 1)` … 前に **1** ブロック動かすよ。

ループが3重（高さ → 面 → 長さ）になっているのがこの教材のポイントだよ。
字下げが3段になるので、ずれないように気をつけてね。

```python
def on_chat2():
    agent.set_item(PLANKS_ACACIA, 64, 1)
    for index in range(3):
        agent.move(UP, 1)
        for index2 in range(4):
            for index3 in range(4):
                agent.place(DOWN)
                agent.move(FORWARD, 1)
            agent.turn(RIGHT_TURN)
player.on_chat("walls", on_chat2)
```

## ステップ 7
新しい ``||player:チャットコマンド||``を作って、名前を **roof** にします。   

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat3():` … 3つ目の関数を作るよ。<br>
`player.on_chat("roof", on_chat3)` … チャットで **roof** と打ったときに動くコードだよ。

**roof** は「屋根（やね）」という意味だよ。

```python
def on_chat3():
    pass
player.on_chat("roof", on_chat3)
```

## ステップ 8
``||agent:エージェントブロックまたはアイテム設定(せってい)||`` を使って **レンガハーフブロック** を数 **64** でスロット **1** に設定し、エージェントが ``||agent:移動(いどう)||`` **上に1歩** するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_item(BRICKS_SLAB, 64, 1)` … スロット1にレンガのハーフブロックを **64** 個入れるよ。<br>
`agent.move(UP, 1)` … 上に **1** ブロック動かすよ。

**使うブロックの名前**
- `BRICKS_SLAB` … レンガのハーフブロック

壁のいちばん上に乗ってから屋根を作り始めるよ。

```python
def on_chat3():
    agent.set_item(BRICKS_SLAB, 64, 1)
    agent.move(UP, 1)
player.on_chat("roof", on_chat3)
```

## ステップ 9
**roof** の ``||player:チャットコマンド||``の中で、``||agent:エージェント移動(いどう)||`` **後ろに4歩** と ``||agent:移動(いどう)||`` **右に1歩** を **4回** 繰り返す ``||loops:for||`` ループを作りましょう。  
	
### ~ tutorialhint
**コマンドの意味**<br>
`for index4 in range(4):` … **4** 回くり返すよ。<br>
`agent.move(BACK, 1)` … 後ろに **1** ブロック動かすよ。<br>
`agent.move(RIGHT, 1)` … 右に **1** ブロック動かすよ。

屋根は面ではなく「板を1列ずつ横にずらして並べる」作り方だよ。

```python
def on_chat3():
    agent.set_item(BRICKS_SLAB, 64, 1)
    agent.move(UP, 1)
    for index4 in range(4):
        agent.move(BACK, 1)
        agent.move(RIGHT, 1)
player.on_chat("roof", on_chat3)
```

## ステップ 10
前の ``||loops:for||`` ループの中で、``||agent:エージェント移動(いどう)||`` **後ろ** の上に、``||agent:エージェント下(もと)に置(お)く||`` と ``||agent:移動(いどう)||`` **前に1歩** を **4回** 繰り返す別の ``||loops:for||`` ループを作りましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index5 in range(4):` … さらに内側のループだよ。<br>
`agent.place(DOWN)` … 持っているブロックを下に置くよ。<br>
`agent.move(FORWARD, 1)` … 前に **1** ブロック動かすよ。

1列ぶん屋根を並べるループだよ。
外のループで横にずれて、4列ぶんの屋根ができるよ。

```python
def on_chat3():
    agent.set_item(BRICKS_SLAB, 64, 1)
    agent.move(UP, 1)
    for index4 in range(4):
        for index5 in range(4):
            agent.place(DOWN)
            agent.move(FORWARD, 1)
        agent.move(BACK, 1)
        agent.move(RIGHT, 1)
player.on_chat("roof", on_chat3)
```

## ステップ 11
**Play** ボタンを押して、Minecraftに入って、**walls** と **roof** をテストします。 

### ~ tutorialhint
**使い方**<br>
チャットで **tp** → **walls** → **roof** の順に打ってみよう。

壁ができる前に屋根を作ると、空中に屋根だけができてしまうよ。
順番を守ってね。

```python
def on_chat():
    agent.teleport_to_player()
player.on_chat("tp", on_chat)
def on_chat2():
    agent.set_item(PLANKS_ACACIA, 64, 1)
    for index in range(3):
        agent.move(UP, 1)
        for index2 in range(4):
            for index3 in range(4):
                agent.place(DOWN)
                agent.move(FORWARD, 1)
            agent.turn(RIGHT_TURN)
player.on_chat("walls", on_chat2)
def on_chat3():
    agent.set_item(BRICKS_SLAB, 64, 1)
    agent.move(UP, 1)
    for index4 in range(4):
        for index5 in range(4):
            agent.place(DOWN)
            agent.move(FORWARD, 1)
        agent.move(BACK, 1)
        agent.move(RIGHT, 1)
player.on_chat("roof", on_chat3)
```

