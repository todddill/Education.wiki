Unless the power is disconnected, wires will always contain voltage (high or low) corresponding to 1s and 0s.  This can make it difficult to distinguish the beginning and end of packets.  This means senders and receivers must synchronize their internal clocks to a common bit rate.  Changes in voltage over time represent ones and zeros as shown below.

![](http://ptolemy.canisius.edu/~meyer/253/BOOK/ch23/GIFs/Fig23_2_1.gif)

Long sequences of 1s or 0s will result in constant voltage on the wire. When internal clocks for the sender and receiver get out of synch, they lose track of the frame boundaries.  One way to help remedy this is to artificially insert more transitions into the bit stream.  This can be done with a technique called bit stuffing. The transmitting circuitry counts 1s or 0s in a row and if there are too many, it inserts the an opposite bit. I
![](http://ptolemy.canisius.edu/~meyer/253/BOOK/ch23/GIFs/Fig23_2_4.gif)

[Serial transmission and data signaling ](http://ptolemy.canisius.edu/~meyer/253/BOOK/ch23/FULLPAGE/ch23-2.html)