la función estandar en lenguaje C "sprintf" permite formatear cadenas de texto, en este caso lo usaremos para formatear las variables en formato hexadecimal, también lo usaremos para empaquetar multiples variables y luego enviar los datos al modulo wisol.

```javascript
sprintf(char* buffer, char* CadenaFormato, object Valor);
/*           |             |                     \_ Lista de valores que se van a convertir en cadena
             |             \_ cadena con la máscara de los valores a convertir
             \_ Buffer donde devolveremos el resultado de los valores convertidos */
```

### modo se uso:
primero declaramos una buffer para el mensaje:

`char buff[40];`

### declaramos unas variables:
`int16_t a = 4576;`

`int8_t  b = 135;`

`float   c = -11.435;`

`long    d = 153000000;`

### usamos la funcion sprintf:
`sprintf(buff,"%04x%02x%08lx%08lx", a , b , c , d); ` 
* % significa que inserteramos una variable en esta parte del string
* 04 signifca que usaremos 4 caracteres. cada carecter cubre 4 bits. el 0 garantiza que se. el 0 garantiza que se usaran 4 caracteres, rellenando con ceros de ser necesario
* x significa ser formateado en hexadecimal y minusculas. X se puede usar para mayusculas
 
### podemos verificar el formato llamando a println:
`Serial.println(buff);`

### finalmente llamammos al objeto wisol:
`Serial.println(wisol.SEND(buff));`

### mas ejemplos:

**gps:**

`float flat, flon;//float=32bits=4bytes`

`gps.f_get_position(&flat, &flon, &age);`

`int16_t temperatura = wisol.TEMP();      //int=16bits=2bytes`

`uint16_t bateria = wisol.VOLT();         //int=16bits=2bytes`

`sprintf(buff,"%08lx%08lx%04x%04x",flat,flon,temperatura,bateria);`

**adc:**

`uint16_t  humedad_adc = analogRead(A0); //2bytes`

`int   h_r = map(humedad_adc, AirValue, WaterValue, 0, 100);`

`uint8_t   humedad_relativa = h_r;// 1 byte`

`int16_t temperatura_w = wisol.TEMP();     //int=16bits=2bytes`

`uint16_t bateria = wisol.VOLT();         //int=16bits=2bytes`

`//Total=7Bytes`

`sprintf(buff,"%04x%02x%04x%04x",humedad_adc,humedad_relativa,temperatura_w,bateria);`



**humedad:**

`uint8_t  humedad = dht.readHumidity();// varia entre 0% hasta 100% un byte es suficiente`

`int16_t temperatura_dht = dht.readTemperature()*10;//2bytes`

`int16_t temperatura_w = wisol.TEMP();     //int=16bits=2bytes`

`uint16_t bateria = wisol.VOLT();         //int=16bits=2bytes`

`//Total=7Bytes`

`sprintf(buff,"%02x%04x%04x%04x",humedad,temperatura_dht,temperatura_w,bateria);`

# EJEMPLO 

![](https://github.com/TECA-IOT/Ufox/blob/master/image/qwrw.PNG)


