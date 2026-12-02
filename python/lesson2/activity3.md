### @explicitHints true
### @hideIteration true 
# アクティビティ 3 - 一歩ずつ作ってみよう

```python
blocks.place(GRASS, pos(0, 0, 0))
blocks.block_with_data(GRASS, 0)
```

## ステップ 1
**レンガブロック**で階段全体を作るコードを書いてみよう。3つの`||blocks: place block at position||`コマンドすべてで、**2番目**のパラメーターの**2番目**と**3番目**の座標を変更する必要があるよ。`||blocks: block with data||`コマンドのデータ値も更新してね。覚えておこう、それぞれのデータ値は階段の向きと同じだよ。

### ~ tutorialhint 
**コマンドの意味**<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。<br>
`blocks.block_with_data(ブロック, データ値)` … 向きを決めたブロックを作るよ。

```python
blocks.place(blocks.block_with_data(BRICK_STAIRS, 0), pos(0, 0, 0))
```

**使うブロックの名前**
- `BRICK_STAIRS` … レンガの階段

壁を見て、東、西、北、南の方向を確認してね。<br>
データ値について：
- 0 = 西
- 1 = 東
- 2 = 北
- 3 = 南
