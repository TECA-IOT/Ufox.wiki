# API

_Constructor_
* **`Tiny<M,DBG>::Tiny(M *modulo,DBG *debug, uint8_t _rst_ws, bool _dbg)`** : this library make use of class templates to be able to work with many diferente types of Serial devices. it could use USART, UART, software serials and virtual serial ports for debuging and controlling the Wisol Module.
at declaration its necessary to especify the type of serial object that will be used for communication with the module and for debug in that order.

for example in using and Arduino Leonardo board, with the virtual serial port(USB) for debuging and the hadwareSerial on pins 0 and 1 for communication with the wisol module you need to declare:
`Tiny<HardwareSerial,Serial_> wisol(&Serial1,&Serial,12,true);`
or using a softwareSerial for the module:
`Tiny<SoftwareSerial,Serial_> wisol(&mySerial,&Serial,3,true);`
or even, just as an example, using the software serial for the moduel and the hardware serial for debug, although this is unpractical:
`Tiny<SoftwareSerial,HardwareSerial> wisol(&mySerial,&Serial1,3,true);`
more even, the other way around: softwareSerial for debug and hardwareSerial for the module:
`Tiny<HardwareSerial,SoftwareSerial> wisol(&Serial1,&mySerial,3,true);`
many examples are included.

_modo depuración (debug)_
* **`void debug(bool _dbg)`** : habilitar o des-habilitar la impresión de datos de depuración en cualquier momento.


_Ufox begin_
* **`void begin(uint16_t _baudio)`** la velocidad por defecto del wisol es de 9600. se pulsara el pin de reset.


_enviando comandos al modulo_
* **`String command(String _cmd)`** enviar un comando al modulo y esperar hasta 70 segundos por una respuesta. principalmente para uso interno de la librería.

_enviar comandos y recibir downlinks_
* **`String command2(String _cmd)`** enviar un comando al modulo y esperar hasta 70 segundos por una respuesta. principalmente para uso interno de la librería en casos de downlink (esperando respuestas del servidor).

_obtener numero de ID_
* **`String ID()`** devuelve el ID del modulo.

_obtener numero de PAC_
* **`String PAC()`** devuelve el PAC del modulo.

_obtener temperatura_
* **`uint16_t TEMP()`** devuelve la temperatura del modulo en celsius.

_voltaje de alimentacion del modulo_
* **`uint16_t VOLT()`** devuelve el voltaje de alimentación del modulo en mV.

_Resetar modulo_
* **`void RST()`** reinicio o despiesta al modulo al pulsar a tierra el pin de reset.

_poner el modulo a dormir_
* **`void SLEEP()`** pone el modulo en sueño profundo para ahorrar energia. 7uA son usados en este modo.  use `void RST()` para despertar el modulo.

_enviar datos / Uplinks_
* **`String SEND(uint32_t _dataint)`** recibe un entero de 32 bits, de da formato hexadecimal y lo transmite a la plataforma de sigfox.
* **`String SEND(String _datastr)`** recive an hexadecimal formatted string (up to 12 bytes) and transmit it to the sigfox plataform.

_solicitar datos / Downlinks_
* **`String SEND_RCV(uint32_t _dataint)`** recive an 32 bits integer, format it to hexadecimal and transmit it to the sigfox plataform, then wait up to 70 seconds for a downlink answer and return it as a hexadecima String.
* **`String SEND_RCV(String _datastr)`** recive an hexadecimal formatted string (up to 12 bytes) and transmit it to the sigfox plataform, then wait up to 70 seconds for a downlink answer and return it as a hexadecima String.