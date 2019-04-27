**3x3 LED DANCE FLOOR**

**Topography** - The topography used is an 'S' shaped figure with shift registers and logic gates at each block. The information is sent from the FPGA to the first block and then from the first to the second block. This continues until the information reaches the final block. The information belonging to the last block will be sent first and the first block's information will be sent last causing synchronization. 
(cost) (what about the wires)

**Protocol** - The protocol used would be SPI so that clock and data could both be sent to each register. The logic gates would be used to determine if the information is meant for that section. Then, the information is sent on to the next block and tested there. Each set of information is made up of 11 bits (8 bits for location and 3 bits to determine the color).

**How Fast** - (how fast does it sync the picture

**Syncing the Picture** - 

**Total Cost** - FPGA ($20) , nine 8-bit shift registers ($9) , nine 4-bit shift registers ($4.50) , 

