### @explicitHints true
# エージェントインベーダー  

```python
pos(0, 0, 0)
mobs.spawn(FIREWORKS_ROCKET, agent.get_position())
blocks.place()
blocks.test_for_block(GRASS, pos(0, 0, 0))
positions.add(pos(0, 0, 0), pos(0, 0, 0))
pos(0, 0, 0)
loops.pause(100)
agent.move(FORWARD, 5)
agent.get_position()
gameplay.title(mobs.target(NEAREST_PLAYER), "Congratulations!", "You won!")
mobs.target(NEAREST_PLAYER)
player.say("HI")
if True: 
    pass
else: 
    pass
elif:
    pass
while True:
    pass
```

## ステップ 1
**アクティビティ 1 - ゲームコントロール:**<br>
コントローラーには**2つ**の「ボタン」があるよ。青いボタンはエージェントを左に動かし、赤いボタンはエージェントを右に動かすよ。<br>
赤または青のブロックの上に立ったときに、エージェントが正しい方向に動くようなコードを書いてみよう。<br>
下の`||blocks: test for block||`コマンドを使って、ブロックが特定の位置にあるかどうかを確認してね：
```python
blocks.test_for_block(BLOCK_NAME, pos(0, 0, 0))
```

### ~ tutorialhint
**コマンドの意味**<br>
`blocks.test_for_block(ブロック, 位置)` … 指定した位置に、そのブロックがあるかを調べるよ。あれば `True` になるよ。<br>
`pos(x, y, z)` … 自分が立っている場所からの位置だよ。2番目の数字をマイナスにすると下になるよ。<br>
`def 名前():` … 関数を作るよ。`名前()` で呼び出せるよ。<br>
`if` ～ `elif` … 1つ目の条件が `False` のとき、次の条件を調べるよ。<br>
`while True:` … その下の字下げしたコードをずっとくり返すよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。

**使****う名前**
- `LIGHT_BLUE_CONCRETE` … 空色のコンクリート
- `RED_CONCRETE` … 赤色のコンクリート
- `LEFT` … 左
- `RIGHT` … 右

条件を**True**に設定した`||loops:もし〇〇ならくりかえす||`ループは、ずっと繰り返し続けるよ。<br>
コーディングウィンドウにあらかじめ書かれているコードは削除**しないで**ね。

## ステップ 2
**アクティビティ 2 - 発射システム -**<br>
**パート 1:** エージェントが上にある金ブロックを撃つための関数を書いてみよう。<br>
撃つためには、`||mobs: mob spawn||`コマンドで**FIREWORKS_ROCKET**を使おう。<br>
撃たれた金ブロックは、消えるように**AIR**ブロックに置き換える必要があるよ。<br>
エージェントの位置を取得するには`||agent: agent position||`コマンドを使おう。<br>
**AIR**ブロックの位置を取得するには、`||agent: agent position||`コマンドを含む位置の追加コマンドを使おう。<br>
2つのコマンドを組み合わせると次のようになるよ：
```python
positions.add(agent.get_position(), pos(0, 0, 0))
```
### ~ tutorialhint
**コマンドの意味**<br>
`agent.get_position()` … エージェントが今いる位置だよ。<br>
`positions.add(位置1, 位置2)` … 2つの位置をたし算するよ。`pos(0, 2, 0)` をたすと、エージェントの2つ上になるよ。<br>
`mobs.spawn(もの, 位置)` … 指定した位置に、ものを出すよ。<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。<br>
`loops.pause(100)` … 指定した時間だけ待つよ（1000で1秒）。

**使****う名前**
- `FIREWORKS_ROCKET` … ロケット花火
- `AIR` … 空気（ブロックを消すときに使うよ）
- `GOLD_BLOCK` … 金ブロック

## ステップ 3
**パート 2:** 追加の`||logic: elif||`条件文を使って、エージェントが2列目の金ブロックを撃てるようにコードを追加してみよう。 
### ~ tutorialhint
**コマンドの意味**<br>
`elif 条件:` … 前の `if` の条件が `False` のときに、次の条件を調べるよ。<br>
2列目の金ブロックは、エージェントの3つ上にあるよ。

## ステップ 4
**アクティビティ 3 - スコアシステム:**<br>
コードには`||variables:score||`という名前の変数が用意されているよ。<br>
エージェントが金ブロックを撃つたびに、この変数に**1**を追加してみよう。<br>
whileループの条件を編集して、`||variables:score||`が**15**以下のときだけループするようにしよう。<br>
`||gameplay:show title||`コマンドを使って、ゲームの最初と最後に2つのスプラッシュ画面を追加してね。<br>
次のコマンドを使って、`||variable:score||`変数をグローバル変数として宣言しよう：
```
global score
```

### ~ tutorialhint
**コマンドの意味**<br>
`score += 1` … 変数 `score` の値を1増やすよ。<br>
`global score` … 関数の中から、外の変数 `score` を変えられるようにするよ。関数の最初に書くよ。<br>
`while 条件:` … 条件が `True` の間、その下の字下げしたコードをくり返すよ。<br>
`gameplay.title(mobs.target(NEAREST_PLAYER), "タイトル", "サブタイトル")` … 一番近いプレイヤーの画面に、大きな文字を表示するよ。<br>
`mobs.spawn(LIGHTNING_BOLT, agent.get_position())` … エージェントの位置に雷を落とすよ。

**使****う名前**
- `NEAREST_PLAYER` … 一番近いプレイヤー（@p）
- `LIGHTNING_BOLT` … ライトニング ボルト（雷）

**<=** は **以下（より小さいか等しい）** を意味するよ。


```template
//下の関数に置き換えてね #
//関数2を宣言                                                          |Act. 2 パート 1
//score変数をグローバルとして宣言                                                           |Act. 3
//If条件文、ブロック条件テスト、エージェント位置 + 2                     |Act. 2 パート 1
//エージェントの位置で花火ロケットを発射                                    |Act. 2 パート 1
//100ms一時停止                                                             |Act. 2 パート 1
//エージェント位置 + 2にAIRブロックを配置                                            |Act. 2 パート 1
//変数scoreに1を追加                                                                |Act. 3
//Elif条件文、ブロック条件テスト、エージェント位置 + 3                   |Act. 2 パート 2
//エージェントの位置で花火ロケットを発射                                    |Act. 2 パート 2
//100ms一時停止                                                             |Act. 2 パート 2
//エージェント位置 + 3にAIRブロックを配置                                            |Act. 2 パート 2
//変数scoreに1を追加                                                                |Act. 3
//下の関数についてのコメントに置き換えてね                           |Act. 1
//関数を宣言                                                    |Act. 1
//If条件文とブロック条件テスト (LIGHT_BLUE_CONCRETE)  |Act. 1
//エージェントを右に動かす                                           |Act. 1
//Elif条件文とブロック条件テスト (RED_CONCRETE)       |Act. 1
//エージェントを左に動かす                                            |Act. 1
//下の行をあなたのコードに置き換えてね #
score = 0
//gameplay titleコマンドを使って開始スプラッシュ画面を追加                                 |Act. 3
//whileループをscoreが15以下のときだけループするように変更                                         |Act. 3
//条件をTrueにしたWhileループ                                   |Act. 1
//関数を呼び出す                                                       |Act. 1
//関数2を呼び出す                                                             |Act. 2 パート 1
//gameplay titleコマンドを使って終了スプラッシュ画面を追加                                   |Act. 3
//エージェントの位置に雷を発射                                                      |Act. 3
if (score > 15) {
    player.execute("scoreboard players set @p score 15")
}
```
