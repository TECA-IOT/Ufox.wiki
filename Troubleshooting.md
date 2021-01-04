### mi Ufox no responde después de ponerlo en DeepSleep
si en tu scketch usaste la libreria LowPower y pusiste el Ufox en modo deeepsleep apenas iniciar el programa es posible que al conectarlo al puerto USB no sea reconocido por la computadora. en este caso descarga un scketch diferente, por ejemplo un blink con el ufox conectado al puerto y cuando la descarga del programa inicie veras el mensaje:

`PORTS {} / {} => {}`

`PORTS {} / {} => {}`

`PORTS {} / {} => {}`

`PORTS {} / {} => {}`

significa que esta buscando un dispositivo arduino. de inmediato presione el botón de reset en el Ufox.
puede que necesite intentarlo un par de veces para darle el timing correcto. una ves instalado el nuevo scketch el Ufox volverá a su comportamiento habitual.