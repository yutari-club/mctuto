### @explicitHints true
# Tutorial

## Step 1
Build a house with code. Don't forget to use variables.

### ~ tutorialhint
**コマンドの意味**<br>
`variable = 0` … 数を入れる変数を作るよ。<br>
`def travelled_walk():` … 歩いたときに動かす関数を作るよ。<br>
`player.on_travelled(WALK, travelled_walk)` … 自分が歩いたときにその関数を動かすよ。

**使う動きの名前**
- `WALK` … 歩く
- `FLY` … 飛ぶ

家の高さ・幅・使うブロックの数などを変数にしておくと、
あとから数を変えるだけで大きさのちがう家が作れるよ。

```python
variable = 0
def travelled_walk():
    variable = 0
player.on_travelled(WALK, travelled_walk)
def on_chat():
    pass
player.on_chat("jump", on_chat)
```
