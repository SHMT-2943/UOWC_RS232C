# RS223Cインターフェースに直結できる水中光無線通信装置/Underwater optical wireless communication device capable of direct connection to an RS-232C interface


### 概要/Summary

これはRS232Cインターフェースに直結できる水中光無線通信装置に関する情報です．
この装置は入力電圧のHighとLowをLED光の点滅に変換し（On/Offキーイング），PDで受信した光の強弱を電圧のHighとLowに戻します．データバッファーを持っておらず，応答遅延は1µsec程度です．出来る限り有線接続と同じ動作をする事を目指した，近距離用の水中無線機です．およそ5mの距離を480kbpsで通信可能です．
3Dプリンタとクレジットカードを所有していれば，ここにある情報を用いてこの装置を製作する事が出来ます．費用は1個およそ15万円，2個1対で30万円です（2026年12月）．
There is information of an underwater optical wireless communication device that can be connected directly to an RS232C interface here.
The device converts logic high and low voltage into the flashing of an LED (on/off keying) and converts the intensity of light received by a photodiode (PD) back into logic high and low voltage. It does not utilize a data buffer, resulting in a response latency of approximately 1 µs. Designed for short-range underwater communication, it aims to replicate the operational characteristics of a wired connection as closely as possible. It is capable of data transmission at 480 kbps over a distance of approximately 5 meters.
If you have access to a 3D printer and a credit card, you can use the information provided here to construct this device. The cost is approximately 1,000 USD per unit, or 2,000 USD for a pair (as of December 2026).

![Pair of UOWC](PairofUOWC.jpg)


### 装置性能/Specifications

|Parameter|Value|
|-|-|
|Dimensions|58 mm dia. x 168 mm L|
|Weight|370 g, -70 g in water|
|Pressure|rating 100 m|
|Range at speed|5 m at 460 kbps|
|Directivity|±20 deg.|
|Power consumption|2 W|
|Light source|Blue (470 nm) and Green (525 nm) LED|
|External I/O|UART (RS-232C compatible)|



### フォルダツリー/Folder tree

root

│  PairofUOWC.jpg

│  Readme.md

│  LICENSE

│

├─(Photo\_and\_Movie)

│      UOWConUnderwaterDrone.jpg

│      UOWConUnderwaterDrone.mp4

│

├─ASSEMBLY

│      Blockdiagram.jpg

│      UOWC.glb

│      UOWC.usdz

│      UOWC\_1.jpg

│      UOWC\_2.jpg

│      UOWC\_3.jpg

│      UOWC\_4.jpg

│

└─PARTS

&#x20;   ├─CONVERTER

&#x20;   │      CONVERTER\_parts.csv

&#x20;   │

&#x20;   ├─FRAME

&#x20;   │      FRAME\_parts.csv

&#x20;   │      InternalFrame\_LEDside.jpg

&#x20;   │      InternalFrame\_LEDside.step

&#x20;   │      InternalFrame\_PDside.jpg

&#x20;   │      InternalFrame\_PDside.step

&#x20;   │

&#x20;   ├─HOUSING

&#x20;   │      HOUSING\_Parts.csv

&#x20;   │

&#x20;   ├─LED

&#x20;   │      LED\_Gerber.zip

&#x20;   │      LED\_Parts.csv

&#x20;   │      LED\_Picture.jpg

&#x20;   │      LED\_Sheet.pdf

&#x20;   │

&#x20;   ├─PD

&#x20;   │      PD\_Gerber.zip

&#x20;   │      PD\_Parts.csv

&#x20;   │      PD\_Picture.jpg

&#x20;   │      PD\_Sheet1.pdf

&#x20;   │      PD\_Sheet2.pdf

&#x20;   │

&#x20;   └─POWER

&#x20;           POWER\_Gerber.zip

&#x20;           POWER\_Parts.csv

&#x20;           POWER\_Picture.jpg

&#x20;           POWER\_Sheet.pdf



### 各フォルダ・ファイルの説明/Description of each folder and file

##### root

* PairofUOWC.jpg

装置の外観写真です．
一方は緑色，他方は青色のLEDが発光していますが，異なる波長を用いた波長多重により通信装置は全二重通信を行います．
A photo of the device.
One emits green light, while the other emits blue light; the communication device achieves full-duplex communication through wavelength-division multiplexing, which utilizes different wavelengths.

* Readme.md

このファイルです．
This file

* LICENSE

ライセンスについての記述です．
CERN-OHLv2のPです．
A statement regarding the license.
It conforms to CERN-OHLv2 P.


##### (Photo\_and\_Movie)

* UOWConUnderwaterDrone.jpg

CHASING社製水中ドローンに装置を載せた写真です．
大きさの参考に．
A photo of a CHASING underwater drone equipped with the device.
You can get a sense of the device's size.

* UOWConUnderwaterDrone.mp4

QYSEA社の水中ドローンに装置を搭載し，水中に吊り下げたもう一方の装置との間でRS232Cシリアル通信を行った時の動画です．
ただし水中ドローン側が無改造のためRS232Cを受信するコネクタが無く，この時は水中ドローンのテザーケーブルと別にRS232C通信線を水面上まで引き出しています．
利用方法の参考に．
This video shows an RS232C serial communication link established between the device mounted on a QYSEA underwater drone and another the device suspended underwater.
As the underwater drone itself remains unmodified and lacks a dedicated connector for RS232C reception, a separate RS232C communication line—distinct from the drone’s tether cable—has been run up to the water's surface.
You can feel a potential applications of the device.


##### ASSEMBLY

* Blockdiagram.jpg
装置のブロック図です．
Block diagram of the device.

* UOWC.glb，UOWC.usdz
装置の3Dモデルです．
3D modeles of the device.

* UOWC\_1.jpgからUOWC\_4.jpg
装置の3Dモデルを4方向からスナップショットしたJPG画像です．
These are JPG images showing snapshots of the device's 3D model from four different directions.


##### PARTS

&#x09;以下のフォルダとファイルを含みます．
This folder includes the following folders and files.
***ここからパーツフォルダ/PARTS folder stats from here 


##### &#x20;CONVERTER

* CONVERTER\_parts.csv
TTL信号とRS232Cレベル信号を変換する既製基板の情報です．
DC5Vで駆動します．
This information concerns a ready-made board for converting between TTL signals and RS-232C level signals.
It operates on 5V DC.


##### &#x20;FRAME

* InternalFrame\_LEDside.jpg
容器内のLED側フレームです．
The LED-side frame inside the housing.

* InternalFrame\_LEDside.step
同上の3Dモデルです．
3Dプリンタでの印刷に利用ください．
TThe 3D model for the aforementioned item.
Please use it for 3D printing.

* InternalFrame\_PDside.jpg
PD側のフレームです．
The frame on the PD side.

* InternalFrame\_PD\_side.step
同上の3Dモデルです．
The 3D model for the above.


##### &#x20;HOUSING

* HOUSING\_Parts.csv
すべての装置部品を入れ，アクリル板側で光の送受信を行い，コネクタ側で外部通信と電源供給ができる既成の耐圧防水容器です．
コネクタの作成は少々難しいので，可能であればモールド済みのコネクタを入手してください．
This is a ready-made pressure-resistant, waterproof enclosure designed to house all device components; it allows for the transmission and reception of light through an acrylic window, while providing external communication and power supply via a connector.
Since fabricating a connector can be somewhat difficult, it is recommended (if possible) to obtain a pre-molded connector.


##### &#x20;LED

LED発光基板と既成のLED関連部品の情報が入っています．
DC5Vで駆動します．
Information on LED-illuminated circuit boards and off-the-shelf LED-related components.
It operates on 5V DC.

* LED\_Gerber.zip
基板製作用のガーバーファイルです．
A gerber file for PCB fabrication.

* LED\_Parts.csv
パーツリストです．
The parts list.

* LED\_Picture.jpg
部品を取り付けた基板の外観（3Dモデル）です．
A 3D view of the circuit board with components mounted.

* LED\_Sheet.pdf
基板の回路図です．
The circuit diagram for the board.


##### &#x20;PD

PDによる受光基板と光学フィルタの情報が入っています．
DC±5Vで駆動します．
Information regarding the photodiode (PD) based light-receiving substrate and the optical filter.
It operates on a DC ±5V power supply.

* PD\_Gerber.zip
基板製作用のガーバーファイルです．
A gerber file for PCB fabrication.

* PD\_Parts.csv
パーツリストです．
The parts list.

* PD\_Picture.jpg
部品を取り付けた基板の外観（3Dモデル）です
A 3D view of the circuit board with components mounted.

* PD\_Sheet1.pdf
基板の回路図（1枚目）です．
The circuit diagram for the board (1/2).

* PD\_Sheet2.pdf
基板の回路図（2枚目）です．
The circuit diagram for the board (2/2).


##### &#x20;POWER

DC12Vを+5Vおよび-5Vに変圧するDCDC電源基板です．
A DC-DC power supply board that converts DC 12V to +5V and -5V.

* POWER\_Gerber.zip
基板製作用のガーバーファイルです．
A gerber file for PCB fabrication.

* POWER\_Parts.csv
パーツリストです．
The parts list.

* POWER\_Picture.jpg
部品を取り付けた基板の外観（3Dモデル）です
A 3D view of the circuit board with components mounted.

* POWER\_Sheet.pdf
基板の回路図です．
The circuit diagram for the board.

***　ここまでPARTSフォルダ/End of PARTS folder


### ライセンス/License

Copyright 2026 SHMT
This hardware design is licensed under the \*\*CERN-OHL-P-2.0\*\*. See the \[LICENSE](./LICENSE) file for details.
Source location: https://github.com/SHMT-2943/UOWC_RS232C/
