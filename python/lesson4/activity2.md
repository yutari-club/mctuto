### @explicitHints true

# アクティビティ 2 - 犬のエサやりをしよう

```python
blocks.place()
```

## ステップ 1
最初の**4つ**の`||blocks:place block at position||`コマンドの値を変更して、<br>
**最初**の犬に、あらかじめ決められたリストにあるものをすべてあげよう。<br>
それぞれがリストの中のアイテムを順番に置くようにして、チェストからエサを1番目の犬にあげよう。

### ~ tutorialhint 
**コマンドの意味**<br>
`blocks.place(ブロック, 位置)` … 指定した位置にブロックを置くよ。<br>
`Dog_Food[0]` … リスト `Dog_Food` の1番目の値だよ。`[ ]` の数字を変えると、ほかの値になるよ。

**使****うブロックの名前**
- `REDSTONE_BLOCK` … レッドストーンブロック

ホットバーからアイテムを落とすには、キーボードの[**Q**]キーを押してね。 

## ステップ 2
**2番目**の犬には、リストにあるものすべてと、追加でビタミンをあげよう。<br>
**append**メソッドを使って**Vitamins**変数をリストの最後に追加してみよう。<br>
最後の`||blocks: place block at position||`コマンドの値を変更して、<br>
マシンにビタミンを置き、2番目の犬にエサをあげよう。

### ~ tutorialhint 
**コマンドの意味**<br>
`リスト.append(値)` … リストの最後に値を追加するよ。

## ステップ 3
**3番目**の犬には、リストにあるものすべてをあげるけど、**beef**は抜いてあげよう。<br>
**pop**メソッドを使って**Beef**変数をリストから削除してみよう。<br>
それから3番目の犬にエサをあげよう。

### ~ tutorialhint 
**コマンドの意味**<br>
`リスト.pop(位置)` … リストから、指定した位置の値を取り除くよ。

**pop**メソッドでは、変数の名前ではなく、リストの位置の値を使う必要があるよ。 

```template
Bone = world(-21, 45, -31)
Beef = world(-21, 45, -29)
Chicken = world(-21, 45, -27)
Biscuit = world(-21, 45, -25)
Vitamins = world(-21, 45, -23)
//下の行をあなたのコードに置き換えてね #
Dog_Food=[Bone, Beef, Chicken, Biscuit]
//appendメソッドを使って変数Vitaminsをリストに追加 | ステップ 2
//popメソッドを使って変数Beefを削除                          | ステップ 3

blocks.place(REDSTONE_BLOCK, Dog_Food[0])
//下のリストの数値を変更         | ステップ 1
blocks.place(REDSTONE_BLOCK, Dog_Food[0])
//下のリストの数値を変更         | ステップ 1
blocks.place(REDSTONE_BLOCK, Dog_Food[0])
//下のリストの数値を変更         | ステップ 1
blocks.place(REDSTONE_BLOCK, Dog_Food[0])
//下のリストの数値を変更                  | ステップ 2
blocks.place(REDSTONE_BLOCK, Dog_Food[0])
```