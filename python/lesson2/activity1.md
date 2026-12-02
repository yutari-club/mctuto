### @explicitHints true
### @hideIteration true 
# アクティビティ 1 - 正しいブロックを置いてみよう。

```python
blocks.place(GRASS, pos(0, 0, 0))
```

## ステップ 1
`||blocks: place block at position||`コマンドを使って、指定されたエリアに**草**と**レンガ**ブロックを置いてみよう。<br>
最初のパラメーターを必要なブロックタイプに変更しよう。<br>
コード補完ツールを使って、名前を入力し始めて正しい選択肢を選んでみよう。
### ~ tutorialhint 
**コマンドの意味**<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。<br>
`pos(0, 0, 0)` … 自分が立っている場所だよ。

```python
blocks.place(GRASS, pos(0, 0, 0))
```

**使うブロックの名前**
- `GRASS` … 草ブロック
- `BRICKS` … レンガ

`GR` のように最初の文字を打つと、候補が出てくるよ。

ブロックを間違って置いてしまったら、NPCに話しかけよう。<br>
「もう一度」ボタンでクリアして、アクティビティを再始動しよう。 
