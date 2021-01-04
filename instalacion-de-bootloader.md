todas las tarjetas de desarrollo Ufox vienen con el bootloader pre-instalado. en caso de ser necesario se puede reinstalar el bootloader.

para instalar el bootloader necesitamos cualquiera de las siguientes herramientas para flashear el dispositivo:

* un Arduino configurado como programador https://www.arduino.cc/en/pmwiki.php?n=Tutorial/ArduinoISP
* un segundo Ufox configurado como programador https://www.arduino.cc/en/pmwiki.php?n=Tutorial/ArduinoISP
* usbASP
* AVRisp
* USBTinyISP
* BusPirate configurado como ISP
* Atmel-ICE
* AtmelJTAG

### conexiones
### procedimiento (burn bootloader)
1. seleccionamos como objetivo la tarjeta Leonardo TOOLS>BOARDS>AVR>Arduino Leonardo  o herramientas>tarjetas>avr>leonardo
1. seleccionamos el tipo de programador TOOLS>PROGRAMMER>nombre_del_programador o herramientas>programador>nombre_del_programador. si se esta usando otro Ufox o un Leonardo como programador elegir Arduino as ISP (Atmega32u4)
1. flashear TOOLS>BURN BOOTLOADER o herramientas>quemar bootloader
1. el proceso puede durar un minuto o dos.

