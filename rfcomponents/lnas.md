# アリエクで買ったLNAをアリエクで買ったVNAで調子を見た

VNAはおなじみzeenko LiteVNA。アッテネータもアリエクで買った。  
ケーブルとかコネクタ類は大体JX Storeで買っている。 https://ja.aliexpress.com/store/210862

## セットアップ

LNAのINに30dBのATT入れてます。  
![alt text](testsetup.jpg)

まずはTHRU経路をそのまま測定  
![alt text](S21noCAL.png)

NanoVNA-App側でSOLT校正  
![alt text](S21SOLT30dbATT.png)

## 結果

### Zeenko ZK06-BM

バッテリ内臓タイプ。
https://ja.aliexpress.com/item/1005007657180668.html

Specを画像で貼るのはやめてほしいっす。 

| Gain | Noise Figure | OP1dB | OIP3 |
|---|---|---|---|
| 2dB @ 100kHz | 2.3dB @ 10MHz | 16dBm @ 10MHz | 26dBm @ 10MHz |
| 21dB @ 5MHz | 0.8dB @ 100MHz | 12dBm @ 100MHz | 31dBm @ 100MHz |
| 25.5dB @ 10MHz | 0.6dB @ 1GHz | 18dBm @ 1GHz | 31dBm @ 1GHz |
| 24.5dB @ 100MHz | 0.7dB @ 2GHz | 18dBm @ 2GHz | 30dBm @ 2GHz |
| 21.5dB @ 1GHz | 0.7dB @ 3GHz | 18dBm @ 3GHz | 31dBm @ 3GHz |
| 21dB @ 2GHz | 0.7dB @ 4GHz | 18dBm @ 4GHz | 28dBm @ 4GHz |
| 20dB @ 3GHz | 0.8dB @ 5GHz | 17dBm @ 5GHz | 27dBm @ 5GHz |
| 19.5dB @ 4GHz | 1.0dB @ 6GHz | 16dBm @ 6GHz | 24dBm @ 6GHz |
| 19dB @ 5GHz | | | |
| 18dB @ 6GHz | | | |

Charging: 210mA  
Total: 250mA  
Battery life: 6 hours  
Can be used to replace QPL9503, QPL9504 modules ←じゃあAmp何が乗っているんだよ？  

![alt text](ZK06-BM_PCB.jpg)
頑張ってチップの刻印を読むと 809A B801 と読めたのでGoogle AI先生に聞くと、  
Gainsil（聚洵半導体）製の広帯域LNA「GSL809AD」である可能性が非常に高いです。  
  
https://www.sdsxchip.com/uploads/soft/20220406/1-220406225025345.pdf

多少ウネっているけどいいんじゃないでしょうか？  

![alt text](ZK06-BMfreqres.png)

### 産廃 TQP3M9037

あちこちで売っている金色に光る100K-6GHz 20dBゲインのアンプ(自称)。バッテリ内蔵。  
4Gこえるとゲインがマイナスになるので使えない。    

![alt text](TQP3M9037-LNA-V2freqres.png)

### 謎基板 Mini-Circuits ERA-2SM+もしくはその中華版

USBで給電するタイプ。  
Google AIモードに基板写真食わせたらAmpはMini-Circuits ERA-2SM+もしくはその中華版 とのこと。  
本当にMini-Circuit謹製ならそこをセールスポイントとして推してくるはずなんで、まあ、互換品なんだろうなあ。  

![alt text](ERA-2SM+PCB.jpg)

https://ja.aliexpress.com/item/1005012176292027.html

| param | value |
|---|---|
| Frequency Range | 10MHz-6GHz |
| Gain | 20dB typical |
| P1dB Output | +12dBm @2GHz |
| Noise Figure | 4.5dB |
| Operating Current | 75mA |
| Dimensions | 46×30×12mm |  

いい感じ。NF4.5dBあるけど。  
![alt text](ERA-2SM+freqres.png)