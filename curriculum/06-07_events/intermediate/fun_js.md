### @explicitHints true
# イベントを楽しもう: JavaScript

## ステップ 1
``||player:player||``が歩いたときに、**projectile fireworks rockets**が位置(0,**10**,0)に出現するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onTravelled(WALK, function () { })` … 自分が歩いたときに動くコードだよ。<br>
`mobs.spawn(FIREWORKS_ROCKET, pos(0, 10, 0))` … 指定した位置に打ち上げ花火を出すよ。

**使う動きとアイテムの名前**
- `WALK` … 歩く
- `FLY` … 飛ぶ
- `SWIM` … 泳ぐ
- `FIREWORKS_ROCKET` … 打ち上げ花火

チャットで打つのではなく、歩くだけで動くイベントだよ。

```javascript
player.onTravelled(WALK, function () {
    mobs.spawn(FIREWORKS_ROCKET, pos(0, 10, 0))
})
```

## ステップ 2
出現コードを**25回**実行するために、出現コードの周りに``||loops:for||``ループを追加しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let index = 0; index < 25; index++) { }` … カッコの中のコードを **25** 回くり返すよ。

花火が25個まとめて上がるよ。歩くたびに打ち上がるので派手になるよ。

```javascript
player.onTravelled(WALK, function () {
    for (let index = 0; index < 25; index++) {
        mobs.spawn(FIREWORKS_ROCKET, pos(0, 10, 0))
    }
})
```

## ステップ 3
**oak wood**が``||blocks:onBlockBroken||``されたときに、**chicken**が位置(0,10,0)に出現するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.onBlockBroken(PLANKS_OAK, function () { })` … 決めたブロックが壊されたときに動くコードだよ。

**使うブロックの名前**
- `PLANKS_OAK` … オークの木の板

歩いたとき、ブロックを壊したとき … イベントにはいろいろな種類があるよ。

```javascript
blocks.onBlockBroken(PLANKS_OAK, function () {
    mobs.spawn(CHICKEN, pos(0, 10, 0))
})
```

## ステップ 4
出現コードの周りに``||loops:for||``ループを追加して、**25回**繰り返すようにしましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let index = 0; index < 25; index++) { }` … カッコの中のコードを **25** 回くり返すよ。

オークの板を1つ壊すと、にわとりが25匹出てくるよ。

```javascript
blocks.onBlockBroken(PLANKS_OAK, function () {
    for (let index = 0; index < 25; index++) {
        mobs.spawn(CHICKEN, pos(0, 10, 0))
    }
})
```

## ステップ 5
**golden apple**が``||player:||○○が使われた時``されたときに、**すべてのにわとり**に**levitation**を``||mobs:apply||``し、持続時間を**10**、高さを**5**ブロックに設定するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onItemInteracted(GOLDEN_APPLE, function () { })` … 持っているアイテムを使ったときに動くコードだよ。<br>
`mobs.entitiesByType(CHICKEN)` … ワールドにいる、にわとり全部をまとめて選ぶよ。<br>
`mobs.applyEffect(LEVITATION, 相手, 時間, 強さ)` … 選んだ相手に効果をつけるよ。

**使うアイテムと効果の名前**
- `GOLDEN_APPLE` … 金のリンゴ
- `LEVITATION` … 浮遊（ふゆう）

金のリンゴを使うと、にわとり全部が **10** 秒間ふわふわ浮き上がるよ。

```javascript
player.onItemInteracted(GOLDEN_APPLE, function () {
    mobs.applyEffect(LEVITATION, mobs.entitiesByType(CHICKEN), 10, 5)
})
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

```javascript
player.onTravelled(WALK, function () {
    for (let index = 0; index < 25; index++) {
        mobs.spawn(FIREWORKS_ROCKET, pos(0, 10, 0))
    }
})

blocks.onBlockBroken(PLANKS_OAK, function () {
    for (let index = 0; index < 25; index++) {
        mobs.spawn(CHICKEN, pos(0, 10, 0))
    }
})
player.onItemInteracted(GOLDEN_APPLE, function () {
    mobs.applyEffect(LEVITATION, mobs.entitiesByType(CHICKEN), 10, 5)
})
```