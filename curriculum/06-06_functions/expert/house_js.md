### @explicitHints true
# 家の関数: JavaScript

## ステップ 1
``||functions:function||`` をコードで作って、**walls** と名前を付けましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`function walls () { }` … **walls** という名前の関数を作るよ。

関数は、よく使うコードにまとめて名前を付けたものだよ。
一度作れば `walls()` と書くだけで何度でも呼び出せるんだ。

```javascript
function walls () {
}
```

## ステップ 2
**walls** 関数の中で、エージェントに ``||agent:スロットに設定(せってい)させる||`` をコードで作って、**Acacia Wood Planks** を **64** 個、スロット **1** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setItem(PLANKS_ACACIA, 64, 1)` … スロット1にアカシアの木の板を **64** 個入れるよ。

**使うブロックの名前**
- `PLANKS_ACACIA` … アカシアの木の板
- `BRICKS_SLAB` … レンガのハーフブロック

```javascript
function walls () {
    agent.setItem(PLANKS_ACACIA, 64, 1)
}
```

## ステップ 3
**walls** 関数の中で、``||agent:移動(いどう)させる||`` **up by 1** を **3** 回繰り返す ``||loops:for||`` ループをコードで作りましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let index = 0; index < 3; index++) { }` … **3** 回くり返すよ。<br>
`agent.move(UP, 1)` … エージェントを上に **1** ブロック動かすよ。

これが壁の「高さ」のループだよ。3段ぶんの壁を作ることになるね。

**使う向きの名前**
- `FORWARD` … 前
- `BACK` … 後ろ
- `RIGHT` … 右へ平行移動
- `UP` … 上
- `DOWN` … 下
- `RIGHT_TURN` … 右に回転

```javascript
function walls () {
    agent.setItem(PLANKS_ACACIA, 64, 1)
    for (let index = 0; index < 3; index++) {
        agent.move(UP, 1)
    }
}
```

## ステップ 4
**4** 回繰り返す別の ``||loops:for||`` ループをコードし、最初の ``||loops:for||`` ループの中、最初の ``||agent:移動(いどう)させる||`` の下にドラッグします。2番目のループで、``||agent:agent turn right||`` をコードします。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let index = 0; index < 4; index++) { }` … **4** 回くり返すよ。<br>
`agent.turn(RIGHT_TURN)` … エージェントを右に回転させるよ。

これが壁の「4つの面」のループだよ。
1面作って右に曲がる、を4回くり返すと四角い部屋になるよ。

```javascript
function walls () {
    agent.setItem(PLANKS_ACACIA, 64, 1) 
    for (let index = 0; index < 3; index++) { 
        agent.move(UP, 1) 
        for (let index = 0; index < 4; index++) { 
            agent.turn(RIGHT_TURN) 
        } 
    } 
}) 
```

## ステップ 5
3番目の ``||loops:for||`` ループをコードし、2番目の ``||loops:for||`` ループの中の ``||agent: turn right||`` の上にドラッグして配置します。3番目の ``||loops:for||`` ループを **4** 回に設定します。最も内側の ``||loops:for||`` ループの中で、エージェントに ``||agent:置(お)きます||`` をコードし、**down** に設定します。エージェントの ``||agent:移動(いどう)させる||`` を追加し、**forward by 1** に設定して、最も内側の ``||loops:for||`` ループの中の ``||agent:置(お)きます||`` down の下にドラッグします。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.place(DOWN)` … 持っているブロックを下に置くよ。<br>
`agent.move(FORWARD, 1)` … 前に **1** ブロック動かすよ。

これが壁の「1面の長さ」のループだよ。
ループが3重（高さ → 面 → 長さ）になっているのがこの教材のポイントだよ。

```javascript
function walls () {
    agent.setItem(PLANKS_ACACIA, 64, 1) 
    for (let index = 0; index < 3; index++) { 
        agent.move(UP, 1) 
        for (let index = 0; index < 4; index++) { 
            for (let index = 0; index < 4; index++) { 
                agent.place(DOWN) 
                agent.move(FORWARD, 1) 
            } 
            agent.turn(RIGHT_TURN) 
        } 
    } 
}) 
```

## ステップ 6
新しい ``||functions:function||`` をコードし、**roof** と名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`function roof () { }` … **roof** という名前の関数を作るよ。

壁と屋根を別の関数に分けておくと、あとから片方だけ直せるよ。
これが関数を使う大きなよさだよ。

```javascript
function roof () {
	
}
```

## ステップ 7
エージェントに ``||agent:スロットに設定(せってい)させる||`` をコードし、**brick slab** に設定し、数を **64**、スロットを **1** に設定して、**roof** ``||functions:function||`` の中にドラッグします。また、エージェントに ``||agent:移動(いどう)させる||`` **up by 1** をコードします。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setItem(BRICKS_SLAB, 64, 1)` … スロット1にレンガのハーフブロックを **64** 個入れるよ。<br>
`agent.move(UP, 1)` … 上に **1** ブロック動かすよ。

**使うブロックの名前**
- `BRICKS_SLAB` … レンガのハーフブロック

壁のいちばん上に乗ってから屋根を作り始めるよ。

```javascript
function roof () {
    agent.setItem(BRICKS_SLAB, 64, 1) 
    agent.move(UP, 1) 
}) 
```

## ステップ 8
**roof** ``||functions:function||`` の中で、``||loops:for||`` ループをコードし、**4** 回に設定します。ループの中で、エージェントに ``||agent:移動(いどう)させる||`` **back by 4** をコードし、次にエージェントに ``||agent:移動(いどう)させる||`` **right by 1** をコードします。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(BACK, 4)` … 後ろに **4** ブロック動かすよ。<br>
`agent.move(RIGHT, 1)` … 右に **1** ブロック動かすよ。

屋根は「板を1列ずつ横にずらして並べる」作り方だよ。
これが列をずらすための動きだよ。

```javascript
function roof () {
    agent.setItem(BRICKS_SLAB, 64, 1) 
    agent.move(UP, 1) 
    for (let index = 0; index < 4; index++) { 
        agent.move(BACK, 4) 
        agent.move(RIGHT, 1) 
    } 
}) 
```

## ステップ 9
別の ``||loops:for||`` ループをコードし、**4** 回に設定します。このループの中で、``||agent:agent place down||`` を追加し、次に ``||agent:移動(いどう)させる||`` **forward by 1** を追加します。この ``||loops:for||`` ループを前のループの中、``||agent:移動(いどう)させる||`` **back by 4** の上に配置します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.place(DOWN)` … 持っているブロックを下に置くよ。<br>
`agent.move(FORWARD, 1)` … 前に **1** ブロック動かすよ。

1列ぶん屋根を並べるループだよ。
外のループで横にずれて、4列ぶんの屋根ができるよ。

```javascript
function roof () {
    agent.setItem(BRICKS_SLAB, 64, 1) 
    agent.move(UP, 1) 
    for (let index = 0; index < 4; index++) { 
        for (let index = 0; index < 4; index++) { 
            agent.place(DOWN) 
            agent.move(FORWARD, 1) 
        } 
        agent.move(BACK, 4) 
        agent.move(RIGHT, 1) 
    } 
}) 
```

## ステップ 10
``||player:チャットコマンド||``をコードし、**house** と名前を付けて、**walls** と **roof** の ``||functions:functions||`` の両方を呼び出すようにします。

### ~ tutorialhint
**コマンドの意味**<br>
`walls()` … 作った **walls** 関数を呼び出すよ。<br>
`roof()` … 作った **roof** 関数を呼び出すよ。

これが関数のいちばんのよさだよ。
長いコードを2行で呼べるので、何をしているか一目で分かるんだ。
呼ぶ順番も大事だよ。壁 → 屋根の順にしてね。

```javascript
player.onChat("house", function () {
    walls()
    roof()
})
```


## ステップ 11
Minecraftに入り、**house** 関数をテストしてみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **house** と打ってみよう。

壁と屋根が続けて作られるよ。
形がおかしいときは、`walls` と `roof` を1つずつ呼んでどちらが原因か調べてみよう。

```javascript
function walls () {
    agent.setItem(PLANKS_ACACIA, 64, 1)
    for (let index = 0; index < 3; index++) {
        agent.move(UP, 1)
        for (let index = 0; index < 4; index++) {
            for (let index = 0; index < 4; index++) {
                agent.place(DOWN)
                agent.move(FORWARD, 1)
            }
            agent.turn(RIGHT_TURN)
        }
    }
}
function roof () {
    agent.setItem(BRICKS_SLAB, 64, 1)
    agent.move(UP, 1)
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 4; index++) {
            agent.place(DOWN)
            agent.move(FORWARD, 1)
        }
        agent.move(BACK, 4)
        agent.move(RIGHT, 1)
    }
}
player.onChat("house", function () {
    walls()
    roof()
})
```