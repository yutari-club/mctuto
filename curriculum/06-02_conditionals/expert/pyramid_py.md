### @explicitHints true
# エージェントのピラミッド: Python

## ステップ 1
``||player:チャットコマンド||``を作って、**"pyramid"** という名前を付けて、2番目の引数を **function (size)** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat(size):` … **size** という値を受け取る関数を作るよ。<br>
`player.on_chat("pyramid", on_chat)` … チャットで **pyramid 10** のように数を付けて打つと、その数が **size** に入るよ。

このように受け取る値を「引数（ひきすう）」と言うよ。
引数があると、1つのコマンドでいろいろな大きさのピラミッドが作れるよ。

```python
def on_chat(size):
    pass
player.on_chat("pyramid", on_chat)
```

## ステップ 2

**size** が 0 より大きいかどうかを評価する ``||logic:もし||`` 文を追加します。

### ~ tutorialhint
**コマンドの意味**<br>
`if size > 0:` … **size** が **0** より大きいときだけ、その下の字下げしたコードを動かすよ。

**0** 以下になったら止まるようにしておくのが大事だよ。あとでこのコマンドが自分を呼び出すからだよ。

```python
def on_chat(size):
    if size > 0:
        pass
player.on_chat("pyramid", on_chat)
```

## ステップ 3

``||logic:もし||`` 文の中で、エージェントが **sandstone** の ``||agent:スロットに設定(せってい)させる||`` を **size** 変数に **size** を掛けた値にするようにコードを書きましょう スロット1に。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_item(ブロック, 数, スロット)` … エージェントの持ち物スロットに、ブロックを指定した数だけ入れるよ。

**使うブロックの名前**
- `SANDSTONE` … 砂岩

`size * size` は **size** を2回かけた数だよ。**size** が **4** なら **16** 個だね。
1段分の床をうめるのに必要な数になるよ。

```python
if size > 0:
        agent.set_item(SANDSTONE, size * size, 1)
player.on_chat("pyramid", on_chat)
```

## ステップ 4

エージェントが 1 スロットを ``||agent:set the active slot||`` するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_slot(1)` … エージェントが使うスロットを **1** 番にするよ。

どのスロットのブロックを置くかを決めるコマンドだよ。
ステップ3で砂岩を入れたスロットと同じ番号にしてね。

```python
agent.set_item(SANDSTONE, size * size, 1)
        agent.set_slot(1)
player.on_chat("pyramid", on_chat)
```

## ステップ 5

次に、エージェントの ``||agent:place on move||`` を **true** に設定します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_assist(PLACE_ON_MOVE, True)` … エージェントが動くときに、通ったあとへ自動でブロックを置くようにするよ。

これを使うと、1歩ずつ置くコードを書かなくても床が作れるよ。

```python
agent.set_slot(1)
        agent.set_assist(PLACE_ON_MOVE, True)
player.on_chat("pyramid", on_chat)
```

## ステップ 6

変数 **i** を 0 から 4 引く 1 までとする ``||loops:for||`` ループを追加します。

### ~ tutorialhint
**コマンドの意味**<br>
`while 条件:` … 条件が **True** の間、その下の字下げしたコードをくり返すよ。<br>
`i += 1` … **i** を1増やすよ。これを忘れるとずっと止まらなくなるので注意してね。

`while i <= 4 - 1:` なら **i** は **0, 1, 2, 3** の4回くり返すよ。
Pythonでは `for i in range(4):` と書くこともできるよ。

```python
    agent.set_assist(PLACE_ON_MOVE, True)
        i = 0
        while i <= 0 - 0:
            i += 1
player.on_chat("pyramid", on_chat)
```

## ステップ 7

エージェントが **size** 変数の値で ``||agent:move forward||`` するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, size)` … エージェントを前に **size** ブロック動かすよ。

**使う向きの名前**
- `FORWARD` … 前
- `UP` … 上

動くだけでブロックが置かれるのは、ステップ5の設定のおかげだよ。

```python
        i = 0
        while i <= 0 - 0:
            agent.move(FORWARD, size)
            i += 1
```

## ステップ 8

エージェントが ``||agent:turn left||`` するようにコードを書き、``||loops:for||`` ループを終了しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.turn(LEFT_TURN)` … エージェントを左に回転させるよ。

「前に進む → 左に回る」を4回くり返すと、四角形が1周できるよ。

```python
while i <= 0 - 0:
            agent.move(FORWARD, size)
            agent.turn(LEFT_TURN)
            i += 1
```

## ステップ 9

``||loops:for||`` ループの後、ただし ``||logic:もし||`` 文の中で、エージェントが **move up by 1** するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(UP, 1)` … エージェントを上に1ブロック動かすよ。

1段できたら上にのぼって、次の段を作る準備をするよ。

```python
  i += 1
        agent.move(UP, 1)
```

## ステップ 10

エージェントの ``||agent:place on move||`` を **false** にコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.set_assist(PLACE_ON_MOVE, False)` … 動いたときの自動ブロック置きをやめるよ。

次の段を作るまでの移動で、よけいなブロックを置かないようにするよ。

```python
  agent.move(UP, 1)
        agent.set_assist(PLACE_ON_MOVE, False)
```

## ステップ 11

**pyramid** チャットに **size** 変数の値から 2 を引いた値を結合する ``||player:run chat||`` コマンドを置きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.run_chat_command("pyramid" + str(size - 2))` … チャットコマンドをコードの中から実行するよ。<br>
`str(数)` … 数を文字に変えるよ。文字と数はそのままつなげられないからだよ。

自分で自分を呼び出すことを「再帰（さいき）」と言うよ。
**size** を2ずつ減らしながら呼ぶので、だんだん小さい四角になってピラミッドの形になるよ。

```python
        agent.set_assist(PLACE_ON_MOVE, False)
        player.run_chat_command("pyramid" + ("" + str((size - 2))))
player.on_chat("pyramid", on_chat)
```

## ステップ 12

Minecraftに入り、**t** を押して**pyramid** と入力してチャットコマンドをテストしてみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **pyramid 10** のように数を付けて打ってみよう。

数を変えるとピラミッドの大きさが変わるよ。
大きい数にすると砂岩がたくさん必要になるので、足りているか確認してね。

```python
def on_chat(size):
    if size > 0:
        agent.set_item(SANDSTONE, size * size, 1)
        agent.set_slot(1)
        agent.set_assist(PLACE_ON_MOVE, True)
        i = 0
        while i <= 0 - 0:
            agent.move(FORWARD, size)
            agent.turn(LEFT_TURN)
            i += 1
        agent.move(UP, 1)
        agent.set_assist(PLACE_ON_MOVE, False)
        player.run_chat_command("pyramid" + str((size - 2)))
player.on_chat("pyramid", on_chat)
```
