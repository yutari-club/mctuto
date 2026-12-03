### @explicitHints true
### @hideIteration true 

# チュートリアル

## ステップ 1
特定の作物を食べるモブをスポーンさせます。

### ~ tutorialhint
**コマンドの意味**<br>
`player.onChat("jump", function () { })` … チャットで **jump** と打ったときに動くコードだよ。<br>
`mobs.spawn(動物, 位置)` … 指定した位置に動物を出すよ。

**使う動物の名前**
- `COW` … ウシ
- `SHEEP` … 羊
- `CHICKEN` … ニワトリ
- `RABBIT` … ウサギ

どの動物がどの作物を食べるか考えて選んでみよう。

```javascript
player.onChat("jump", function () {
	
})
```