Seguimos esta guía: [Getting Started With the RAK811 LoRa Node](https://www.hackster.io/naresh-krish/getting-started-with-the-rak811-lora-node-67f157)

# Comunicación con Minicom:
* `sudo minicom -b 115200`
* Dentro de minicom
    * CTRL+E: eco local (para ver lo que se envía)
    * Para enviar un comando AT:
        * escribirlo (ej. `at+version`)
        * en vez de presionar enter, hacer CTRL+M, CTRL+J para enviarlo

# Comandos
* [Guía sencilla de comandos](http://wiskey.org/doku.php?id=wisnode_series:wisnode-lora)
* Ver [guía de comandos AT provista por RAKWireless](#guias-rak)
* Los códigos de respuesta (ej. `at+recv=3,0,0` o `ERROR-1`) están explicados en la guía de comandos AT del RAK811-N

## Join OTAA:
```
at+mode=0
at+set_config=dev_eui:[COMPLETAR]&app_eui:[COMPLETAR]&app_key:[COMPLETAR]
at+join=otaa
```
## Join ABP:
```
at+mode=0
at+set_config=dev_eui:[COMPLETAR]&dev_addr:[COMPLETAR]&nwks_key:[COMPLETAR]&apps_key:[COMPLETAR]
at+join=abp
```
## Send (hola mundo!):
```
at+send=0,2,686f6c61206d756e646f21
at+recv=2,0,0  /*unconfirmed mean tx success*/
```
## Receive (hola mundo!):
```
at+send=1,2,686f6c61206d756e646f21
at+recv=1,0,0  /*confirmed mean receive ack from gateway*/
```

<a name="guias-rak"/>

# Software y guías provistas por RAKWireless
* [Document download - RAKWireless](http://www.rakwireless.com/en/download)
    * RAK811-N -> Software Development
        * Guía de comandos AT
        * Guía para actualizar firmware
    * RAK811-N -> Tools
        * `CH340 Drive.rar`: driver necesario para conectar el RAK811-N a Windows por serial