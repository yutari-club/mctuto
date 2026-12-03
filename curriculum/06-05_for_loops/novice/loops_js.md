### @explicitHints true
# ループ: Javascript

## ステップ 1
``||player:○○が使(つか)われた時(とき)||`` イベントをコードで書いて、**骨**に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onItemInteracted(BONE, function () { })` … 持っているアイテムを使ったときに動くコードだよ。

**使うアイテムの名前**
- `BONE` … 骨

骨を持って右クリック（スマホなら長押し）すると動くよ。

```javascript
player.onItemInteracted(BONE, function () { 
 
}) 
```

## ステップ 2
``||player:○○が使(つか)われた時(とき)||`` イベントの中に、**6** 回繰り返す ``||loops:for||`` ループをコードで書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let index = 0; index < 6; index++) { }` … カッコの中のコードを **6** 回くり返すよ。

`index` は何回目かを数える変数だよ。**0** から始まって **5** までの6回だよ。
くり返す回数が決まっているときは `for` が便利だよ。

```javascript
player.onItemInteracted(BONE, function () { 
    for (let index = 0; index < 6; index++) { 
      
    } 
}) 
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

```javascript
player.onItemInteracted(BONE, function () {
    for (let index = 0; index < 6; index++) {
        mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0))
    }
})
```

## ステップ 4
**骨** ``||player:○○が使(つか)われた時(とき)||`` の中に、**4** 回繰り返す別の ``||loops:for||`` ループをコードで書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let index = 0; index < 4; index++) { }` … カッコの中のコードを **4** 回くり返すよ。

さっきの `for` ループの **後** に置くのがポイントだよ。
中に入れてしまうと、6 × 4 = 24回になってしまうんだ。

```javascript
player.onItemInteracted(BONE, function () { 
    for (let index = 0; index < 6; index++) { 
        mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0)) 
    } 
    for (let index = 0; index < 4; index++) { 
      
    } 
}) 
```

## ステップ 5
``||loops:for||`` ループの中で、**スケルトン ウマ**を(0,0,0)に出現させましょう。  

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(SKELETON_HORSE, pos(0, 0, 0))` … スケルトンウマを出すよ。

**使う動物の名前**
- `SKELETON_HORSE` … スケルトンウマ

これでゾンビウマが6匹、スケルトンウマが4匹出てくるよ。

```javascript
player.onItemInteracted(BONE, function () { 
    for (let index = 0; index < 6; index++) { 
        mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0)) 
    } 
    for (let index = 0; index < 4; index++) { 
        mobs.spawn(SKELETON_HORSE, pos(0, 0, 0)) 
    } 
}) 
```

## ステップ 6
**Play** ボタンを押して、Minecraftに入って全てのイベントをテストしてみましょう。

### ~ tutorialhint
**使い方**<br>
骨を手に持って、右クリック（長押し）してみよう。

ウマが10匹まとまって出てくるよ。
数を変えたいときは `for` ループの数字を書きかえてね。

```javascript
player.onItemInteracted(BONE, function () { 
    for (let index = 0; index < 6; index++) { 
        mobs.spawn(ZOMBIE_HORSE, pos(0, 0, 0)) 
    } 
    for (let index = 0; index < 4; index++) { 
        mobs.spawn(SKELETON_HORSE, pos(0, 0, 0)) 
    } 
}) 
```

