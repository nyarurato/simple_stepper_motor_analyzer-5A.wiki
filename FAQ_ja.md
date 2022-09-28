# FAQ

### Q. 入力と出力はどちらに挿せばいいですか

A. どちらに挿しても良いです。プラスマイナスが逆に表示されるだけとなります。

### Q. ノイズを減らしたい
A. ソースコードのLPFの定数を変更することで対応可能です。
https://github.com/zapta/simple_stepper_motor_analyzer/blob/main/platformio/src/acquisition/analyzer.cpp#L298-L299

### Q. ファームウェアを変更したい
A. RaspberryPi Pico上のスイッチを押しながらUSB接続するとファームウェアの書き換えができるようになります。<br>
ケースがついている場合は、基板をケースから外す or 下図のようにケースの穴から導電性のない棒でボタンを押した状態でUSB接続してください。
![PXL_20220909_032621730](https://user-images.githubusercontent.com/8384007/189274743-c6332474-de1a-48d8-82a0-f24185c25efc.jpg)

### Q. グラフ描画が遅いですがなぜですか
信号の状態を確認しやすくするために意図的にグラフの表示を遅延が入っています。
もし表示間隔を変更したい場合は以下のソースコードを修正してください。
https://github.com/zapta/simple_stepper_motor_analyzer/blob/main/platformio/src/ui/adc_capture_util.cpp#L55
https://forum.duet3d.com/topic/23461/anybody-wants-a-stepper-motor-analyzer/221?_=1664346020094