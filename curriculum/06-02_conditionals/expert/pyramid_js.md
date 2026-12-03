### @explicitHints true
# エージェントのピラミッド: Javascript


## ステップ 1
``||player:チャットコマンド||`` を作って、**"pyramid"** という名前を付けて、2番目の引数を **function (size)** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("pyramid", function (size) { })` … チャットで **pyramid 10** のように数を付けて打つと、その数が **size** に入るよ。

このように受け取る値を「引数（ひきすう）」と言うよ。
引数があると、1つのコマンドでいろいろな大きさのピラミッドが作れるよ。

```javascript
player.onChat("pyramid", function (size){ 
 
}) 
```

## ステップ 2

**size** が 0 より大きいかどうかを評価する ``||logic:もし||`` 文を追加します。

### ~ tutorialhint
**コマンドの意味**<br>
`if (size > 0) { }` … **size** が **0** より大きいときだけ、カッコの中のコードを動かすよ。

**0** 以下になったら止まるようにしておくのが大事だよ。あとでこのコマンドが自分を呼び出すからだよ。

```javascript
player.onChat("pyramid", function (size)){ 
    let size = 0 
    if (size > 0) { 
      
    } 
```

## ステップ 3

``||logic:もし||`` 文の中で、エージェントが **sandstone** の ``||agent:スロットに設定(せってい)させる||`` を **size** 変数に **size** を掛けた値にするようにコードを書きましょう スロット1に。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setItem(ブロック, 数, スロット)` … エージェントの持ち物スロットに、ブロックを指定した数だけ入れるよ。

**使うブロックの名前**
- `SANDSTONE` … 砂岩

`size * size` は **size** を2回かけた数だよ。**size** が **4** なら **16** 個だね。
1段分の床をうめるのに必要な数になるよ。

```javascript
player.onChat("pyramid", function (size){ 
    let size = 0 
    if (size > 0) { 
        agent.setItem(SANDSTONE, size * size, 1) 
    } 
}) 
```

## ステップ 4

エージェントが 1 スロットを ``||agent:set the active slot||`` するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setSlot(1)` … エージェントが使うスロットを **1** 番にするよ。

どのスロットのブロックを置くかを決めるコマンドだよ。
ステップ3で砂岩を入れたスロットと同じ番号にしてね。

```javascript
        agent.setItem(SANDSTONE, size * size, 1) 
        agent.setSlot(1) 
    } 
})
```

## ステップ 5

次に、エージェントの ``||agent:place on move||`` を **true** に設定します。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setAssist(PLACE_ON_MOVE, true)` … エージェントが動くときに、通ったあとへ自動でブロックを置くようにするよ。

これを使うと、1歩ずつ置くコードを書かなくても床が作れるよ。

```javascript
        agent.setSlot(1) 
        agent.setAssist(PLACE_ON_MOVE, true) 
    } 
}) 
```

## ステップ 6

変数 **i** を 0 から 4 引く 1 までとする ``||loops:for||`` ループを追加します。

### ~ tutorialhint
**コマンドの意味**<br>
`for (let i = 0; i <= 回数; i++) { }` … カッコの中のコードを、**i** を **0** から1ずつ増やしながらくり返すよ。

`i <= 4 - 1` なら **i** は **0, 1, 2, 3** の4回くり返すよ。
四角形を作るには4回まわる必要があるね。

```javascript
    agent.setAssist(PLACE_ON_MOVE, true) 
        for (let i = 0; i <= 0 - 0; i++) { 
          
        } 
    } 
```

## ステップ 7

エージェントが **size** 変数の値で ``||agent:move forward||`` するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(FORWARD, size)` … エージェントを前に **size** ブロック動かすよ。

**使う向きの名前**
- `FORWARD` … 前
- `UP` … 上

動くだけでブロックが置かれるのは、ステップ5の設定のおかげだよ。

```javascript
        for (let i = 0; i <= 0 - 0; i++) { 
            agent.move(FORWARD, size) 
        } 
```

## ステップ 8

エージェントが ``||agent:turn left||`` するようにコードを書き、``||loops:for||`` ループを終了しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.turn(LEFT_TURN)` … エージェントを左に回転させるよ。

「前に進む → 左に回る」を4回くり返すと、四角形が1周できるよ。

```javascript
for (let i = 0; i <= 0 - 0; i++) { 
            agent.move(FORWARD, size) 
            agent.turn(LEFT_TURN) 
        } 
```

## ステップ 9

``||loops:for||`` ループの後、ただし ``||logic:もし||`` 文の中で、エージェントが **move up by 1** するようにコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.move(UP, 1)` … エージェントを上に1ブロック動かすよ。

1段できたら上にのぼって、次の段を作る準備をするよ。

```javascript
   } 
        agent.move(UP, 1) 
    } 
```

## ステップ 10

エージェントの ``||agent:place on move||`` を **false** にコードを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`agent.setAssist(PLACE_ON_MOVE, false)` … 動いたときの自動ブロック置きをやめるよ。

次の段を作るまでの移動で、よけいなブロックを置かないようにするよ。

```javascript
  agent.move(UP, 1) 
        agent.setAssist(PLACE_ON_MOVE, false)
```

## ステップ 11

**pyramid** チャットに **size** 変数の値から 2 を引いた値を結合する ``||player:run chat||`` コマンドを置きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.runChatCommand("pyramid" + (size - 2))` … チャットコマンドをコードの中から実行するよ。

自分で自分を呼び出すことを「再帰（さいき）」と言うよ。
**size** を2ずつ減らしながら呼ぶので、だんだん小さい四角になってピラミッドの形になるよ。

```javascript
        agent.setAssist(PLACE_ON_MOVE, false) 
        player.runChatCommand("pyramid" + (size - 2)) 
    } 
}) 
```

## ステップ 12

Minecraftに入り、**t** を押して**pyramid** と入力してチャットコマンドをテストしてみましょう。


### ~ tutorialhint
**使い方**<br>
チャットで **pyramid 10** のように数を付けて打ってみよう。

数を変えるとピラミッドの大きさが変わるよ。
大きい数にすると砂岩がたくさん必要になるので、足りているか確認してね。

```javascript
player.onChat("pyramid", function (size) { 
    if (size > 0) { 
        agent.setItem(SANDSTONE, size * size, 1) 
        agent.setSlot(1) 
        agent.setAssist(PLACE_ON_MOVE, true) 
        for (let i = 0; i <= 0 - 0; i++) { 
            agent.move(FORWARD, size) 
            agent.turn(LEFT_TURN) 
        } 
        agent.move(UP, 1) 
        agent.setAssist(PLACE_ON_MOVE, false) 
        player.runChatCommand("pyramid" + (size - 2)) 
    } 
}) 
```