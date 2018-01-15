Versiones
---------

IBM LMIC fue originalmente desarrollado para MCUs STM32. Por lo que las versiones para Arduino son ports no oficiales de esta biblioteca.

El port más estable y que usamos en todas las pruebas exitosas es https://github.com/matthijskooijman/arduino-lmic.git. Esa version es la que se encuentra disponible a través del library manager de Arduino.

Configuraciones
---------------

En Argentina se utiliza el [frequency plan](https://www.thethingsnetwork.org/wiki/LoRaWAN/Frequencies/By-Country) 915Mhz de USA. Sin embargo para probar los nodos con gateways de Yeap! usaremos el [frequency plan de Australia](https://www.thethingsnetwork.org/wiki/LoRaWAN/Frequencies/Frequency-Plans) (no de la forma especificada por TheThingsNetwork sino como se especifica en la documentación de LoRa Alliance, a partir de 915.2Mhz) que es soportado por las mismas radios, pero utiliza la mitad del rango disponible en la norma de USA.

La forma de configurar Arduino LMIC para utilizar 915Mhz y además la norma Australiana es modificar los fuentes de la biblioteca. Las subbandas en cambio se pueden configurar en el sketch Arduino, Yeap! utiliza las subbandas 0 y 3 (contando desde 0).

### Configurar Arduino LMIC para la norma de USA

Editar `~/Arduino/libraries/arduino-lmic/src/lmic/config.h` cambiando
```c
#define CFG_eu868 1
//#define CFG_us915 1
``
por
```c
//#define CFG_eu868 1
#define CFG_us915 1
``
### Configurar Arduino LMIC para la norma Australiana (solo funciona en modo ABP aparentemente)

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
