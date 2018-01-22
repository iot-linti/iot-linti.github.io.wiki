Versiones
---------

IBM LMIC fue originalmente desarrollado para MCUs STM32. Por lo que las versiones para Arduino son ports no oficiales de esta biblioteca.

El port más estable y que usamos en todas las pruebas exitosas es https://github.com/matthijskooijman/arduino-lmic.git. Esa version es la que se encuentra disponible a través del library manager de Arduino.

Hardware utilizado en las pruebas:
- ESP12E/ESP12S con módulos RFM95w
- NodeMCU con [módulo RFM95w + breakout con levelshifter de Adafruit](https://www.adafruit.com/product/3072)
- [Feather32u4 RFM95w LoRa Radio](https://www.adafruit.com/product/3078)

Configuraciones
---------------

En Argentina se utiliza el [frequency plan](https://www.thethingsnetwork.org/wiki/LoRaWAN/Frequencies/By-Country) 915Mhz de USA. Sin embargo para probar los nodos con gateways de Yeap! usaremos el [frequency plan de Australia](https://www.thethingsnetwork.org/wiki/LoRaWAN/Frequencies/Frequency-Plans) (no de la forma especificada por TheThingsNetwork sino como se especifica en la documentación de LoRa Alliance, a partir de 915.2Mhz) que es soportado por las mismas radios, pero utiliza la mitad del rango disponible en la norma de USA.

La forma de configurar Arduino LMIC para utilizar 915Mhz y además la norma Australiana es modificar los fuentes de la biblioteca. Las subbandas en cambio se pueden configurar en el sketch Arduino, Yeap! utiliza las subbandas 0 y 3 (contando desde 0).

### Configurar Arduino LMIC para la norma de USA

Editar `~/Arduino/libraries/arduino-lmic/src/lmic/config.h` cambiando
```c
#define CFG_eu868 1
//#define CFG_us915 1
```
por

```c
//#define CFG_eu868 1
#define CFG_us915 1
```

### Configurar Arduino LMIC para la norma Australiana ([solo funciona en modo ABP aparentemente](http://wiki.dragino.com/index.php?title=Connect_to_TTN))

Realizar la modificación anterior en `config.h` y luego editar `~/Arduino/libraries/arduino-lmic/src/lmic/lorabase.h` cambiando

```c
 // Default frequency plan for US 915MHz
enum {  US915_125kHz_UPFBASE = 902300000,
        US915_125kHz_UPFSTEP =    200000,
        US915_500kHz_UPFBASE = 903000000,
        US915_500kHz_UPFSTEP =   1600000,
        US915_500kHz_DNFBASE = 923300000,
        US915_500kHz_DNFSTEP =    600000
 };
enum { US915_FREQ_MIN = 902000000,
       US915_FREQ_MAX = 928000000 };
```

por

```c
 // Default frequency plan for US 915MHz
enum {  US915_125kHz_UPFBASE = 915200000,
        US915_125kHz_UPFSTEP =    200000,
        US915_500kHz_UPFBASE = 915900000,
        US915_500kHz_UPFSTEP =   1600000,
        US915_500kHz_DNFBASE = 923300000,
        US915_500kHz_DNFSTEP =    600000
 };
enum { US915_FREQ_MIN = 915000000,
       US915_FREQ_MAX = 928000000 };
```

Fuente: https://github.com/tpet93/lmic-Arduino-Australia/commit/2bc8584850e4ca39723d2288ac8448ff5e7fc7d5

Software
--------

En general es recomendable descargar la última versión de Arduino desde el sitio oficial para evitar las versiones viejas que se encuentran en los repositorios de algunas distribuciones de GNU/Linux.

Buscar LMIC con el Library Manager e instalarlo (de forma alternativa [clonar desde github](https://github.com/matthijskooijman/arduino-lmic.git)).

En las preferencias del IDE Arduino, agregar la URL de la placa a utilizar en "Gestor de URLs de Tarjetas Adicionales". Por ejemplo para soportar tanto placas basadas en ESP8266 como el Feather 32u4 agregar:
```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
```
Instalar el soporte para las placas en el Board Manager.

### Sobre el Feather32u4

Si bien el IDE Arduino soporta el AtMega 32u4 presente en la placa Feather 32u4 (es el mismo MCU que usa el Arduino Leonardo), es recomendable instalar el soporte para la placa oficial de Adafruit y utilizar la definición específica para esta flaca. De otra manera pueden haber problemas al programar la placa o utilizar la interfaz serial (serial por USB) de la misma.

Sí el IDE da error de permisos a la hora de programar la placa agregar el siguiente archivo para establecer los permisos del dispositivo, en "GROUP" poner algún grupo al que pertenezca el usuario actual.

/etc/udev/rules.d/00-feather32u4.rules

```
SUBSYSTEM=="usb", ATTRS{idVendor}=="239a", ATTRS{idProduct}=="000c", GROUP="dialout", MODE:="0660"
```

Conexión del módulo
-------------------

### Feather 32u4 Lora

La mayoría de los contactos necesarios se encuentran ya conectados internamente en la placa, excepto DIO1 que será necesario para utilizar LMIC en modo LoraWan. Sin embargo DIO1 se encuentra expuesto en la placa con el nombre IO1, por lo que es posible soldar un cable que lo conecte con algún GPIO del MCU.

En el resto de la guía asumiremos que DIO1 se encuentra soldado con el GPIO D6 del Feather 32u4.

En el reverso de la placa Feather 32u4 se puede encontrar un texto con las conexiones, asumiendo un cable soldado entre DIO1 y D6 las conexiones serían (sin contar SPI):

| Feather | RFM95w |
|---------|--------|
| 7       | DIO0   |
| 6       | DIO1   |
| 8       | NSS    |
| 4       | Reset  |

Al usar este esquema de conexiones la variable lmic_pins del sketch debe quedar de la siguiente forma:

```c
// Pin mapping
const lmic_pinmap lmic_pins = {
    .nss = 8,
    .rxtx = LMIC_UNUSED_PIN,
    .rst = 4,
    .dio = {7, 6, LMIC_UNUSED_PIN},
};
```

### ESP8266

En el caso de ESP8266 es necesario realizar todas las conexiones, los 3 pines de SPI (HSPI pines 12, 13 y 14), 2 pines para DIO0 y DIO1, y un pin para NSS. Reset puede quedar flotando sin problemas

Es importante no usar pines con pull-ups/pull-downs para DIO0 y DIO1 ya que esto parece afectar el funcionamiento. Por lo que no es recomendable usar los pines 0, 2 y 15 para DIO0 y DIO1.

En esta guía asumiremos que los ESP8266 se encuentran conectados al RFM95w de la siguiente forma:

| ESP8266 | RFM95w |
|---------|--------|
| 4       | DIO0   |
| 5       | DIO1   |
| 12      | MISO   |
| 13      | MOSI   |
| 14      | CLK    |
| 15      | NSS    |
| No con. | Reset  |

Al usar este esquema de conexiones la variable lmic_pins del sketch debe quedar de la siguiente forma:

```c
// Pin mapping
const lmic_pinmap lmic_pins = {
    .nss = 15,
    .rxtx = LMIC_UNUSED_PIN,
    .rst = LMIC_UNUSED_PIN,
    .dio = {4, 5, LMIC_UNUSED_PIN},
};
```

Mensajes de Debug
-----------------

En el archivo `~/Arduino/libraries/arduino-lmic/src/lmic/config.h` es posible configurar el nivel de debug, por defecto es 0, pero puede valer 1 o 2.

```c
#define LMIC_DEBUG_LEVEL 2

#ifdef ARDUINO_AVR_FEATHER32U4
#define LMIC_PRINTF_TO Serial
#endif
```

Las últimas 3 líneas permiten ver la salida de debug en la placa Feather 32u4 (debería aplicar a otros AVRs cambiando la condición del `#ifdef`).

Serial.print
------------

En el caso del Feather 32u4, para poder utilizar `Serial.print*` es necesario poner luego de `Serial.begin(...)`:

```c
while (!Serial); // Esto demora la ejecución del programa hasta que se conecte una terminal a este
                 // puerto serie. No usar en producción!!!!!!
```

Configuración de pruebas
------------------------

A fin de ser consistente en las pruebas y que los equipos envíen datos a todos los gateways disponibles se recomienda el siguiente procedimiento:

- Registrar el dispositivo en [TheThingsNetwork](https://console.thethingsnetwork.org), TTN proveerá identificadores y claves para el dispositivo.
- Utilizar estos mismos datos en el dashboard de [OrbiWAN](https://www.orbiwise.com/solutions/orbiwan).
- Configurar estos datos en los dispositivos. Tener en cuenta el endiannes al copiar los arreglos al ejemplo de LMIC, para el ejemplo de ABP copiar con MSB, para OTAA todo en LSB excepto la APPKEY.

Observaciones:

- Hasta el momento no se pudo hacer funcionar OTAA, solo funciona ABP.
- Hasta el momento no se pudo hacer funcionar el downlink (tanto en TTN como con OrbiWAN).

### Modificaciones al ejemplo de ABP

Modificar los pines dependiendo del dispositivo como se indica más arriba, cambiar las claves e identificador del dipositivo y cambiar:

```c
LMIC_selectSubBand(1);
```

por:

```c
LMIC_selectSubBand(0);
```

en la función `setup()` del ejemplo.

## Pruebas con OTAA

Ver [Arduino-LMIC---Puebas-con-OTAA](Arduino-LMIC---Puebas-con-OTAA).