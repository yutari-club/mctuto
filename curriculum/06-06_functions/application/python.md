### @explicitHints true
# チュートリアル

## ステップ 1
コードで街のブロックを作りましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def store():` … **store**（お店）という名前の関数を作るよ。<br>
`stone_floor()` … 別の関数を呼び出すよ。

関数の中から別の関数を呼べるのがポイントだよ。
**床 → 壁 → 屋根** のように作業を分けて関数にしておくと、
`store()` の1行でお店がまるごと建つようになるよ。

`stone_floor`、`stone_walls`、`stone_roof` は自分で作る関数だよ。
`agent.place` や `for` ループを使って中身を書いてみよう。
呼び出す関数は、呼ぶより先に `def` で作っておく必要があるよ。

```python
def store():
    stone_floor()
    stone_walls()
    stone_roof()
```