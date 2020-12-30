
float   c = -11.34563;
la funcion standar en lenguaje C "sprintf" permite formatear cadenas de texto, en este caso lo usaremos para formatear las variables en formato hexadecimal, para luego enviar los datos al modulo wisol.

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
* 04 signifca que usaremos 4 caracteres. cada carecter cubre 4 bits. el 0 garantiza que se. el 0 garantiza que se usaran 4 caracteres, rellenando con ceros de ser necesarion ser formateado en hexadeciman y minusculas. X se puede usar para mayusculas
 
### podemos verificar el formato llamando a println:
`Serial.println(buff);`

### finalmente llamammos al objeto wisol:
`Serial.println(wisol.SEND(buff));`

### mas ejemplos:



