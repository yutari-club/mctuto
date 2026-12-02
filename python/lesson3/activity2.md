### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @explicitHints true
### @hideIteration true 
# アクティビティ 2 - 理想的な植える場所

```python
blocks.place()
```

## ステップ 1
**5つ**のそれぞれの場所変数を見て、その座標にどんな作物があるか確認してみよう。<br>
それから、正しい場所変数に、座標の作物に合わせて**PUMPKIN**または**MELON_BLOCK**を使った`||blocks: place block at position||`コマンドを**5つ**作ってみよう。<br>
座標とコーディングウィンドウを同時に見るには、左上のハーフコーディングウィンドウボタンをクリックしよう。
### ~ tutorialhint
blocks.place(**作物タイプ**, **場所変数**)

**コマンドの意味**<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。<br>
`world(x, y, z)` … ワールドの決まった座標だよ。どこに立っていても同じ場所になるよ。<br>
`location1` などの場所変数には、`world` の座標が入っているよ。

**使****うブロックの名前**
- `PUMPKIN` … カボチャ
- `MELON_BLOCK` … スイカ


```template
location1 = world(-24, 40, -18)
location2 = world(-31, 40, -11)
location3 = world(-28, 40, -16)
location4 = world(-25, 40, -13)
location5 = world(-31, 40, -17)
//下の行をあなたのコードに置き換えてね #

//location1にブロックを置くコマンド
//location2にブロックを置くコマンド
//location3にブロックを置くコマンド
//location4にブロックを置くコマンド
//location5にブロックを置くコマンド

```