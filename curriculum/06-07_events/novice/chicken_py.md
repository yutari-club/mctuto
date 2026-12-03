### @explicitHints true
# にわとりの雨: Python


## ステップ 1
``||player:チャットコマンド||``コマンドを作って、**"chicken"**と名前をつけましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("chicken", on_chat)` … チャットで **chicken** と打ったときにその関数を動かすよ。

これが「イベント」だよ。
決まったことが起きたときに自動で動くコードのことだよ。

```python
def on_chat():
    pass
player.on_chat("chicken", on_chat)
```

## ステップ 2

``||player:チャットコマンド||``コマンドの中で、プレイヤーの頭の上**10**ブロックの位置(0, **10**, 0)に、にわとりを出現させます。

**Play**ボタンを押してMinecraftに行き、**t**を押してチャットを開き、**chicken**と入力してにわとりを1匹出現させます。

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(CHICKEN, pos(0, 10, 0))` … 指定した位置に動物を出すよ。

**使う動物の名前**
- `CHICKEN` … にわとり

`pos(0, 10, 0)` の **10** は **y**（高さ）だよ。
自分のいる場所から10ブロック上、つまり頭の上に出てくるよ。

```python
def on_chat():
    mobs.spawn(CHICKEN, pos(0, 10, 0))
player.on_chat("chicken", on_chat)
```

## ステップ 3

出現コードを**100回**繰り返すために、出現コードの周りに``||loops: for loop||``を置きましょう。

**Play**ボタンを押してMinecraftに行き、**t**を押してチャットを開き、**chicken**と入力してにわとりを100匹出現させます。

### ~ tutorialhint
**コマンドの意味**<br>
`for index in range(100):` … その下の字下げしたコードを **100** 回くり返すよ。

出現のコードをループの中に入れると、にわとりが100匹になるよ。
字下げを1段ふやすのを忘れないでね。

```python
def on_chat():
    for index in range(100):
        mobs.spawn(CHICKEN, pos(0, 10, 0))
player.on_chat("chicken", on_chat)
```
