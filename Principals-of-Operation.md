In the LED Matrix board, the display elements are arranged in 8 rows and 16 columns to form an 8x16 matrix.  
A single LED can be identified by its row and column number.

For analysis we will look at  this simplified circuit of a 2x2 matrix design from this 
[post.](https://electronics.stackexchange.com/questions/159883/led-with-a-transistor-on-each-side)

![](https://github.com/TheSaturdayThing/TinkerPo/blob/main/images/4x4%20LED.png)

(note that the components shown are slightly different than the ones on the 16 x 8 board).
   
The column selection of [D1,D3], [D2,D4] is controlled by the Q1 and Q2 PNP transistors,  
and the row selection of [D1,D2], [D3,D4] is controlled by the Q3 and Q4 NPN transistors.

In order for a PNP transistor to turn "on", its base must be at a voltage lower than its emitter so that a current will flow.
