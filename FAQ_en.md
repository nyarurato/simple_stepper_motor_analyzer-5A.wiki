### Q. Which terminal should I plug in for input and output?
A. It does not matter which one you plug in. The plus and minus will only be displayed in reverse.

### Q. I want to reduce noise.
A. You can apply this by changing the LPF constant in source code.
https://github.com/zapta/simple_stepper_motor_analyzer/blob/main/platformio/src/acquisition/analyzer.cpp#L298-L299

### Q. How to change the firmware?
A. You can rewrite the firmware by holding down the switch on the RaspberryPi Pico and connecting it to USB.
You can rewrite the firmware by holding down the switch on the RaspberryPi Pico and connecting it to USB.<br>
If the case is attached, remove the board from the case OR connect it to USB while pressing the button with a non-conductive stick through the hole in the case as shown in the figure below.
![PXL_20220909_032621730](https://user-images.githubusercontent.com/8384007/189274743-c6332474-de1a-48d8-82a0-f24185c25efc.jpg)

### Q. Why is the graph drawing slow?
A. The graph is intentionally delayed to make it easier to check the signal status.
If you want to change the display interval, please modify the following source code.
https://github.com/zapta/simple_stepper_motor_analyzer/blob/main/platformio/src/ui/adc_capture_util.cpp#L55
https://forum.duet3d.com/topic/23461/anybody-wants-a-stepper-motor-analyzer/221?_=1664346020094