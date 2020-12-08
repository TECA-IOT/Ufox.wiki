# API
## Ufox LIB

# API

_Constructor_
* **`Ufox::Ufox()`**
* **`Ufox::Ufox(bool _dbg,uint8_t _rst_ws)`**  En caso requiera inicializar con modo depuración de modem
Ejemplo: Ufox wisol; 
         Ufox wisol(true,12);

_debug mode_
* **`void debug(bool _dbg)`** : enable or disable the debug prints at any time.


_Tiny begin_
* **`void begin(uint16_t _baudio)`** the default baud rate for the wisol its 9600. reset will be pulsed.


_sending commands_
* **`String command(String _cmd)`** send a command to the module and wait for an answer up to 7 seconds. mostly for intrenal use.

_sending commands and getting downlinks_
* **`String command2(String _cmd)`** send a command to the module and wait for an answer up to 70 seconds. mostly for intrenal use in dowlinks.

_get ID number_
* **`String ID()`** return the module's ID.

_get PAC number_
* **`String PAC()`** return the module's PAC.

_get temperature_
* **`uint16_t TEMP()`** return the module's temperature in celcius.

_get module's supply voltage_
* **`uint16_t VOLT()`** return the module's supply voltage in mV.

_Reset the module_
* **`void RST()`** reboot or wakeup the module by pulsing the reset pin.

_put in deep sleep_
* **`void SLEEP()`** put the module in deep sleep mode to save energy. 7uA are drawn in this mode. use `void RST()` to wake it up again.

_send Uplinks_
* **`String SEND(uint32_t _dataint)`** recive an 32 bits integer, format it to hexadecimal and transmit it to the sigfox plataform.
* **`String SEND(String _datastr)`** recive an hexadecimal formatted string (up to 12 bytes) and transmit it to the sigfox plataform.

_query for Downlinks_
* **`String SEND_RCV(uint32_t _dataint)`** recive an 32 bits integer, format it to hexadecimal and transmit it to the sigfox plataform, then wait up to 70 seconds for a downlink answer and return it as a hexadecima String.
* **`String SEND_RCV(String _datastr)`** recive an hexadecimal formatted string (up to 12 bytes) and transmit it to the sigfox plataform, then wait up to 70 seconds for a downlink answer and return it as a hexadecima String.

## License

This code is released under the Apache 2.0 License.