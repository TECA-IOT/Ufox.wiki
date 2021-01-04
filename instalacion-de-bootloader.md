todas las tarjetas de desarrollo Ufox vienen con el bootloader pre-instalado. en caso de ser necesario se puede reinstalar el bootloader.

### hardware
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
todos los programadores usan 6 cables para quemar o flashear los chips atmega32u4 que es el micro-controlador principal del Ufox. realice las conexiones según la siguiente lista:

1. programador MOSI --> Ufox pin 16
1. programador MISO --> Ufox pin 14
1. programador SCLK --> Ufox pin 15
1. programador RST  --> Ufox pin RST
1. programador GND  --> Ufox cualquiera de los GND
1. programador 5v   --> Ufox pin Vin


### procedimiento (burn bootloader)
Ufox esta basada en Arduino Leonardo, por lo tanto debemos instalar el bootloader de Leonardo.

1. seleccionamos como objetivo la tarjeta Leonardo: `TOOLS>BOARDS>AVR>Arduino Leonardo`  o `herramientas>tarjetas>avr>Arduino Leonardo`
1. seleccionamos el tipo de programador `TOOLS>PROGRAMMER>nombre_del_programador` o `herramientas>programador>nombre_del_programador`. _si se esta usando otro Ufox o un Leonardo como programador elegir Arduino as ISP (Atmega32u4)_
1. flashear `TOOLS>BURN BOOTLOADER` o `herramientas>quemar bootloader`
1. el proceso puede durar un minuto o dos.
1. conectar el Ufox por USB al ordenador y comprobar que sea reconocido como un dispositivo serial.

### mas informacion:

* https://www.arduino.cc/en/pmwiki.php?n=Tutorial/ArduinoISP
