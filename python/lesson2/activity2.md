### @explicitHints true
### @hideIteration true 
# アクティビティ 2 - すべてのライトを点けよう。

```python
blocks.place(GRASS, pos(0, 0, 0))
```

## ステップ 1
`||blocks: place block at position||`コマンドの**2番目**のパラメーターの**2番目**の座標を変更して、指定された高さの照明器具に**レッドストーンランプ**を置いてみよう。

### ~ tutorialhint 
**コマンドの意味**<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。<br>
`pos(0, 2, 0)` … 2番目の数字は「高さ」だよ。数字を大きくすると、上に置けるよ。

```python
blocks.place(GRASS, pos(0, 2, 0))
```

**使うブロックの名前**
- `REDSTONE_LAMP` … レッドストーンランプ
