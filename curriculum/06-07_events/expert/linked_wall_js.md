### @explicitHints true
# つながる壁: JavaScript

## ステップ 1

``||player:チャットコマンド||``コマンドのコードを書いて、**"position"**と名前をつけましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("position", function () { })` … チャットで **position** と打ったときに動くコードだよ。

**position** は「位置」という意味だよ。
まず壁を作る場所を決めるコマンドから作るよ。

```javascript
player.onChat("position", function () {
    
})
```

## ステップ 2
変数**PlayerPosition**を作って、``||positions: world||``位置に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`let PlayerPosition: Position = null` … 位置を入れておく変数を作るよ。<br>
`PlayerPosition = player.position()` … いまの自分の位置を変数に覚えさせるよ。

変数はチャットコマンドの外（いちばん上）で作るのがルールだよ。
そうしないと、ほかのコマンドから使えなくなってしまうんだ。

```javascript
let PlayerPosition: Position = null 
player.onChat("position", function () { 
    PlayerPosition = player.position() 
}) 
```

## ステップ 3
``||player:チャットコマンド||``コマンドの中で、変数**from_position**を作って、**PlayerPosition**に(6,0,0)を加えた値と等しく設定しましょう。
	
### ~ tutorialhint
**コマンドの意味**<br>
`positions.add(位置1, 位置2)` … 2つの位置を足し合わせるよ。<br>
`pos(6, 0, 0)` … x方向に **6** ずれた位置を表すよ。

自分の位置から **6** ブロック横にずれた所が、壁のかたほうの角になるよ。
位置も足し算できるんだ。

```javascript
let PlayerPosition: Position = null 
let from_position: Position = null 
player.onChat("position", function () { 
    PlayerPosition = player.position() 
    from_position = positions.add( 
    player.position(), 
    pos(6, 0, 0) 
    ) 
}) 
```

## ステップ 4
``||player:チャットコマンド||``コマンドの中で、変数**to_position**を作って、変数**PlayerPosition**に(-6,13,0)を加えた値と等しく設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`positions.add(PlayerPosition, pos(-6, 13, 0))` … 自分の位置から x方向に **-6**、
高さに **13** ずれた位置を計算するよ。

これが壁のもうかたほうの角だよ。
2つの角が決まると、その間を四角くうめられるようになるよ。

```javascript
let PlayerPosition: Position = null
let from_position: Position = null
let to_position: Position = null
player.onChat("position", function () {
    PlayerPosition = player.position()
    from_position = positions.add(
    PlayerPosition,
    pos(6, 0, 0)
    )
    to_position = positions.add(
    PlayerPosition,
    pos(-6, 13, 0)
    )
})
```

## ステップ 5
別の``||player:チャットコマンド||``コマンドのコードを書いて、**"wall"**と名前をつけましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("wall", function () { })` … チャットで **wall** と打ったときに動くコードだよ。

位置を決めるコマンドと、壁を作るコマンドを分けておくよ。

```javascript
player.onChat("wall", function () { 
 
}) 
```

## ステップ 6
**wall**の``||player:チャットコマンド||``コマンドの中で、``||blocks:fill and replace||``のコードを書いて、**from_position**変数から**to_position**変数まで**glass**に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.fill(ブロック, 位置1, 位置2, 置きかた)` … 2つの位置で囲んだ四角の中を、まとめてブロックでうめるよ。

**使うブロックと置きかたの名前**
- `GLASS` … ガラス
- `FillOperation.Replace` … もとのブロックを置きかえる

ステップ3・4で計算した2つの角を使うので、
12 × 13 の大きさのガラスの壁ができるよ。

```javascript
player.onChat("wall", function () {
    blocks.fill(
    GLASS,
    from_position,
    to_position,
    FillOperation.Replace
    )
})
```

## ステップ 7
``||blocks: on block broken||``を使って、**glass**ブロックが壊されたときに、**from_position**変数から**to_position**変数の範囲内で``||positions: random position||``に**diamond**ブロックを``||blocks:place||``するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.onBlockBroken(GLASS, function () { })` … ガラスが壊されたときに動くコードだよ。<br>
`randpos(位置1, 位置2)` … 2つの位置で囲んだ中から、ランダムに1つの位置を選ぶよ。

**使うブロックの名前**
- `DIAMOND_BLOCK` … ダイヤモンドブロック

ガラスを1つ壊すと、壁のどこかにダイヤモンドブロックが現れるよ。
「壊す」が「作る」を呼ぶ、つながるイベントになっているね。

```javascript
blocks.onBlockBroken(GLASS, function () {
    blocks.place(DIAMOND_BLOCK, randpos(
    from_position,
    to_position
    ))
})
```

## ステップ 8
``||blocks: on block broken||``を使って、**diamond**ブロックが壊されたときに、**from_position**変数から**to_position**変数の範囲内で``||positions: random position||``に**orange wool**ブロックを``||blocks:place||``するイベントのコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.onBlockBroken(DIAMOND_BLOCK, function () { })` … ダイヤモンドブロックが壊されたときに動くコードだよ。

**使うブロックの名前**
- `ORANGE_WOOL` … オレンジの羊毛

ガラス → ダイヤモンド → オレンジの羊毛、とイベントがつながっていくよ。
これがこの教材の題名「つながる壁」の意味だよ。

```javascript
blocks.onBlockBroken(DIAMOND_BLOCK, function () {
    blocks.place(ORANGE_WOOL, randpos(
    from_position,
    to_position
    ))
})
```

## ステップ 9
**Play**ボタンを押してMinecraftに入り、すべてのイベントをテストします。**position**から始めて、次に**wall**を使います。**glassブロック**を壊して何が起こるかを見てみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **position** → **wall** の順に打ってみよう。

先に **position** で場所を決めないと、変数が空っぽのまま壁を作ろうとして失敗するよ。
壁ができたら、ガラスを壊して何が起きるか見てみよう。

```javascript
let from_position: Position = null 
let to_position: Position = null 
let PlayerPosition: Position = null 
blocks.onBlockBroken(GLASS, function () { 
    blocks.place(DIAMOND_BLOCK, randpos( 
    from_position, 
    to_position 
    )) 
}) 
player.onChat("wall", function () { 
    blocks.fill( 
    GLASS, 
    from_position, 
    to_position, 
    FillOperation.Replace 
    ) 
}) 
player.onChat("position", function () { 
    PlayerPosition = player.position() 
    from_position = positions.add( 
    PlayerPosition, 
    pos(6, 0, 0) 
    ) 
    to_position = positions.add( 
    PlayerPosition, 
    pos(-6, 13, 0) 
    ) 
}) 
blocks.onBlockBroken(DIAMOND_BLOCK, function () { 
    blocks.place(ORANGE_WOOL, randpos( 
    from_position, 
    to_position 
    )) 
}) 
```