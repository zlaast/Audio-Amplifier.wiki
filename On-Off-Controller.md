### Description
The On/Off Controller serves two functions: 
1. To turn the entire board on or off using a single button
2. To control the power supply to the digital portion of the board (+5V)

The board requires uses a single +12V power supply. 12V goes to the amplifiers, and a linear regulator steps down the voltage to 5V for the digital portion of the board.\
The on/off controller ***does not*** control the 12V supply.

### Components
#### U1: Linear Regulator
This is a +5V linear regulator (LDO). VCC is the unregulated input and VDD is the regulated output.\
C1 and C2 are 10uF ceramic bypass capacitors, placed physically close to their respective pins.\
```EPAD``` is meant for heat dissipation, and is attached to the ground plane.

#### U2: Pushbutton On/Off Controller (with debounce)
This chip handles the turning on and off of the board.\
```IN``` is internally pulled high. When the momentary switch (SW1) is closed, ```IN``` goes low and pulls ```!OUT``` either low or high. ```!OUT``` controls ```Q1```, a P-Channel MOSFET.\
```CLEAR``` is used to automatically turn off the board after a period of inactivity, and is attached to a microcontroller.\
R1 is a pulldown resistor, and is there to ensure that ```CLEAR``` is in a known state.

#### Q1: P-Channel MOSFET (PMOS)
The PMOS acts as a highside switch, turning on or off the +5V supply to the rest of the board.\
```1``` is the gate, ```2``` is the source, and ```3``` is the drain.\
```!OUT``` is attached to the gate of the PMOS (through R3) and turns it either on or off, depending on its state.

R2 is a pullup resistor, and ensures that the transistor is always in a known state.

R3 is used to limit the possible inrush current when the gate is being charged. The value of R3 (680Ω) is somewhat arbitrary, and was only used because it was the lowest resistor value being used in other places on the board (The components were bought in bulk, so it is cheaper to reuse values).

