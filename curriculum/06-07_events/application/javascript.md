### @explicitHints true
# チュートリアル

## ステップ 1
イベントを実行してストーリーを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onTravelled(WALK, function () { })` … 自分が歩いたときに動くコードだよ。<br>
`mobs.spawn(PRIMED_TNT, pos(0, 0, 0))` … 指定した位置に動物やものを出すよ。

**使える動きの名前**
- `WALK` … 歩く
- `FLY` … 飛ぶ
- `SWIM` … 泳ぐ

**ほかに使えるイベント**
- `blocks.onBlockBroken(ブロック, ...)` … ブロックが壊されたとき
- `player.onItemInteracted(アイテム, ...)` … アイテムを使ったとき
- `player.onChat("名前", ...)` … チャットで打ったとき

いくつかのイベントを組み合わせると、
「ここを通ると◯◯が起きる」というお話を作れるよ。

```javascript
player.onTravelled(WALK, function () {
    mobs.spawn(PRIMED_TNT, pos(0, 0, 0))
    })
```