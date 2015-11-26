Introduction
============
http://us.playstation.com/ps3/accessories/playstation-move-sharp-shooter-ps3.html

For a detailed technical description of the Move's EXT interface see the wiki page on [[Extension Devices]].

Configuration data
==================

    80 81 00 00 00 00 00 01 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    a0 02 01 01 02 a0 03 01 01 04 a0 04 01 01 03 a0
    05 01 01 05 a0 06 01 01 01 a0 07 01 04 2b 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00

For an interpretation of this data see the section about initialization and configuration of exension devices.

Protocol
========
The Sharp Shooter uses the slave address 0xA0 – the read/write bit is included as LSB, so the read address is 0xA1 and the write address is 0xA0. The Move sends single-byte feature queries to this address and receives single-byte responses that encode the Sharp Shooter's current button states. The Move sends 6 of these queries in a repeating pattern (the overall sequence repeating approximately every 11–13 ms).

The default responses are 0x00. But depending on which Sharp Shooter buttons are currently pressed, certain bits in the responses are set:

|          |      |      |      |      |      |      | Sharp Shooter button state |
|----------|------|------|------|------|------|------|----------------------------|
| Query    | 0x02 | 0x03 | 0x04 | 0x05 | 0x06 | 0x07 |                            |
| Response |      |      |      |      |      | 0x01 | *Weapon 1* selected        |
| Response |      |      |      |      |      | 0x02 | *Weapon 2* selected        |
| Response |      |      |      |      |      | 0x04 | *Weapon 3* selected        |
| Response |      |      |      |      |      | 0x80 | *Reload* button pressed    |
| Response | 0x08 |      | 0x40 |      |      |      | *Move* button pressed      |
| Response | 0x10 | 0xFF | 0x80 | 0xFF |      | 0x40 | *Trigger* button pressed   |
| Response |      |      |      |      | 0x10 |      | *Triangle* button pressed  |
| Response |      |      |      |      | 0x80 |      | *Square* button pressed    |

Accessing the values
====================
In order to make the Sharp Shooter's button state available via Bluetooth, these values are mapped to specific positions in the Move controller's [[Input Report]]. The following offsets are referring to the Input Report.

Note that the Sharp Shooter's pump-action grip is connected to the Move's T button. See the *Trigger* button's description below for more details.

Detecting the device
--------------------
Plugging the Sharp Shooter into the EXT socket sets bit 0x10 at offset 0x04. Unplugging clears it again.

Weapon selection
----------------
The selected weapon is mapped to a single byte at offset 0x2C using the same bit mask as in the I²C communication (see table above).

Reload button
-------------
*Pressing* the Reload button sets bit 0x80 at offset 0x2C.

Move button
-----------
Pressing the *Move* button has the same effect as pressing the Move controller's Move button, i.e. both sources cannot be distinguished.

Trigger
-------
Pulling the *Trigger* sets the bit 0x40 at offset 0x2C. Additionally it sets the T button values and T button bits in the Input Report just as fully depressing the Move controller's T button.

Pulling the pump-action grip has exactly the same effect as pressing the Move controller's T button, i.e. both sources cannot be distinguished. Note that in this case the additional bit 0x40 at offset 0x2C is not set, which makes it possible to distinguish between pulling the Trigger and pulling the pump-action grip.

Triangle and Square buttons
---------------------------
Pressing the *Triangle* or the *Square* button has the same effect as pressing the Move controller's corresponding button, i.e. both sources cannot be distinguished.

Hardware
========
For the EXT interface's pinout and description see [[Extension Devices#Hardware | Extension-Devices#hardware]].

![](http://wiki.moveonpc.googlecode.com/git/sharpshooter_board_top.jpg)  
*Sharp Shooter board, top side*

![](http://wiki.moveonpc.googlecode.com/git/sharpshooter_board_bottom_labeled.jpg)  
*Sharp Shooter board, bottom side (with test pads subsequently labeled, see schematic below)*

Resources
=========
[Sharp Shooter Board schematic as PDF](http://wiki.moveonpc.googlecode.com/git/sharpshooter_board_schematic.pdf)