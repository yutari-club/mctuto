### @explicitHints true

# アクティビティ 2 - 岩を壊そう

```python
agent.destroy(FORWARD)
agent.place(RIGHT)
agent.collect_all()
agent.move(FORWARD, 5)
agent.till(BACK)
for i in range(4):
      pass
if agent.inspect(AgentInspection.BLOCK, FORWARD) == GRASS:
    pass
else: 
    pass
```

## ステップ 1
**パート 1:** エージェントが前進しながら、進路にある**石**ブロックを壊して集めるコードを書いてみよう。
### ~ tutorialhint
エージェント検査条件コマンドの構造：
```python
agent.inspect(AgentInspection.BLOCK, DIRECTION) == BLOCK_TYPE
```

**コマンドの意味**<br>
`agent.inspect(AgentInspection.BLOCK, 方向)` … 指定した方向にあるブロックの種類を調べるよ。<br>
`agent.destroy(方向)` … 指定した方向のブロックを壊すよ。<br>
`agent.collect_all()` … エージェントのまわりにあるアイテムを全部拾うよ。<br>
`def 名前():` … 関数を作るよ。`名前()` で呼び出せるよ。

**使****う名前**
- `STONE` … 石
- `FORWARD` … 前

## ステップ 2
**パート 2:** コードに追加して、エージェントが**草**ブロックを耕して苗を植えるようにしよう。
### ~ tutorialhint
エージェント検査条件コマンドの構造：
```python
agent.inspect(AgentInspection.BLOCK, DIRECTION) == BLOCK_TYPE
```

**コマンドの意味**<br>
`elif 条件:` … 前の `if` の条件が `False` のときに、次の条件を調べるよ。<br>
`agent.till(方向)` … 指定した方向の地面を耕すよ。<br>
`agent.place(方向)` … エージェントが持っているものを、指定した方向に置くよ。

**使****う名前**
- `GRASS` … 草ブロック
- `BACK` … 後ろ

```template
//下に関数を置いてね #
//下の関数についてのコメントに置き換える                  |パート 1
//関数1を宣言する                                         |パート 1
//エージェントに前のブロックを破壊させる                   |パート 1
    agent.move(FORWARD, 1)
//下の関数についてのコメントに置き換える                          |パート 2
//関数2を宣言する                                                 |パート 2
//エージェントを前に動かす                                        |パート 2
//エージェントに後ろを耕させる                                           |パート 2
//エージェントに後ろに置かせる                                          |パート 2
//下の行をあなたのコードに置き換えてね #
//Forループを12に設定                                         |パート 1
//If else条件文とエージェント検査条件(STONE用) |パート 1
//岩を取り除く関数を呼び出す                           |パート 1
//Elif条件文とエージェント検査条件(GRASS用)            |パート 2
//木を植える関数を呼び出す                                   |パート 2
//If else条件文のElse部分                           |パート 1
//エージェントを前に動かす                                |パート 1
```
