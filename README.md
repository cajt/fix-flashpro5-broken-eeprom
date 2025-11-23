
Fix FlashPro5 with broken Eeprom
--------------------------------

This fixes a Microchip/Microsemi FlashPro5 with a bad EEPROM.
No need for a Windows machine, uses ftdi_eeprom under Linux.


- Install fdti_eeprom. There is a Debian and UBuntu package.
- sudo rmmod ftdi_sio
- sudo rmmod usbserial
- have only one FTDI-based Device connected.
- accept a this dislaimer: you might brick some hardware doing this. To the best of my knowledge: It was tried once and "only" worked once.
- sudo ftdi_eeprom --flash-eeprom fp5.conf  
- Un-Plug and re-plug the FP5
- VID/PID and Description shuold be fine now.



How we got to fp5.conf and output.bin?
--------------------------------------

The symtoms of a Flashpro5 with bad EEPROM content seems to be not entirely uncommon, see: https://forum.microchip.com/s/topic/a5C3l000000BsAQEA0/t393028 and https://forum.microchip.com/sfc/servlet.shepherd/document/download/069V4000002ZgpkIAC .

Usually one would fix it directly by using FT_prog, but for some reason the available Windows system would run FT_Prog, but would refuse to talk with the FTDI FT4232 in the FP5. 
Luckily FT_prog outputs a hexdump of the EEPROM content. We droped this via copy&paste into content.py and wrote it to output.bin.
The actual act of programming to the EEPROM connected to the FTDI Chip is done by ftdi_eeprom. 

See also:
https://github.com/dragonlock2/ftdi_dumps



