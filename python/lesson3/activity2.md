### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @explicitHints true
### @hideIteration true 
# アクティビティ 2 - 理想的(りそうてき)な植(う)える場所(ばしょ)

```python
blocks.place()
```

## ステップ 1
**5つ**のそれぞれの場所(ばしょ)変数(へんすう)を見(み)て、その座標(ざひょう)にどんな作物(さくもつ)があるか確認(かくにん)してみよう。<br>
それから、正(ただ)しい場所(ばしょ)変数(へんすう)に、座標(ざひょう)の作物(さくもつ)に合(あ)わせて**PUMPKIN**または**MELON_BLOCK**を使(つか)った`||blocks: place block at position||`コマンドを**5つ**作(つく)ってみよう。<br>
座標(ざひょう)とコーディングウィンドウを同時(どうじ)に見(み)るには、左上(ひだりうえ)のハーフコーディングウィンドウボタンをクリックしよう。
### ~ tutorialhint
blocks.place(**作物(さくもつ)タイプ**, **場所(ばしょ)変数**(へんすう))

**コマンドの意味**(いみ)<br>
`blocks.place(ブロック, 位置(いち))` … 指定(してい)した位置(いち)にブロックを置(お)くよ。<br>
`world(x, y, z)` … ワールドの決(き)まった座標(ざひょう)だよ。どこに立(た)っていても同(おな)じ場所(ばしょ)になるよ。<br>
`location1` などの場所(ばしょ)変数(へんすう)には、`world` の座標(ざひょう)が入(はい)っているよ。

**使**(つか)**うブロックの名前**(なまえ)
- `PUMPKIN` … カボチャ
- `MELON_BLOCK` … スイカ


```template
location1 = world(-24, 40, -18)
location2 = world(-31, 40, -11)
location3 = world(-28, 40, -16)
location4 = world(-25, 40, -13)
location5 = world(-31, 40, -17)
//下(した)の行(ぎょう)をあなたのコードに置(お)き換(か)えてね #

//location1にブロックを置(お)くコマンド
//location2にブロックを置(お)くコマンド
//location3にブロックを置(お)くコマンド
//location4にブロックを置(お)くコマンド
//location5にブロックを置(お)くコマンド

```