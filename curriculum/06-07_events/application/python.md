### @explicitHints true
# チュートリアル

## ステップ 1
イベントを実行してストーリーを書きましょう。

### ~ tutorialhint
**コマンドの意味**<br>
`def travelled_walk():` … 動かしたい中身をまとめた関数を作るよ。<br>
`player.on_travelled(WALK, travelled_walk)` … 自分が歩いたときにその関数を動かすよ。<br>
`mobs.spawn(PRIMED_TNT, pos(0, 0, 0))` … 指定した位置に動物やものを出すよ。

**使える動きの名前**
- `WALK` … 歩く
- `FLY` … 飛ぶ
- `SWIM` … 泳ぐ

**ほかに使えるイベント**
- `blocks.on_block_broken(ブロック, 関数)` … ブロックが壊されたとき
- `player.on_item_interacted(アイテム, 関数)` … アイテムを使ったとき
- `player.on_chat("名前", 関数)` … チャットで打ったとき

いくつかのイベントを組み合わせると、
「ここを通ると◯◯が起きる」というお話を作れるよ。

```python
def travelled_walk():
    mobs.spawn(PRIMED_TNT, pos(0, 0, 0))
player.on_travelled(WALK, travelled_walk)
```