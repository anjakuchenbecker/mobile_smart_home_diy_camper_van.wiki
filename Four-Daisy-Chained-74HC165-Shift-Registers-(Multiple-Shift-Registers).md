# Scope
I'm illustrating here, how you can daisy-chain four 74HC165N shift registers.
I used this construction for my two control units (sideboard and bedroom) as they are 14 Momentary Push Buttons installed on each (28 in total), to use as less as possible digital pins on the Arduino Mega.

With this setup, you can connect up to 32 buttons (in combination with 10K resistors as pull down resistor), during consuming only four (!) digital pins.

# Notes
- Unused (means no button is connected) parallel data inputs (D0-D7) must be connect to GND!

# Used components
- 1 x Arduino Mega 2560 compatible microcontroller board (ELEGOO Mega2560 R3)
- 4 x 74HC165 Shift Register
- 1 x Momentary Push Button (12mm)
- 1 x 10K Resistor (pull down resistor usage)
- 1 x Breadboard
- Jumper Wires

## Component gallery
<img src="https://github.com/anjakuchenbecker/mobile_smart_home_diy_camper_van/blob/main/components/74HC165_shift_register.jpg" width="200">
<img src="https://github.com/anjakuchenbecker/mobile_smart_home_diy_camper_van/blob/main/components/Momentary_Push_Button_12mm.jpg" width="200">

# Connection Diagram
![](https://github.com/anjakuchenbecker/mobile_smart_home_diy_camper_van/blob/main/docs/mobile_smart_home_diy_camper_van_example_sketch_connection_diagram_four_daisy-chained_74HC165_shift_registers.png)

# Example sketch
[four_daisy_chained_shift_registers_74HC165N.ino](https://github.com/anjakuchenbecker/mobile_smart_home_diy_camper_van/blob/main/example_sketches/four_daisy_chained_shift_registers_74HC165N/four_daisy_chained_shift_registers_74HC165N.ino)