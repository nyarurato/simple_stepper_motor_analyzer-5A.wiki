## Function Description
アナライザーの詳細な機能は[公式のREADME](https://github.com/zapta/simple_stepper_motor_analyzer/blob/main/README.md)をご参照ください。
Check the official [github](https://github.com/zapta/simple_stepper_motor_analyzer/blob/main/README.md) for detailed analyzer functionality.

### Connect to motor
Connect each phase of the stepping motor to the part of the board labeled A and B.<br>
The board does not distinguish between inputs and outputs. You can input to any port on the board.
![PXL_20220810_023202409](https://user-images.githubusercontent.com/8384007/183798650-ed55244f-961b-42e2-8d15-e0e811f1afe2.jpg)

There are two green ports.
Connect the motor cable to one port and the stepping motor output cable from the control board to the another port.<br>
Turn the screw on the green connector to fix the cable.
![PXL_20220810_102045192](https://user-images.githubusercontent.com/8384007/183881554-c5f75010-9274-46ea-a670-fa844d582822.jpg)

下図のように基板にコネクタを接続します。入力、出力のポートは決まっていないのでどちらにモーターを繋いでも大丈夫です。
![PXL_20220810_102217635](https://user-images.githubusercontent.com/8384007/183880327-f7453340-a086-4b1c-837f-d56a366c7155.jpg)

![PXL_20220810_104642769](https://user-images.githubusercontent.com/8384007/183883480-80ed7d5d-7193-487e-8159-7e19174d509f.jpg)

これで配線は完了です。
MicroUSBに給電するとアナライザーの画面を確認することができます。

なお、アナライザーに給電されていなくてもモーターは正常に動作します。

## モーター駆動時の動画
[![analyzer_mov](http://img.youtube.com/vi/dTQMCF_6i5k/0.jpg)](https://www.youtube.com/watch?v=dTQMCF_6i5k)

※RMS値は雑に計算しているので参考値程度にしてください。（400データの総和を二乗平均平方根を取っているだけ）

