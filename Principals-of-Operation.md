In the LED Matrix board, the display elements are arranged in 8 rows and 16 columns to form an 8x16 matrix.  
A single LED can be identified by its row and column number.

For analysis we will look at  this simplified circuit of a 2x2 matrix design from this 
[post.](https://electronics.stackexchange.com/questions/159883/led-with-a-transistor-on-each-side)

![](https://github.com/TheSaturdayThing/TinkerPo/blob/main/images/4x4%20LED.png)

(note that the components shown are slightly different than the ones on the 16 x 8 board).
   
The column selection of [D1,D3], [D2,D4] is controlled by the Q1 and Q2 PNP bipolar junction transistors,  
and the row selection of [D1,D2], [D3,D4] is controlled by the Q3 and Q4 NPN bipolar junction transistors.

To "turn on" a PNP transistor so that the channel from emitter to collector opens, you need to have the voltage on the base lower than that on the emitter (i.e. the base-emitter junction is in "forward bias") and the voltage on the base must be higher than that on the collector (i.e. the base-collector junction is in "reverse bias").

![](https://github.com/TheSaturdayThing/TinkerPo/blob/main/images/pnp-transistor-explanation.png)

Since you also need to account for the internal emitter to base PN junction voltage drop of approximately 0.7V, if the emitter is at 5.0V, the base needs to be at 4.3V or less. In addition, the collector needs to be at a lower voltage relative to the base in order for current to flow from the emitter to collector.  
If the base voltage is higher than 4.3V, than the transistor will be "off" and no current will flow from the emitter to the collector.
