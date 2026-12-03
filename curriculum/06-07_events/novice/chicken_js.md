### @explicitHints true
# にわとりの雨: JavaScript


## ステップ 1
``||player:チャットコマンド||``コマンドを作って、**"chicken"**と名前をつけましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("chicken", function () { })` … チャットで **chicken** と打ったときに動くコードだよ。

これが「イベント」だよ。
決まったことが起きたときに自動で動くコードのことだよ。

```javascript
player.onChat("chicken", function (){ 
 
}) 
```

## ステップ 2

``||player:チャットコマンド||``コマンドの中で、プレイヤーの頭の上**10**ブロックの位置(0, **10**, 0)に、にわとりを出現させます。

**注意:** 位置の**~**文字は、座標がプレイヤーの位置からの相対座標であることを示します。

Minecraftに行って、**t**を押してチャットを開き、「chicken」と入力しましょう。上を見上げると、プレイヤーの**10**ブロック上から1匹のにわとりが空から落ちてくるのが見えます。

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(CHICKEN, pos(0, 10, 0))` … 指定した位置に動物を出すよ。

**使う動物の名前**
- `CHICKEN` … にわとり

`pos(0, 10, 0)` の **10** は **y**（高さ）だよ。
自分のいる場所から10ブロック上、つまり頭の上に出てくるよ。

```javascript
player.onChat("chicken", function () { 
    mobs.spawn(CHICKEN, pos(0, 10, 0)) 
}) 
```

## ステップ 3

出現コードを**100回**繰り返すために、出現コードの周りに``||loops: for loop||``を置きましょう。

Minecraftに行って、**t**を押してチャットを開き、**"chicken"**と入力しましょう。上を見上げると、プレイヤーの**10**ブロック上から100匹のにわとりが空から落ちてくるのが見えます。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let index = 0; index < 100; index++) { }` … カッコの中のコードを **100** 回くり返すよ。

出現のコードをループで囲むと、にわとりが100匹になるよ。
重くなったら数を小さくしてみてね。

```javascript
player.onChat("chicken", function () {
    for (let index = 0; index < 100; index++) {
        mobs.spawn(CHICKEN, pos(0, 10, 0))
    }
})
```

