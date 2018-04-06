Hardware:
* NodeMCU con ESP-12F

| MODULE        | ARCH | MCU      | CPU FREQ | CORES | RAM       | Flash | Flash is external|Crypto hardware|
|---------------|------|----------|----------|-------|-----------|-------|------------------|---------------|
|NodeMCU ESP-12F|xtensa|ESP8266-EX|80Mhz     |1      |32KB + 80KB|4MB    |yes               |no             |

DNS Like payloads on HTTPS
--------------------------


Estado del soporte TLS en ESP8266-Arduino
-----------------------------------------

Para TLS utiliza axTLS. axTLS soporta verificación de fingerprints y el almacenamiento de root certificates.

@igrr sugiere como posibilidad implementar un mecanismo para almacenar certificados de forma que no ocupen demasiada memoria (igrr/axtls-esp8266#44).

También comenta la posibilidad de resolver los problemas de renovaciones de certificados al verificar fingerprints usando SPKI (igrr/axtls-esp8266#31).

> With this in mind, for each root certificate we need about (RSAkeySize/8 + 30) bytes of storage. SHA-1 hashes of authorityKeyIdentifiers can be stored in a heap structure in program memory (PROGMEM), making RAM overhead essentially zero. Limiting the number of root certificates in the store to ~20 most common ones we can keep the program memory cost small, and provide good out of the box experience for users at the same time.

Sobre client side certificates y validación usando certificados de CA igrr/esp8266#1937

Otras alternativas con TLS para ESP8266
-----------------------------------------

* axTLS sin Arduino: https://github.com/slaff/Sming
* LUA: https://hackaday.com/2017/06/20/practical-iot-cryptography-on-the-espressif-esp8266/

Otras alternativas para esp8266
-------------------------------

Hay ports de mbedTLS para el SDK de ESP8266 (NON OS y RTOS)

* https://github.com/dunkelstern/mbedtls-esp8266
* https://github.com/espressif/esp8266-nonos-sample-code/tree/master/04Protocal/mbedtls
* https://sp-axio.github.io/2017/11/28/How-to-use-mbedtls-with-ESP8266.html

Otras alternativas
------------------

Usar 