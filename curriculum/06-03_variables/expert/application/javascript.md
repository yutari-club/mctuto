### @explicitHints true
# Tutorial

## Step 1
Build a house with code. Don't forget to use variables. 

### ~ tutorialhint
**コマンドの意味**<br>
`let variable = 0` … 数を入れる変数を作るよ。<br>
`player.onTravelled(WALK, function () { })` … 自分が歩いたときに動くコードだよ。

**使う動きの名前**
- `WALK` … 歩く
- `FLY` … 飛ぶ

家の高さ・幅・使うブロックの数などを変数にしておくと、
あとから数を変えるだけで大きさのちがう家が作れるよ。

```javascript
let variable = 0
player.onTravelled(WALK, function () {
    variable = 0
    })
player.onChat("jump", function () {
	
})
```
