### @explicitHints true
# メガジャンプ: Python

## ステップ 1
**"jump"** という名前の ``||player:チャットコマンド||``を追加します。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("jump", on_chat)` … チャットで **jump** と打ったときに、その関数を動かすよ。

`pass` は「まだ何もしない」という意味だよ。

```python
def on_chat():
    pass
player.on_chat("jump", on_chat)
```

## ステップ 2

``||player:chat||`` コマンドの中にコードを追加して、プレイヤーを位置 **(0,100,0)** に ``||player:teleport||`` します（現在の位置より100ブロック高い位置）。

### ~ tutorialhint
**コマンドの意味**<br>
`player.teleport(pos(0, 100, 0))` … 自分を指定した位置にテレポートさせるよ。<br>
`pos(x, y, z)` … いま立っている場所からどれだけずれた所かを表すよ。

`pos(0, 100, 0)` の **100** は **y**（高さ）だよ。いまの場所より100ブロック上に飛ぶよ。

```python
def on_chat(): 
    player.teleport(pos(0, 100, 0)) 
player.on_chat("jump", on_chat) 
```

## ステップ 3

Minecraftでチャットに jump と入力して試してみましょう。


### ~ tutorialhint
**使い方**<br>
チャットで **jump** と打ってみよう。

空に打ち上げられるよ。落ちてもだいじょうぶなように、水の上などで試すと安心だよ。

## ステップ 4

"jump" チャットコマンドに **num1** という名前の ``||variable: variable||`` を追加します。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat(num1):` … 関数が数を1つ受け取れるようにするよ。

このように受け取る値を「引数（ひきすう）」と言うよ。
**jump 50** と打つと **50** が **num1** に入るよ。

```python
def on_chat(num1): 
    player.teleport(pos(0, 100, 0)) 
player.on_chat("jump", on_chat) 
```

## ステップ 5

``||player:teleport||`` 位置の **100** を ``||variable:variable||`` **num1** に変更します。

### ~ tutorialhint
**コマンドの意味**<br>
`player.teleport(pos(0, num1, 0))` … 高さの数を **num1** に置きかえるよ。

これで、チャットで打った数だけ飛べるようになるよ。
**100** のように決まった数を書くのではなく、変数にするのがポイントだよ。

```python
def on_chat(num1):
    player.teleport(pos(0, num1, 0))
player.on_chat("jump", on_chat) 
```

## ステップ 6

Minecraftでチャットに jump と数字を入力して試してみましょう。（例：jump 50 または jump 100）

### ~ tutorialhint
**使い方**<br>
チャットで **jump 50** や **jump 100** のように、数を付けて打ってみよう。

数を変えると飛ぶ高さが変わるよ。
これが変数を使うよさだよ。コードを書きかえずにいろいろ試せるんだ。

```python
def on_chat(num1):
    player.teleport(pos(0, 100, 0))
player.on_chat("jump", on_chat)
```