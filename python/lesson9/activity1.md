### @explicitHints true
### @hideIteration true 
# アクティビティ 1 - ゲームコントロール  

```python
agent.move(FORWARD, 5)
pos(0, 0, 0)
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
コントローラーには2つの「ボタン」があるよ。**青**はエージェントを左に動かし、**赤**はエージェントを右に動かすよ。<br>
赤や青のブロックの上に立ったときにエージェントが正しい方向に動くコードを書いてみよう。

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

条件を**True**に設定した`||loops:もし〇〇ならくりかえす||`ループは継続的に繰り返すよ。 

```template
//下に関数を置き換えてね #
//下の関数についてのコメントに置き換える
//関数を宣言する
//If条件文とブロック条件テスト (LIGHT_BLUE_CONCRETE)
//エージェントを右に動かす
//Elif条件文とブロック条件テスト (RED_CONCRETE)
//エージェントを左に動かす
//下の行をあなたのコードに置き換えてね #
//Whileループと条件True
//関数を呼び出す
```
