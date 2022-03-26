# インク

## 色
sclat1では、以下の色のインクのうちランダム2つが試合に使われる。

また、試し打ち場のインクの色はおそらく再起動で変わる。

- 青色 blue aa1bff
  水色と近いと相性が悪くなるので思い切って赤紫にした。
- 水色 light_blue 1bfaff
  緑に近いと黄緑と相性が悪くなるので青に近い色に。
- 黄緑色 lime 34ff19
  緑色がないので緑に近い色に。
- 黄色 yellow f8ff26
  黄色というより映えるレモン色に近い色に。原色黄色は青と相性がいいが、青は紫色。
- 橙色 orange ffaf2c
  ザ・オレンジって感じの色に。

## PBR

対応してる影modを入れたら質感がインクっぽくなる。ちなみに素のsclatも対応してたりする。

### 対応シェーダー

LabPBRに準拠しているので、**SEUS系のシェーダーの場合は正常に動かない。**

[また2022年3月現在、Iris ShaderでPBRは動かない](https://github.com/IrisShaders/Iris/issues/130)

[このサイト](https://wiki.shaderlabs.org/wiki/LabPBR_Supported_Packs)に載っているシェーダーや、その作者が作ったほかのシェーダーなら対応している。他にもsildur氏制作のシェーダーなども対応している。

BSL Shaderの場合、これらの設定が必要
- シェーダーのオプション -> Material -> Material Format -> LabPBRに
- シェーダーのオプション -> Material -> Advanced Materials -> ONに

作者は軽く試合でも使える[DrDestens MCShaders](https://www.curseforge.com/minecraft/customization/drdestens-minecraftshaders)を使用している

また、他のブロックのPBRについては軽量な[UltimaCraft PBR](https://www.curseforge.com/minecraft/texture-packs/ultimacraft-pbr)をおすすめする。ただ競合するので導入画面でこのリソースパックより下に配置しないといけない。

### マテリアル設定

インクのPBR(物理ベースレンダリング)は以下の色単色で現状設定している。

鏡面反射マップ(_sファイル) ff00bf alpha値(透明度)は 0

- Red 滑らかさ 255
- Green 反射率 0
- Blue 撥水性(0~64)・散乱度(65~255) 191
- Alpha 発光度(0~254) 0

法線マップ(_nファイル) 808080 alpha値(透明度)は 255

- Red 法線ベクトルX(左右) 128
- Green 法線ベクトルY(上下) 128
- Blue アンビエントオクルージョン(環境遮蔽) 128
- Alpha 視差マップ(凹凸) 255