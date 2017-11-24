RadioHead es una biblioteca para Arduino que permite utilizar diferentes módulos de radio con una API consistente.

Cuenta con "drivers" que permiten utilizar los distintos módulos (cómo los SX1276, nrf24, etc...) y "managers" que permiten enviar datagramas con distintas características:

>     RHDatagram Addressed, unreliable variable length messages, with optional broadcast facilities.
>     RHReliableDatagram Addressed, reliable, retransmitted, acknowledged variable length messages.
>     RHRouter Multi-hop delivery from source node to destination node via 0 or more intermediate nodes, with manual routing.
>     RHMesh Multi-hop delivery with automatic route discovery and rediscovery.

Debido a que no todas las versiones soportan las plataformas de prueba, usamos 2 forks distintos con módulos Lora:
* https://github.com/adafruit/RadioHead -> Lo utilizamos con un ESP8266 y un SX1276
* https://github.com/hallard/RadioHead -> Lo utilizamos en una RaspberryPI con un SX1272 (fue necesario modificar la biblioteca para soportar este módulo, ya que por defecto soporta el SX1276 - https://github.com/fernandolopez/RadioHead-SBC/tree/feature_sx1272)

## Links
* [Sitio oficial](http://www.airspayce.com/mikem/arduino/RadioHead/)