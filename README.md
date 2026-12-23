# 無音街区　Silent District

[ブラウザで遊ぶ　／　Play in browser](https://rollnuts.github.io/silent-district-play/)　·　試遊版 0.8.8　·　初回通信 約26 MB

ティアを操作して機械の群れへ飛び込み、斬り上げから次の敵へ空中で渡るスコアアタックです。一体なら一音、まとめて斬ると和音。制限時間は3分20秒です。

## 遊び方

- 表題で「出撃」を選び、斬撃ボタンを押し続けます。敵の上に出る印が、次に飛び込む相手です。
- 空中で進みたい方向を押します。そちらに敵がいなければ近くに着地します。青い弧が着地の範囲です。銀の印が三つ並ぶと、三体以上をまとめて倒せるチャンスです。
- 星渡りで二度飛び移り、天鐘で三体以上を倒すと、二筋の光が看板まで走って放送塔が薄紫に光ります。
- 地面の琥珀色の帯は突進の予告。横に回避しましょう。
- 「探索」を選ぶと橋の向こうへ寄り道できます。右の宝箱で飛剣を手に入れ、左の鐘守に挑んでみてください。

| 操作 | キーボード | ゲームパッドの例 |
| --- | --- | --- |
| 出撃 | Enter | A |
| 移動 | WASD または矢印 | 左スティック |
| 斬撃 | J または左クリックを長押し | X 長押し |
| 跳躍 | K | A |
| 回避 | Space | B |
| 一時停止 | Esc または P | Start |

スマートフォンでは、出撃後に**左側をスライドして移動**します。左の丸の矢印を押し続けても歩けます。右の「斬撃」を押したまま滑らせると、指一本でも移動と連撃ができます。左右を同時に使う時は左手で方向を決めます。横向きがおすすめです。左上で一時停止し、「戦闘に戻る」を押したら、移動の矢印をもう一度押してください。

[画面パッドを表示して遊ぶ](https://rollnuts.github.io/silent-district-play/?pad=1&v=088)　／　[ゲーム内のスティックで遊ぶ](https://rollnuts.github.io/silent-district-play/?pad=0&v=088)

記録はブラウザで保存できる場合に端末内に残ります。光の点滅やカメラの動きがあります。キーボードでは F で揺れを軽減し、M で消音できます。

## このリポジトリについて

RollNuts が制作中のブラウザ試遊版の配信先です。ゲームは開発中のため、調整に伴い動きや難易度が変わることがあります。

**English**　Hold J to attack. Steer with WASD in midair to chain between targets. The blue arc marks your landing area. Three silver marks signal a chance to defeat three or more enemies together. On phones, drag on the left to walk or hold and drag CUT to move and fight with one thumb. The left control takes priority. Two hops and a triple landing send two ribbons of light into the city. Dodge across amber lanes with Space. Press L at the title to switch languages. A round lasts 3 minutes and 20 seconds.

## 制作

- RollNuts が制作したオリジナルキャラクター「ティア」。モデルの制作過程では Tripo Studio も利用しました。消音ドローンと放送塔の形状に Tripo Studio を使用。3体以上をまとめて斬ると街に和音が響き、放送塔が応えます。
- 音楽「After the Last Train」と効果音は、このゲームのために合成しています。ゲームは Godot 4 製。開発に Codex を使っています。
- [エンジン、フォント、ライブラリの権利表示](NOTICE.txt) を同梱しています。キャラクター、楽曲、ゲームデータの再配布許諾は含みません。
