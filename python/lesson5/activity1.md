### @explicitHints true
# アクティビティ 1 - 重すぎる！

```python
for i in range(2):
pass
agent.collect_all()
agent.move(FORWARD, 5)
agent.place(FORWARD)
```

## ステップ 1
**パート 1:** エージェントが箱を拾って**6**ブロック**前**に進み、**前**に置くようなコードを書いてみよう。
### ~ tutorialhint 
**コマンドの意味**<br>
`agent.collect_all()` … エージェントのまわりにあるアイテムを全部拾うよ。<br>
`agent.move(方向, 数)` … エージェントを指定した方向に、指定した数だけ動かすよ。<br>
`agent.place(方向)` … エージェントが持っているブロックを、指定した方向に置くよ。

**使****う方向****の名前**
- `FORWARD` … 前
- `BACK` … 後ろ

## ステップ 2
**パート 2:** 同じコードを編集して、エージェントがスタート地点に戻るようにしよう。<br>
同じことを**4**回やる必要があるよ。最初に`||loops: for||`ループを使ってみよう。<br>
箱は自動的に積み重なるよ。 
### ~ tutorialhint 
**コマンドの意味**<br>
`for i in range(4):` … その下の字下げ（インデント）したコードを4回くり返すよ。

```python
for i in range(4):
    agent.move(FORWARD, 1)
```

ループの後にあるすべてをキーボードの**tab**キーを使ってインデントするのを忘れないでね。
