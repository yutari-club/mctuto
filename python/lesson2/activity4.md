### @explicitHints true
### @hideIteration true 
# アクティビティ 4 - 橋を渡ろう

```python
blocks.place(GRASS, pos(0, 0, 0))
```

## ステップ 1
向こう側に渡るために、5つの**オークの板材**ブロックで作った一列の床を作るコードを書いてみよう。<br>
`||blocks: place block at position||`コマンドの**2番目**のパラメーターの**1番目**と**2番目**の座標を変更する必要があるよ。<br>
床の高さで建築するように気を付けてね。
### ~ tutorialhint 
**コマンドの意味**<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。<br>
`pos(x, y, z)` … 自分が立っている場所から、どれだけ離れているかだよ。<br>
マイナスの数字は、反対の方向になるよ。

```python
blocks.place(GRASS, pos(0, 0, 0))
```

**使うブロックの名前**
- `PLANKS_OAK` … オークの板材

座標にはマイナスの数字を使ってみよう。
