### @explicitHints true
# イベントを楽しもう: Python

## ステップ 1
``||player: player||``が歩いたときに、**projectile fireworks rockets**が位置(0,**10**,0)に出現するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def travelled_walk():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_travelled(WALK, travelled_walk)` … 自分が歩いたときにその関数を動かすよ。<br>
`mobs.spawn(FIREWORKS_ROCKET, pos(0, 10, 0))` … 指定した位置に打ち上げ花火を出すよ。

**使う動きとアイテムの名前**
- `WALK` … 歩く
- `FLY` … 飛ぶ
- `SWIM` … 泳ぐ
- `FIREWORKS_ROCKET` … 打ち上げ花火

チャットで打つのではなく、歩くだけで動くイベントだよ。

```python
def travelled_walk():
    mobs.spawn(FIREWORKS_ROCKET, pos(0, 10, 0))
player.on_travelled(WALK, travelled_walk)
```

## ステップ 2
出現コードを**25回**実行するために、出現コードの周りに``||loops:for||``ループを追加しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index in range(25):` … その下の字下げしたコードを **25** 回くり返すよ。

花火が25個まとめて上がるよ。歩くたびに打ち上がるので派手になるよ。

```python
def travelled_walk():
    for index in range(25):
        mobs.spawn(FIREWORKS_ROCKET, pos(0, 10, 0))
player.on_travelled(WALK, travelled_walk)
```

## ステップ 3
**oak wood**``||blocks:block||``が壊されたときに、**chicken**が位置(0,**10**,0)に出現するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def block_broken_planks_oak():` … 動かしたい中身をまとめた関数を作るよ。<br>
`blocks.on_block_broken(PLANKS_OAK, block_broken_planks_oak)` … 決めたブロックが壊されたときにその関数を動かすよ。

**使うブロックの名前**
- `PLANKS_OAK` … オークの木の板

歩いたとき、ブロックを壊したとき … イベントにはいろいろな種類があるよ。

```python
def block_broken_planks_oak():
    mobs.spawn(CHICKEN, pos(0, 10, 0))
blocks.on_block_broken(PLANKS_OAK, block_broken_planks_oak)
```

## ステップ 4
出現コードの周りに``||loops:for||``ループを追加して、**25回**繰り返すようにしましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index2 in range(25):` … その下の字下げしたコードを **25** 回くり返すよ。

名前を `index2` にしているのは、別のループだと分かりやすくするためだよ。
オークの板を1つ壊すと、にわとりが25匹出てくるよ。

```python
def block_broken_planks_oak():
    for index2 in range(25):
        mobs.spawn(CHICKEN, pos(0, 10, 0))
blocks.on_block_broken(PLANKS_OAK, block_broken_planks_oak)
```

## ステップ 5
**golden apple**が``||player:||○○が使われた時``されたときに、**すべてのにわとり**に**levitation**を``||mobs:apply||``し、持続時間を**10**、高さを**5**ブロックに設定するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.on_item_interacted(GOLDEN_APPLE, ...)` … アイテムを使ったときに動くコードだよ。<br>
`mobs.entities_by_type(CHICKEN)` … ワールドにいる、にわとり全部をまとめて選ぶよ。<br>
`mobs.apply_effect(LEVITATION, 相手, 時間, 強さ)` … 選んだ相手に効果をつけるよ。

**使うアイテムと効果の名前**
- `GOLDEN_APPLE` … 金のリンゴ
- `LEVITATION` … 浮遊（ふゆう）

金のリンゴを使うと、にわとり全部が **10** 秒間ふわふわ浮き上がるよ。

```python
def item_interacted_golden_apple():
    mobs.apply_effect(LEVITATION, mobs.entities_by_type(CHICKEN), 10, 5)
player.on_item_interacted(GOLDEN_APPLE, item_interacted_golden_apple)
```

## ステップ 6
**Play**ボタンを押してMinecraftに入り、すべてのイベントをテストします。

### ~ tutorialhint
**使い方**<br>
3つのイベントを順番に試してみよう。

1. 歩く → 花火が上がる
2. オークの板を壊す → にわとりが出る
3. 金のリンゴを使う → にわとりが浮く

イベントはチャットで呼ばなくても、条件がそろえば自動で動くのがポイントだよ。

```python
def travelled_walk():
    for index in range(25):
        mobs.spawn(FIREWORKS_ROCKET, pos(0, 10, 0))
player.on_travelled(WALK, travelled_walk)
def block_broken_planks_oak():
    for index2 in range(25):
        mobs.spawn(CHICKEN, pos(0, 10, 0))
blocks.on_block_broken(PLANKS_OAK, block_broken_planks_oak)
def item_interacted_golden_apple():
    mobs.apply_effect(LEVITATION, mobs.entities_by_type(CHICKEN), 10, 5)
player.on_item_interacted(GOLDEN_APPLE, item_interacted_golden_apple)
```