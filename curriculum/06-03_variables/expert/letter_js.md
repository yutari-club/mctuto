### @explicitHints true
# Letter Printing: Spy

## Step 1

Code an ``||player:チャットコマンド||`` command and name it **mix**, which contains a ``||variables:variable||`` called **starting_world_position** that is set to ``||player:player world position||``.

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("mix", function () { })` … チャットで **mix** と打ったときに動くコードだよ。<br>
`starting_world_position = player.position()` … いまの自分の位置を変数に覚えさせるよ。

文字を置き始める場所を覚えておくために使うよ。

```javascript
player.onChat("mix", function () {
    starting_world_position = player.position()
})
```

## Step 2

Add code to ``||blocks:print||`` a variable **word1** out of ``||blocks:grass||`` blocks at the position **(0,0,0)**, facing **West**.

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.print(文字, ブロック, 位置, 向き)` … 文字の形にブロックを並べるよ。

**使うブロックと向きの名前**
- `GRASS` … 草ブロック
- `WEST` … 西（x がマイナスの方向）

**word1** に入っている文字が、草ブロックの大きな文字になって出てくるよ。

```javascript
player.onChat("mix", function () {
    starting_world_position = player.position()
    blocks.print(
    word1,
    GRASS,
    pos(0, 0, 0),
    WEST
    )
})
```

## Step 3

Set the variable **starting_world_ position** to **(0,0,0)**. Set the variable **word1** to **"rail"**.
  
### ~ tutorialhint
**コマンドの意味**<br>
`let word1 = ""` … 文字を入れる変数を作るよ。`""` は「空っぽの文字」だよ。<br>
`word1 = "rail"` … 変数に **rail** という文字を入れるよ。

変数は、チャットコマンドの外（いちばん上）で作るのがルールだよ。
そうしないと、どのコマンドからも使えなくなってしまうんだ。

```javascript
Let starting_world_position: Position = null
let word1 = ""
word1 = "rail"
```

## Step 4

Create another ``||player:チャットコマンド||`` command and name it **mix2**. Create a new ``||player:チャットコマンド||`` **mix2** command.  Inside this command, ``||blocks:print||`` the variable **word1** out of **smooth sandstone** at position **(0,0,0)**, facing **West**. Also, ensure that the **starting_world_ position** variable is set to ``||player:player world position||``. 

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("mix2", function () { })` … チャットで **mix2** と打ったときに動くコードだよ。

**使うブロックの名前**
- `SMOOTH_SANDSTONE` … 滑らかな砂岩

同じ **word1** でも、ブロックを変えると見た目が変わるよ。

```javascript
player.onChat("mix2", function () {
    blocks.print(
    word1,
    SMOOTH_SANDSTONE,
    pos(0, 0, 0),
    WEST
    )
    starting_world_position = player.position()
})
```

## Step 5

Inside the ``||player:チャットコマンド||`` **mix2** command, ``||blocks:print||`` a new **word2** variable out of **purple wool** at position **0,0,0**, facing **West**. 

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.print(word2, PURPLE_WOOL, pos(0, 0, 0), WEST)` … **word2** の文字を紫の羊毛で並べるよ。

**使うブロックの名前**
- `PURPLE_WOOL` … 紫の羊毛

**word1** と同じ位置に置くので、重なって見えるよ。

```javascript
player.onChat("mix2", function () {
    blocks.print(
    word1,
    SMOOTH_SANDSTONE,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    word2,
    PURPLE_WOOL,
    pos(0, 0, 0),
    WEST
    )
      starting_world_position = player.position()
})
```

## Step 6

Outside of the ``||player:チャットコマンド||`` commands, set a new variable with the name **word2**.

### ~ tutorialhint
**コマンドの意味**<br>
`let word2 = ""` … 2つ目の文字を入れる変数を作るよ。<br>
`word2 = "road"` … 変数に **road** という文字を入れるよ。

これも変数なので、いちばん上でまとめて作るよ。

```javascript
let starting_world_position: Position = null
let word2 = ""
let word1 = ""
word1 = "rail"
word2 = "road"
```

## Step 7

Add ``||blocks:print|`` both **word1** and **word2** variables **lapiz lazuli** at position **(0,0,0)**, facing **West** to the **mix2** ``||player:チャットコマンド||`` command.

### ~ tutorialhint
**コマンドの意味**<br>
`"" + word1 + word2` … 2つの文字をつなげて1つにするよ。

**使うブロックの名前**
- `LAPIS_LAZULI_BLOCK` … ラピスラズリブロック

**rail** と **road** をつなげると **railroad** になるね。
文字をつなげることを「連結（れんけつ）」と言うよ。

```javascript
player.onChat("mix2", function () {
    blocks.print(
    word1,
    SMOOTH_SANDSTONE,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    word2,
    PURPLE_WOOL,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    "" + word1 + word2,
    LAPIS_LAZULI_BLOCK,
    pos(0, 0, 0),
    WEST
    )
    starting_world_position = player.position()
})
```

## Step 8

Get an ``||player:on player walk||`` and set it to **fly**. Create a new variable with the name **alphabet**, then assign it the text string “ABCDEFGHIJKLMNOPQ”. Drag this variable into the ``||player:on player fly||``.

### ~ tutorialhint
**コマンドの意味**<br>
`player.onTravelled(FLY, function () { })` … 自分が飛んだときに動くコードだよ。<br>
`alphabet = "ABCDEFGHIJKLMNOPQ"` … アルファベットの文字を変数に入れるよ。

**使う動きの名前**
- `FLY` … 飛ぶ
- `WALK` … 歩く
- `SWIM` … 泳ぐ

```javascript
player.onTravelled(FLY, function () {
    alphabet = "ABCDEFGHIJKLMNOPQ"
})
```

## Step 9

Add another ``||variables: variable||`` **RandomLetter**. Get a ``||math:pick random||`` and set the range from **0** to **12**. Then, insert the complete ``||math:pick random||`` into the **RandomLetter** variable. To print your letters, insert a ``||blocks:print||`` into the ``||player:on player fly||``  under the **RandomLetter** variable. Add a character from into the ``||blocks:print||`` and assign the **alphabet** and **RandomLetter** variables, respectively. Set the remaining parameters of the ``||blocks:print||`` to **pumpkin**, **(-5, 2, 0)**, and along the **West** direction (negative x).


### ~ tutorialhint
**コマンドの意味**<br>
`Math.randomRange(0, 12)` … **0** から **12** までの中からランダムに数を1つ選ぶよ。<br>
`alphabet.charAt(RandomLetter)` … 変数の文字の中から、指定した位置の1文字を取り出すよ。

**使うブロックの名前**
- `PUMPKIN` … カボチャ

位置は **0** から数えるよ。**0** なら **A**、**1** なら **B** だね。
ランダムな数を使うので、飛ぶたびにちがう文字が出てくるよ。

```javascript
player.onTravelled(FLY, function () {
    alphabet = "ABCDEFGHIJKLMNOPQ"
    RandomLetter = Math.randomRange(0, 12)
    blocks.print(
    alphabet.charAt(RandomLetter),
    PUMPKIN,
    pos(-5, 2, 0),
    WEST
    )
})
```

## Step 10

Set the **alphabet** and **RandomLetter** variables. For consistency, we set them in the same location we set all the other variables. Add another ``||variables: variable||``, set it to the **alphabet** variable and insert a text ``||text:""||`` string with the empty string **“”** assigned to it. Drag the  **alphabet** variable into the ``||loops: on start||`` directly beneath the **word2** variable. Add another ``||variables:variable||``, set it to the **RandomLetter** variable and set it to **0**. Drag **RandomLetter** into the ``||loops: on start||`` directly beneath the **alphabet** variable.

### ~ tutorialhint
**コマンドの意味**<br>
`let alphabet = ""` … 文字を入れる変数を作るよ。<br>
`let RandomLetter = 0` … 数を入れる変数を作るよ。

変数はすべていちばん上にまとめて作るよ。
どんな変数があるか一目で分かるので、あとから読みやすくなるんだ。

```javascript
let RandomLetter = 0
let alphabet = ""
let starting_world_position: Position = null
let word2 = ""
let word1 = ""
word1 = "rail"
word2 = "road"
```

## Step 11

Go into Minecraft and test all of your code.

### ~ tutorialhint
**使い方**<br>
チャットで **mix** → **mix2** と打って、そのあと空を飛んでみよう。

文字が出てこないときは、変数がいちばん上で作られているかを確認してね。

```javascript
player.onChat("mix", function () {
    starting_world_position = player.position()
    blocks.print(
    word1,
    GRASS,
    pos(0, 0, 0),
    WEST
    )
})
player.onChat("mix2", function () {
    blocks.print(
    word1,
    SMOOTH_SANDSTONE,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    word2,
    PURPLE_WOOL,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    "" + word1 + word2,
    LAPIS_LAZULI_BLOCK,
    pos(0, 0, 0),
    WEST
    )
    starting_world_position = player.position()
})
player.onTravelled(FLY, function () {
    alphabet = "ABCDEFGHIJKLMNOPQ"
    RandomLetter = Math.randomRange(0, 12)
    blocks.print(
    alphabet.charAt(RandomLetter),
    PUMPKIN,
    pos(-5, 2, 0),
    WEST
    )
})
let RandomLetter = 0
let alphabet = ""
let starting_world_position: Position = null
let word2 = ""
let word1 = ""
word1 = "rail"
word2 = "road"
```

