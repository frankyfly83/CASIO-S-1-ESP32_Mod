# CASIO-S-1-ESP32_Mod
Modifikation of an Casio S-1 Electronic Calulator to an Bluetoth HID Keypad  (or what ever  you want to have it.

The calulator runs on 4 AA Alcaline cells which gives an opperating voltage range from app 6.8V to 4.0V (1.7V for a Fresch cell, down to 1V for a depleeded cell)

The Original plan was to keep the original PCB and just add the esp32 for BT funktions bit The Calulator und on nan HD28401A Processor which runs at app -32V which makes it hard to connect the Keybord signals to the Esp32. aditional PCb for levelshifting would be Necessarx which is hard to fit because of the limited Space. 

# Plan
 - Replace original PCB by custom PCB
 - ESP32 takes the full funkctionallity for BT, Calulator and VFD conrtroll
 - MAX6921/MAX6931 for VFD-Driver
 - LT1610 for 32V Boost converter
 - Low side shunt regulator woth Opamp and PMos




## Keybord Pinout

1   R.Slider ADD. 
2   R.Slider 0
3   R.Slider 1
4   R.Slider 2
5   R.Slider 3
6   R.Slider 4
7   R.Slider 5
8
9
10
11
12
13
14
15
16
17  M- Slider top, 3
18  M- Slider bot, 2 (Common =20))
19  M- Slider top, 1
20  M- Slider top, common
21  L- Slider 3V Switched
22  L- Slider 3V
23  GND


## VFD Pins Left to right 
VF
DP
S7
S5
D12
D11
D10
D9
D8
D7
D6
D5
D4
D3
D2
D1
DP
S4
S3
S2
S1
VF

