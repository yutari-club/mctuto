### @explicitHints true
# コウモリの洞窟: Python

## ステップ 1
``||player:チャットコマンド||``を追加し、**cave** という名前を付けます。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("cave", on_chat)` … チャットで **cave** と打ったときに動くコードだよ。

**cave** は「洞窟（どうくつ）」という意味だよ。

```python
def on_chat():
    pass
player.on_chat("cave", on_chat)
```

## ステップ 2

プレイヤーが **"Dig a cave"** と入力して ``||player:say||`` するようにコードを書いて、``||player:チャットコマンド||``にドラッグしましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.say("Dig a cave")` … チャットに文字を表示するよ。

文字は **"** （ダブルクォート）で囲むのを忘れないでね。

```python
def on_chat(): 
    player.say("Dig a cave") 
player.on_chat("cave", on_chat) 
```

## ステップ 3

時刻を **day** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`gameplay.time_set(gameplay.time(DAY))` … ワールドの時刻を変えるよ。

**使う時刻の名前**
- `DAY` … 昼
- `NOON` … 正午
- `SUNSET` … 日の入り
- `NIGHT` … 夜

まずは昼にして、洞窟をほるところが見やすいようにするよ。

```python
def on_chat(): 
    player.say("Dig a cave") 
    gameplay.time_set(gameplay.time(DAY)) 
player.on_chat("cave", on_chat) 
```

## ステップ 4

プレイヤーが **air** ブロックで ``||blocks:fill with||`` するようにコードを書きます。位置は **from = -1.0,-1** から **to = 1,2,1** です。**replace** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.fill(ブロック, 位置1, 位置2, 置きかた)` … 2つの位置で囲んだ四角の中を、まとめてブロックでうめるよ。

**使うブロックと置きかたの名前**
- `AIR` … 空気（置くと穴があく）
- `FillOperation.REPLACE` … もとのブロックを置きかえる

空気でうめると、ブロックが消えて洞窟になるよ。これがほる仕組みだよ。

```python
def on_chat(): 
    player.say("Dig a cave") 
    gameplay.time_set(gameplay.time(DAY)) 
    blocks.fill(AIR, pos(-1, 0, -1), pos(1, 2, 1), FillOperation.REPLACE) 
player.on_chat("cave", on_chat) 
```

## ステップ 5

fill ステップを **50** 回繰り返しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index in range(50):` … その下の字下げしたコードを **50** 回くり返すよ。

同じ場所を50回ほるのではなく、自分が歩きながら実行することで洞窟が長くなるよ。

```python
def on_chat():
    player.say("Dig a cave")
    gameplay.time_set(gameplay.time(DAY))
    for index in range(50):
        blocks.fill(AIR, pos(-1, 0, -1), pos(1, 2, 1), FillOperation.REPLACE)
player.on_chat("cave", on_chat)
```

## ステップ 6

``||variables:new variable||`` を設定して、**bat_cave** という名前を付けて、その変数を ``||player:player world position||`` に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`batcave: Position = None` … 位置を入れておく変数を作るよ。<br>
`batcave = player.position()` … いまの自分の位置を変数に覚えさせるよ。

あとでコウモリを出す場所に使うよ。
変数に位置を覚えさせておくと、移動したあとでも同じ場所を指せるんだ。

```python
        batcave: Position = None
def on_chat():
    player.say("Dig a cave")
    gameplay.time_set(gameplay.time(DAY))
    for index in range(50):
        blocks.fill(AIR, pos(-1, 0, -1), pos(1, 2, 1), FillOperation.REPLACE)
    batcave = player.position()
player.on_chat("cave", on_chat)
```

## ステップ 7

プレイヤーが "You have 10 seconds to go out before the bats arrive." と ``||player:say||`` するようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.say("...")` … チャットに文字を表示するよ。

逃げる時間があることを知らせるメッセージだよ。

```python
batcave = player.position()
    player.say("You have 10 seconds to get out before the bats arrive.")
player.on_chat("cave", on_chat)
```

## ステップ 8

コードを **10** 秒（10,000 ms）間 ``||loops: Pause||`` しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`loops.pause(10000)` … コードを止めて待つよ。数はミリ秒で指定するよ。

**1000** ミリ秒 = **1** 秒だから、**10000** は **10** 秒だよ。
この間に洞窟から出よう。

```python
player.say("You have 10 seconds to get out before the bats arrive.")
    loops.pause(10000)
player.on_chat("cave", on_chat)
```

## ステップ 9

一時停止の後、プレイヤーが **"Watch out for bats!"** と言うようにコードを書きます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.say("Watch out for bats!")` … チャットに文字を表示するよ。

10秒たってから表示されるよ。いよいよコウモリが来る合図だね。

```python
    loops.pause(10000)
    player.say("Watch out for bats!")
player.on_chat("cave", on_chat)
```

## ステップ 10

``||gameplay:time||`` を **dusk** に設定しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`gameplay.time_set(gameplay.time(DUSK))` … 時刻を夕暮れに変えるよ。

**使う時刻の名前**
- `DUSK` … 夕暮れ
- `NIGHT` … 夜

コウモリは暗いところが好きだから、暗くしてから出すよ。

```python
gameplay.timeSet(gameplay.time(DUSK))
```

## ステップ 11

**bat_cave** 変数の位置でbatを ``||mobs:Spawn||`` しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`mobs.spawn(BAT, batcave)` … 変数 **batcave** が覚えている位置にコウモリを出すよ。

**使う動物の名前**
- `BAT` … コウモリ

ステップ6で覚えさせた位置がここで役に立つよ。

```python
gameplay.time_set(gameplay.time(DUSK))
    mobs.spawn(BAT, batcave)
player.on_chat("cave", on_chat)
```

## ステップ 12

**bat** ``||mobs:spawn animal||`` を **200** 回繰り返しましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`for index2 in range(200):` … その下の字下げしたコードを **200** 回くり返すよ。

さっきの `index` と名前を変えているのは、別のループだと分かりやすくするためだよ。
コウモリが200匹出てくるよ。重くなったら数を小さくしてみてね。

```python
for index2 in range(200):
        mobs.spawn(BAT, batcave)
player.on_chat("cave", on_chat)
```

## ステップ 13

Minecraftに入って、チャットに **cave** と入力してすべてのコードが実行されるのを見てみましょう。

### ~ tutorialhint
**使い方**<br>
チャットで **cave** と打ってみよう。

洞窟をほる → 10秒待つ → 暗くなってコウモリが出る、の順に進むよ。
10秒のうちに洞窟から出るのを忘れないでね。

```python
batcave: Position = None 

def on_chat(): 

    player.say("Dig a cave") 

    gameplay.time_set(gameplay.time(DAY)) 

    for index in range(50): 

        blocks.fill(AIR, pos(-1, 0, -1), pos(1, 2, 1), FillOperation.REPLACE) 

    batcave = player.position() 

    player.say("You have 10 seconds to get out before the bats arrive.") 

    loops.pause(10000) 

    player.say("Watch out for bats!") 

    gameplay.time_set(gameplay.time(DUSK)) 

    for index2 in range(200): 

        mobs.spawn(BAT, batcave) 

player.on_chat("cave", on_chat) 
```