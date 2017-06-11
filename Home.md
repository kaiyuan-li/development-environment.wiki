Welcome to the development-environment wiki!

The first topic is to enable Chinese Taobao Arduino UNO in Mac with the Arduino IDE.

[TaoBao page](https://world.taobao.com/item/531457761251.htm?fromSite=main&spm=a1z09.2.0.0.mU2Bwi&_u=c60bmhebdbf) to buy the board, 2USD each. The board cannot be detected in genuine Arduino IDE since the CH340 is no able to be found by MacOS. To fix the issue, simply download the drive for CH340G from this [git repo](https://github.com/adrianmihalko/ch340g-ch34g-ch34x-mac-os-x-driver). Then everything is good as genuine Arduino.