In the LED Matrix board, the display elements are arranged in 8 rows and 16 columns to form an 8x16 matrix.  
A single LED can be identified by its row and column number.

For analysis we will look at  this simplified circuit of a 2x2 matrix design from this 
[post.](https://electronics.stackexchange.com/questions/159883/led-with-a-transistor-on-each-side)

![](https://github.com/TheSaturdayThing/TinkerPo/blob/main/images/4x4%20LED.png)

(note that the components shown are slightly different than the ones on the 16 x 8 board).
   
The column selection of [D1,D3], [D2,D4] is controlled by the Q1 and Q2 PNP bipolar junction transistors,  
and the row selection of [D1,D2], [D3,D4] is controlled by the Q3 and Q4 NPN bipolar junction transistors.

For switching the "high side" voltage of the circuit, we want to "turn on" a PNP transistor so that the channel from emitter to collector opens; this requires that the voltage on the base be lower than that on the emitter (i.e. the base-emitter junction is in "forward bias") and that the voltage on the base be higher than that on the collector (i.e. the base-collector junction is in "reverse bias").

![](https://github.com/TheSaturdayThing/TinkerPo/blob/main/images/pnp-transistor-explanation.png)

Since you also need to account for the internal emitter to base PN junction voltage drop of approximately 0.7 V, if the emitter is at 5.0V, the base needs to be at 4.3 V or less. In addition, the collector needs to be at a lower voltage relative to the base in order for current to flow from the emitter to collector.  
If the base voltage is higher than 4.3 V, than the transistor will be "off" and no current will flow from the emitter to the collector.

If we want to turn on Q1, we need to limit the current draw at the control pin using the R1 resistor. When grounding the control pin, the 100 ohm resistor shown will limit the current flow to (4.3 V - 0 V)/100 ohm = 0.043 amps.  
(Note that an Arduino Uno's GPIO pins can each only sink 40 mA, so a larger current limiting resistor would be needed for that application.)

For switching the "low side" grounding of the circuit, we want to "turn on" an NPN transistor .... [to be continued]

![](https://github.com/TheSaturdayThing/TinkerPo/blob/main/images/npn-transistor-explanation.png)