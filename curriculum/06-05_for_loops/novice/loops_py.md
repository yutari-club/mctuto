### @explicitHints true
# ループ: Python

## ステップ 1
``||player:○○が使(つか)われた時(とき)||`` イベントをコードで書いて、**骨**に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def item_interacted_bone():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_item_interacted(BONE, item_interacted_bone)` … アイテムを使ったときにその関数を動かすよ。

**使うアイテムの名前**
- `BONE` … 骨

骨を持って右クリック（スマホなら長押し）すると動くよ。

```python
def item_interacted_bone():
    pass
player.on_item_interacted(BONE, item_interacted_bone)
```

## ステップ 2
``||player:||○○が使われた時`` イベントの中に、**6** 回繰り返す ``||loops:for||`` ループをコードで書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index in range(6):` … その下の字下げしたコードを **6** 回くり返すよ。

`index` は何回目かを数える変数だよ。**0** から始まって **5** までの6回だよ。
くり返す回数が決まっているときは `for` が便利だよ。

```python
def item_interacted_bone():
    for index in range(6):
        pass
player.on_item_interacted(BONE, item_interacted_bone)
```

## ステップ 3
``||loops:for||`` ループの中で、**ゾンビ ウマ**を(0,0,0)に出現させましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0))` … 指定した位置に動物を出すよ。

**使う動物の名前**
- `ZOMBIE_HORSE` … ゾンビウマ
- `SKELETON_HORSE` … スケルトンウマ

`pos(0, 0, 0)` は自分が立っている場所だよ。
`for` ループの中に入れたので、6匹まとめて出てくるよ。

```python
def item_interacted_bone():
    for index in range(6):
        mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0))
player.on_item_interacted(BONE, item_interacted_bone)
```

## ステップ 4
**骨** ``||player:○○が使(つか)われた時(とき)||`` の中に、**4** 回繰り返す別の ``||loops:for||`` ループをコードで書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index2 in range(4):` … その下の字下げしたコードを **4** 回くり返すよ。

名前を `index2` にしているのは、別のループだと分かりやすくするためだよ。
さっきの `for` と同じ深さ（字下げ）にそろえるのがポイントだよ。

```python
def item_interacted_bone():
    for index in range(6):
        mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0))
    for index2 in range(4):
        pass
player.on_item_interacted(BONE, item_interacted_bone)
```

## ステップ 5
``||loops:for||`` ループの中で、**スケルトン ウマ**を(0,0,0)に出現させましょう。  

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(SKELETON_HORSE, pos(0, 0, 0))` … スケルトンウマを出すよ。

**使う動物の名前**
- `SKELETON_HORSE` … スケルトンウマ

これでゾンビウマが6匹、スケルトンウマが4匹出てくるよ。

```python
def item_interacted_bone():
    for index in range(6):
        mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0))
    for index2 in range(4):
        mobs.spawn(SKELETON_HORSE, pos(0, 0, 0))
player.on_item_interacted(BONE, item_interacted_bone)
```

## ステップ 6
**Play**ボタンを押して、Minecraftに入って全てのイベントをテストしてみましょう。

### ~ tutorialhint
**使い方**<br>
骨を手に持って、右クリック（長押し）してみよう。

ウマが10匹まとまって出てくるよ。
数を変えたいときは `range()` の中の数字を書きかえてね。

```python
def item_interacted_bone():
    for index in range(6):
        mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0))
    for index2 in range(4):
        mobs.spawn(SKELETON_HORSE, pos(0, 0, 0))
player.on_item_interacted(BONE, item_interacted_bone)
```

