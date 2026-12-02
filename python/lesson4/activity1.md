### @explicitHints true
### @hideIteration true 
# アクティビティ 1 - 動物を分類してみよう

```python
blocks.place()
mobs.spawn()
world(0, 0, 0)
```

## ステップ 1
Minecraftワールドで**左**から**右**へ並んでいる動物たちを、**My_list**という名前のリストに書き出すコードを作ってみよう。<br>
すでにあるコマンドの後に、`||mobs:spawn mob at position||`コマンドを**4つ**追加で配置してみよう。<br>
囲いの看板の情報を使って、これらのコマンドを完成させよう。

### ~ tutorialhint
**コマンドの意味**<br>
`名前 = [値1, 値2, …]` … いくつもの値をまとめた「リスト」を作るよ。<br>
`My_list[0]` … リストの1番目の値だよ。<br>
`mobs.spawn(動物, 位置)` … 指定した位置に動物を出すよ。

**使****う動物****の名前**
- `COW` … ウシ
- `PIG` … ブタ
- `SHEEP` … 羊
- `HORSE` … ウマ
- `RABBIT` … ウサギ

リストの位置は0から始まることを忘れないでね。 

```template
location1 = world(-2, 40, -11)
location2 = world(-2, 40, -5)
location3 = world(-8, 40, -0)
location4 = world(-13, 40, -5)
location5 = world(-13, 40, -11)
//下の行をあなたのコードに置き換えてね #

//動物のリスト

mobs.spawn(My_list[0], location1)
//リストの3番目の動物をlocation2に出現させる
//リストの5番目の動物をlocation3に出現させる
//リストの2番目の動物をlocation4に出現させる
//リストの4番目の動物をlocation5に出現させる
```
