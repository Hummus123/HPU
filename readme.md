# Hannes Processing Unit - A custom GPU architecture using Rasberry Pis
## Johannes Hundt

(Don't forget to push code when you get back to school)

The code for both head and slave units. Files to be ran on slave tiles must be compiled using the included linker command file so as to
not overwrite the bootloader in flash memory. Overwriting any single bootloader will brick the tile, be careful!

Each slave is written to sequentially once synced, given a tile is inserted. The head knows the state of each of its 4 tile slots
so skipping tile slots is okay. 

Baud rate can be increased for faster communication and data exchange. There is hardware compatibility for SPI which would allow 
for more data lanes however this is not implemented in code.
