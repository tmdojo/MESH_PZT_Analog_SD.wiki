ショッカション2018サポートページ

# PiezoHaptの情報

## TDK製品情報ページ
https://product.tdk.com/ja/search/sw_piezo/haptic/piezohapt/list#pn=*&_l=20&_p=1&_c=part_no-part_no&_d=0

## Digikey販売ページ
https://www.digikey.com/en/product-highlight/t/tdk/phu-series-piezohapt

# ドライバの情報

オーディオアンプに繋いでも振動します。
TI社製のPeizo用ドライバICも使えます。

## TI社 DRV2677
http://www.ti.com/product/DRV2667

## DRV2677評価ボード
http://www.ti.com/tool/DRV2667EVM-CT

## DRV2677のモジュール
https://www.tindie.com/products/Fyberlabs/piezo-haptic-flex-module/

https://github.com/FyberLabs/FlexModule/tree/master/haptic/Piezo/DRV2667

回路図

https://github.com/FyberLabs/FlexModule/blob/master/haptic/Piezo/DRV2667/pictures/schem.jpg

レイアウト

https://github.com/FyberLabs/FlexModule/blob/master/haptic/Piezo/DRV2667/pictures/com.jpg

Arduinoライブラリあります。

https://github.com/tmdojo/DRV2667

デフォルトではI2Cのプルアップ抵抗が接続されていません。ボード上のジャンパ2箇所をハンダを盛ってショートさせてください。

# MESH_PZTボードの情報

Arduino Zero互換でDRV2677とSDカードを載せた特性ボード。単体でSDカードに入れたwavファイルを再生することもできるし、外部音声入力につなぐこともできる。

## デフォルトで書いてあるスケッチについて

デフォルトでは
https://github.com/tmdojo/MESH_PZT_Analog_SD/blob/master/MESH_PZT_Analog_SD.ino

が書き込まれています。

SDカードが刺さっていれば、test.wavファイルを再生し続ける。
SDカードが刺さっていなければ、3.5mmジャックから音声を入れれば振動する。

## SDカードのwavファイル再生

test.wavファイルを好きな音声ファイルに入れ替えれば、それを再生し続けます。

AudioZeroライブラリを使用して再生しています。
https://www.arduino.cc/en/Tutorial/SimpleAudioPlayerZero

test.wavファイルを作る際は、サンプリングレート 88.2kHz、モノラルの8-bit unsigned PCMにしてください。

