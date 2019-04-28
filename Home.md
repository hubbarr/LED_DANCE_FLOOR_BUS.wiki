Welcome to the LED_DANCE_FLOOR_BUS wiki!

# Problem Statement
* Need to communicate bits between FPGA and LED lights in a dance floor. 
* Propagation and interference are issues.

## Topology of LED and FPGA layout
* Decided upon a ring topology.
* A ring topology will allow us to connect the LEDs in the shortest possible path allowing helping to alleviate propagation issues the FPGA might have. 

## Interference
* In order to minimize interference we will use a twisted wire pair between our LED panels. 
* This method is used in ethernet to transmit large quantities of data long distances so it will also work for our needs as well. 

## Synchronization
* In order to synchronize out LEDs we can reverse the order in which we load in the bits. We can put the bits for the last LED panel first and the first LED panel last. 
* When the bit string reaches the last panel the first panel should be receiving its bits at the same time. 
