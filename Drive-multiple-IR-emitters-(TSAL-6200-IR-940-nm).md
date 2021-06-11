# Scope
I'm illustrating here, how you can drive multiple IR ermitters (e.g. TSAL 6200 IR 940 mn), which can controlled each separately.

I used this construction for my "Mobile Smart Home" solution for our Sprinter, but I used in total five IR emitters. 

Because three of the four lamps are from the same vendor (iDual) and their concept is that you can drive all iDual lamps with one IR remote control, so this dedicated controlling of each IR emitter unit was very important for me.

With this setup you can share the digital pin signal (in my case this is pin D9), which sends the IR signals, between all units. Meaning you can drive your IR emitter units with one popular library for sending IR signals, as when you driving only one IR emitter unit.

# Notes
- Calculation of the resistors for the IR emitter units is depicted on the connection diagram
- Add more IR emitter units if you like, for each new unit you need one additional digital pin on the arduino

# Used components
- 1 x Arduino Mega 2560 compatible microcontroller board (ELEGOO Mega2560 R3)
- 3 x IR-Emitter (TSAL 6200 IR-Emitter 940nm) 
- 3 x 39 Ohm Resistor
- 1 x NPN-Transistor(PN2222) 
- 1 x 1K Resistor (for Transistor)
- 1 x Breadboard
- Jumper Wires

## Component gallery
<img src="https://github.com/anjakuchenbecker/mobile_smart_home_diy_camper_van/blob/main/components/tsal_6200ir_emitter_940_nm.jpg" width="200">
<img src="https://github.com/anjakuchenbecker/mobile_smart_home_diy_camper_van/blob/main/components/npn-transistor_pn2222.jpg" width="200">

# Connection Diagram
![](https://github.com/anjakuchenbecker/mobile_smart_home_diy_camper_van/blob/main/docs/mobile_smart_home_diy_camper_van_example_sketch_connection_diagram_multiple_ir_emitters_tsal_6200ir_940_nm.png)

# Example sketch
[multiple_ir_emitters_tsal_6200ir_940_nm.ino](https://github.com/anjakuchenbecker/mobile_smart_home_diy_camper_van/blob/main/example_sketches/multiple_ir_emitters_tsal_6200ir_940_nm/multiple_ir_emitters_tsal_6200ir_940_nm.ino)

### Used libraries
- *IRremote* by shirriff, z3t0, Armin Joachimsmeyer for IR communication integration: https://github.com/Arduino-IRremote/Arduino-IRremote