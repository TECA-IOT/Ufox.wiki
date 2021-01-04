# API

_Constructor_
* **`Ufox wisol;`** : declara  un objeto para comunicarse con el modulo wisol.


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
* **`void RST()`** reinicia o despierta al modulo al pulsar a tierra el pin de reset.

_poner el modulo a dormir_
* **`void SLEEP()`** pone el modulo en sueño profundo para ahorrar energía. 7uA son usados en este modo.  use `void RST()` para despertar el modulo.

_enviar datos / Uplinks_
* **`String SEND(uint32_t _dataint)`** recibe un entero de 32 bits, de da formato hexadecimal y lo transmite a la plataforma de sigfox.
* **`String SEND(String _datastr)`** recibe una cadena en formato hexadecimal (hasta 12 bytes) y la transmite a la plataforma de sigfox.

_solicitar datos / Downlinks_
* **`String SEND_RCV(uint32_t _dataint)`** recibe un entero de 32 bits, de da formato hexadecimal y lo transmite a la plataforma de sigfox, luego espera hasta 70 segundos por la respuesta del server/downlink y la devuelve como un String en hexadecimal.
* **`String SEND_RCV(String _datastr)`** recibe una cadena en formato hexadecimal (hasta 12 bytes) y la transmite a la plataforma de sigfox, luego espera hasta 70 segundos por la respuesta del server/downlink y la devuelve como un String en hexadecimal.