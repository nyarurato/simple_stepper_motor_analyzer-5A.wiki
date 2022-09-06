# FAQ

### Q. 入力と出力はどちらに挿せばいいですか

A. どちらに挿しても良いです。プラスマイナスが逆に表示されるだけとなります。

### Q. ノイズを減らしたい
A. ソースコードのLPFの定数を変更することで対応可能です。
https://github.com/zapta/simple_stepper_motor_analyzer/blob/main/platformio/src/acquisition/analyzer.cpp#L298-L299