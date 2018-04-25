El SmartHuman es una placa que consiste en un módulo LoraWan RN2903 y un microcontrolador PIC18F26J50.

Además integra los sensores CCS811 y ENS210.

Es posible programar el dispositivo para que funcione de forma autónoma o (dependiendo del firmware cargado) usar un modo "manual" para enviar comandos directamente al RN2903.

Por el momento fallan los mensajes con confirmación contra TheThingsNetwork, si bien llegan al servidor, el ACK no es recibido por el SmartHuman.

Comandos para el RN2903
-----------------------

Para entrar al modo manual en el firmware por defecto:

1. Enviar `m\r\n`.
2. Si hay mucha demora vuelve al modo automático, para volver al modo manual (manteniendo los settings aparentemente) volver a enviar `m\r\n`.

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

Programación del PIC18F26J50
----------------------------

Pruebas:

```
MPLAB X 4.15 en Linux
XC8 v1.34

Compilación: Ok (pero versiones más nuevas de XC8 no soportan el MCU)
Upload con ChipKit3: Falla
Upload con ICD3: Falla
```

```
MPLAB v8.92 en Windows 7 SP1
XC ?

Compilación: No puedo ni importar el proyecto
Upload con ChipKit3: Falla
Upload con ICD3: Ok
```