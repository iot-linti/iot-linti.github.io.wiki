# Nodo LoRa con RFM95W (Adafruit) y NodeMCU

## Conexiones

| RFM95W | NodeMCU |
|--------|---------|
| VIN | 3V3 |
| GND | GND |
| EN | - |
| G0 | D2 (GPIO4) |
| SCK | D5 (GPIO14) |
| MISO | D6 (GPIO12) |
| MOSI | D7 (GPIO13) |
| CS | D8 (GPIO15) |
| RST | - |
| G1 | D1 (GPIO5) |

## "Hello world!" con The Things Network

* abrir Arduino IDE
* bajar librería LMIC
* abrir ejemplo ttn-otaa.ino
* ir a https://console.thethingsnetwork.org/applications/linti-application/devices/prueba-otaa y cambiar DEV_EUI, APP_EUI y APP_KEY en ttn-otaa.ino
	* hacer click en el botón <>
	* para DEV_EUI y APP_EUI, copiarlos como lsb
	* para APP_KEY, copiarlo como msb
* cambiar esta parte del código:
```
// Pin mapping
const lmic_pinmap lmic_pins = {
    .nss = 15,
    .rxtx = LMIC_UNUSED_PIN,
    .rst = LMIC_UNUSED_PIN,
    .dio = {12, 14, LMIC_UNUSED_PIN},
};
```