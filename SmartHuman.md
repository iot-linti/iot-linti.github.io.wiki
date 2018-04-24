El SmartHuman es una placa que consiste en un módulo LoraWan RN2903 y un microcontrolador PIC18F26J50.

Además integra los sensores CCS811 y ENS210.

Es posible programar el dispositivo para que funcione de forma autónoma o (dependiendo del firmware cargado) usar un modo "manual" para enviar comandos directamente al RN2903.

Comandos para el RN2903
-----------------------

Ejemplo de join OTAA enviando primero un mensaje sin confirmación y luego uno con confirmación. Los mensajes se codifican en hexadecimal y en este caso ambos se envían por el port 1.

```
mac set ch status 0 on
...
mac set ch status 8 off
...

mac set deveui AAAAAAAAAAAAAAAA
mac set appeui AAAAAAAAAAAAAAAA
mac set appkey AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
mac join otaa

mac tx uncnf 1 acacac
mac tx cnf 1 acacac
```