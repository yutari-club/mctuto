### @explicitHints true
# チュートリアル

## ステップ 1
Redstoneを使って閉回路の例を作ります。

### ~ tutorialhint
**コマンドの意味**<br>
`def on_chat():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_chat("run", on_chat)` … チャットで **run** と打ったときに動くコードだよ。<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。

**使うブロックの名前**
- `REDSTONE_BLOCK` … レッドストーンブロック
- `REDSTONE_TORCH` … レッドストーントーチ
- `REPEATER` … レッドストーンリピーター

「閉回路」は電気がぐるっと一周してもどってくる回路だよ。
レッドストーンを輪になるようにつないでみよう。

```python
def on_chat():
    pass
player.on_chat("run", on_chat)
```