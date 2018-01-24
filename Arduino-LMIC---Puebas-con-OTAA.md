Disclaimer: OTAA aún no funciona de forma estable con estas modificaciones.

Cómo limitar la cantidad de canales usados
------------------------------------------

LMIC no negocia qué canales usar en base a los soportados por los gateways, por lo que intentará usar todos los canales habilitados (perdiendo así paquetes si no hay gateways escuchando en los mismos).

Al igual que en ABP, es posible habilitar y deshabilitar canales y subbandas. Por ejemplo el ejemplo de OTAA incluido en con LMIC para Arduino puede modificarse para usar solamente los canales 0 al 7 y 64 agregando lo siguiente al setup, luego de `LMIC_reset();`:

```c
    LMIC_selectSubBand(0);
    for (int i = 64; i < 72; i++){
      LMIC_disableChannel(i);
    }
    LMIC_enableChannel(64);
```

Lamentablemente esto no aplica al procedimiento de JOIN, pero es posible restringir también los canales del JOIN emparchando la biblioteca:

```patch
diff --git a/src/lmic/lmic.c b/src/lmic/lmic.c
index 3802028..6aa0b16 100644
--- a/src/lmic/lmic.c
+++ b/src/lmic/lmic.c
@@ -902,10 +906,11 @@ static ostime_t nextJoinState (void) {
     //
     u1_t failed = 0;
     if( LMIC.datarate != DR_SF8C ) {
-        LMIC.txChnl = 64+(LMIC.txChnl&7);
+        // FIXME
+        LMIC.txChnl = 64;
         setDrJoin(DRCHG_SET, DR_SF8C);
     } else {
-        LMIC.txChnl = os_getRndU1() & 0x3F;
+        LMIC.txChnl = (os_getRndU1() & 0x3F) % 8;
         s1_t dr = DR_SF7 - ++LMIC.txCnt;
         if( dr < DR_SF10 ) {
             dr = DR_SF10;
```

Posible problema con AES
------------------------

La implementación de descifrado con AES para procesar los JOIN ACCEPT [parece tener problemas](https://www.thethingsnetwork.org/forum/t/lmic-1-51-fitting-in-arduino-atmega-328/1239/24), incluso luego de las modificaciones del autor, `aes_encrypt()` requiere que el tamaño del argumento enviado sea múltiplo de 16 bytes (de otra manera escribirá en otras áreas de memoria).

Cómo la única invocación a `aes_encrypt()` es `aes_encrypt(LMIC.frame+1, dlen-1)` en `lmic.c`, hay que asegurarse que el tamaño de `LMIC.frame` menos uno sea múltiplo de 16 bytes.

IMPORTANTE: No confundir `MAX_LEN_FRAME` con `MAX_FRAME_LEN`, este último valor enumerativo es código muerto.

```patch
diff --git a/src/lmic/lorabase.h b/src/lmic/lorabase.h
index bd53eb9..2eb9f6a 100644
--- a/src/lmic/lorabase.h
+++ b/src/lmic/lorabase.h
@@ -37,7 +37,7 @@ enum { DR_PAGE_US915 = 0x10 };
 
 // Global maximum frame length
 enum { STD_PREAMBLE_LEN  =  8 };
-enum { MAX_LEN_FRAME     = 64 };
+enum { MAX_LEN_FRAME     = 65 };
 enum { LEN_DEVNONCE      =  2 };
 enum { LEN_ARTNONCE      =  3 };
 enum { LEN_NETID         =  3 };
```

Esto parece funcionar en el esp8266 teniendo mejores tiempos de JOIN pero no se observan diferencias en el feather 32u4.

Estado al 24/01/2019
--------------------

Los ESP8266 hacen JOIN por OTAA y transmiten paquetes sin las modificaciones anteriores, el JOIN ser realiza en pocos segundos (5-10seg aprox). Los paquetes se transmiten sin pérdida, excepto que el nodo reciba el MCOMMAND 0x03 indicándole que se cambie de subbanda, en ese caso se pasa a la subbanda 1 y canal 65 para uplink a 500kHz. Esto coincide con el frequency plan de TTN para Australia.

Modificando tamaño de frames a 65bytes por el posible problema de AES y limitando los canales disponibles al hacer JOIN, no hace diferencia en el tiempo de JOIN ni fiabilidad de la transmisión.

Conclusiones:
- Sería posible transmitir a ambos GW por ABP. Pero no por OTAA, no solo porque usan distintas subbandas, sino porque después de hacer JOIN con un GW, el nodo sólo enviaría a ese GW.
- Al menos con los ESP8266 el posible bug de AES parece no afectar.
- Al menos con los ESP8266 limitar la cantidad de canales al hacer JOIN parece no afectar.
- El GW puede cambiar la subbanda de los devices de acuerdo al frequency plan (al menos en OTAA), pero esto no siempre sucede? o a veces el GW le manda que siga en la subbanda 0?.

Pruebas futuras:
- Probar lo mismo con Feathers 32u4, en una prueba breve nunca terminan el JOIN si bien TTN recibe datos.
- Ver si cuando no cambia de subbanda es porque se pierde algún dato, o es porque el GW indica que siga en la 0.
- Ver si en ABP se efectúan estos cambios de subbanda.
- Probar no limitar los canales de comunicación en el sketch para OTAA (dado que se recibe el MCOMMAND 0x03 configurando nuevos canales debería ser lo mismo ponerlo o no).

Consideraciones:
- Quizá convenga en las pruebas usar hasta 4 dispositivos: uno para cada gateway y por cada método de compartición de claves.
