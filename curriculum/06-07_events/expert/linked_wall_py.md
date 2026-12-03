### @explicitHints true
# つながる壁: Python

## ステップ 1

``||player:チャットコマンド||``コマンドのコードを書いて、**"position"**と名前をつけましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("position", on_chat)` … チャットで **position** と打ったときに動くコードだよ。

**position** は「位置」という意味だよ。
まず壁を作る場所を決めるコマンドから作るよ。

```python
def on_chat():
    pass
player.on_chat("position", on_chat)
```

## ステップ 2
変数**PlayerPosition**を作って、``||positions:world||``位置に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`PlayerPosition: Position = None` … 位置を入れておく変数を作るよ。<br>
`PlayerPosition = player.position()` … いまの自分の位置を変数に覚えさせるよ。

変数は関数の外（いちばん上）で作るのがルールだよ。
そうしないと、ほかの関数から使えなくなってしまうんだ。

```python
PlayerPosition: Position = None
def on_chat():
    PlayerPosition = player.position()
player.on_chat("position", on_chat)
```

## ステップ 3
``||player:チャットコマンド||``コマンドの中で、変数**from_position**を作って、**PlayerPosition**に（**6,0,0**）を加えた値と等しく設定しましょう。
	
### ~ tutorialhint
**コマンドの意味**<br>
`positions.add(位置1, 位置2)` … 2つの位置を足し合わせるよ。<br>
`pos(6, 0, 0)` … x方向に **6** ずれた位置を表すよ。

自分の位置から **6** ブロック横にずれた所が、壁のかたほうの角になるよ。
位置も足し算できるんだ。

```python
PlayerPosition: Position = None
from_position: Position = None
def on_chat():
    PlayerPosition = player.position()
    from_position = positions.add(PlayerPosition, pos(6, 0, 0))
player.on_chat("position", on_chat)
```

## ステップ 4
``||player:チャットコマンド||``コマンドの中で、変数**to_position**を作って、変数**PlayerPosition**に（**-6,13,0**）を加えた値と等しく設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`positions.add(PlayerPosition, pos(-6, 13, 0))` … 自分の位置から x方向に **-6**、
高さに **13** ずれた位置を計算するよ。

これが壁のもうかたほうの角だよ。
2つの角が決まると、その間を四角くうめられるようになるよ。

```python
PlayerPosition: Position = None
from_position: Position = None
to_position: Position = None
def on_chat():
    PlayerPosition = player.position()
    from_position = positions.add(PlayerPosition, pos(6, 0, 0))
    to_position = positions.add(PlayerPosition, pos(-6, 13, 0))
player.on_chat("position", on_chat)
```

## ステップ 5
別の``||player:チャットコマンド||``コマンドのコードを書いて、**"wall"**と名前をつけましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.on_chat("wall", on_chat)` … チャットで **wall** と打ったときに動くコードだよ。

位置を決めるコマンドと、壁を作るコマンドを分けておくよ。

```python
def on_chat():
    pass
player.on_chat("wall", on_chat)
```

## ステップ 6
**wall**の``||player:チャットコマンド||``コマンドの中で、``||blocks:fill and replace||``のコードを書いて、**from_position**変数から**to_position**変数まで**glass**に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.fill(ブロック, 位置1, 位置2, 置きかた)` … 2つの位置で囲んだ四角の中を、まとめてブロックでうめるよ。

**使うブロックと置きかたの名前**
- `GLASS` … ガラス
- `FillOperation.REPLACE` … もとのブロックを置きかえる

ステップ3・4で計算した2つの角を使うので、
12 × 13 の大きさのガラスの壁ができるよ。

```python
def on_chat():
    blocks.fill(GLASS, from_position, to_position, FillOperation.REPLACE)
player.on_chat("wall", on_chat)
```

## ステップ 7
``||blocks: on block broken||``を使って、**glass**ブロックが壊されたときに、**from_position**変数から**to_position**変数の範囲内で``||positions: pick random position||``に**diamond**ブロックを``||blocks:placed||``するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def block_broken_glass():` … 動かしたい中身をまとめた関数を作るよ。<br>
`blocks.on_block_broken(GLASS, block_broken_glass)` … ガラスが壊されたときにその関数を動かすよ。<br>
`randpos(位置1, 位置2)` … 2つの位置で囲んだ中から、ランダムに1つの位置を選ぶよ。

**使うブロックの名前**
- `DIAMOND_BLOCK` … ダイヤモンドブロック

ガラスを1つ壊すと、壁のどこかにダイヤモンドブロックが現れるよ。
「壊す」が「作る」を呼ぶ、つながるイベントになっているね。

```python
def block_broken_glass():
    blocks.place(DIAMOND_BLOCK, randpos(from_position, to_position))
blocks.on_block_broken(GLASS, block_broken_glass)
```

## ステップ 8
``||blocks: on block broken||``を使って、**diamond**ブロックが壊されたときに、**from_position**変数から**to_position**変数の範囲内で``||positions: random position||``に**orange wool**ブロックを``||blocks:placed||``するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.on_block_broken(DIAMOND_BLOCK, block_broken_diamond)` … ダイヤモンドブロックが
壊されたときに動くコードだよ。

**使うブロックの名前**
- `ORANGE_WOOL` … オレンジの羊毛

ガラス → ダイヤモンド → オレンジの羊毛、とイベントがつながっていくよ。
これがこの教材の題名「つながる壁」の意味だよ。

```python
def block_broken_diamond():
    blocks.place(ORANGE_WOOL, randpos(from_position, to_position))
blocks.on_block_broken(DIAMOND_BLOCK, block_broken_diamond)
```

## ステップ 9
**Play**ボタンを押してMinecraftに入り、すべてのイベントをテストします。**position**から始めて、次に**wall**を使います。**glassブロック**を壊して何が起こるかを見てみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **position** → **wall** の順に打ってみよう。

先に **position** で場所を決めないと、変数が空っぽのまま壁を作ろうとして失敗するよ。
壁ができたら、ガラスを壊して何が起きるか見てみよう。

```python
from_position: Position = None
to_position: Position = None
PlayerPosition: Position = None
def block_broken_glass():
    blocks.place(DIAMOND_BLOCK, randpos(from_position, to_position))
blocks.on_block_broken(GLASS, block_broken_glass)
def on_chat():
    blocks.fill(GLASS, from_position, to_position, FillOperation.REPLACE)
player.on_chat("wall", on_chat)
def on_chat2():
    PlayerPosition = player.position()
    from_position = positions.add(PlayerPosition, pos(6, 0, 0))
    to_position = positions.add(PlayerPosition, pos(-6, 13, 0))
player.on_chat("position", on_chat2)
def block_broken_diamond():
    blocks.place(ORANGE_WOOL, randpos(from_position, to_position))
blocks.on_block_broken(DIAMOND_BLOCK, block_broken_diamond)
```