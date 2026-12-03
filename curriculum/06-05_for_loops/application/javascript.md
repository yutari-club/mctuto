### @explicitHints true
### @hideIteration true 

# チュートリアル

## ステップ 1
クリエイティブになって、コードで自分のピクセルアートを作りましょう！


### ~ tutorialhint
**コマンドの意味**<br>
`loops.forever(function () { })` … カッコの中のコードをずっとくり返すよ。<br>
`for (let index = 0; index < 回数; index++) { }` … 決まった回数くり返すよ。<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。

**使うブロックの名前**
- `WOOL` … 羊毛（色がたくさんある）
- `CONCRETE` … コンクリート
- `TERRACOTTA` … テラコッタ

ピクセルアートは「よこ」と「たて」の2重ループで作ると楽だよ。
外のループで行、中のループで列を進めて、1マスずつ色を置いていこう。

```javascript
loops.forever(function () {
	
})
```
