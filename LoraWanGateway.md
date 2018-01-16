Seguimos esta guía: [Getting started with the RAK 831 Lora Gateway and RPi3](https://www.hackster.io/naresh-krish/getting-started-with-the-rak-831-lora-gateway-and-rpi3-e3351d)
* No configuramos la conexión a wifi porque usamos la Raspberry con cable ethernet 
* No usamos la opción de configuración remota, es decir, no nos involucramos con [el repo Github de TTN](https://github.com/ttn-zh/gateway-remote-config)

Para conectarse con la Raspberry Pi: `ssh pi@linti-gateway.local`.

Archivos de configuración (se pueden editar con `sudo nano`):
```
/opt/ttn-gateway/bin/global_conf.json
/opt/ttn-gateway/bin/local_conf.json
/opt/ttn-gateway/gateway-remote-config/<EUI>.json
```

dónde `<EUI>` es el EUI del gateway que se genera a partir de la MAC de una de las interfaces de red de la RaspberryPi. `local_conf.json` es un enlace simbólico que se genera automáticamente y apunta a `<EUI>.json` (esta es una forma simple de conocer el EUI).

Comandos útiles:
* Ver mensajes del gateway (cuando está online): `sudo tail -f /var/log/syslog`
* Reiniciar, parar o iniciar el servicio del gateway: `sudo service ttn-gateway [restart|stop|start]`

Hardware:
* Adaptador sencillo para conectar el gateway RAK831 con una RaspberryPi: https://github.com/iot-linti/hardware/tree/master/rak831-shield

Banda y subbanda
----------------

**Importante**: Los números de canal y sub-banda en este documento empiezan en 0. Otros documentos pueden numerar a partir del 1, principalmente al referirse a la sub-banda.

Las primeras pruebas fueron realizadas usando la norma US915mHz válida para la Argentina, pero dado que uno de los equipos a utilizar utiliza la norma AU915mHz (soportada por el mismo hardware) se configurará el gateway para esta norma.

El gateway en cuestión utiliza la sub-banda 0 para 125kHz (el proveedor usa los sub-bandas 0 y 3) de la norma AU915mHz. Para 500kHz utiliza el canal 64.

Es decir, que si estamos en la sub-banda 0, tendremos los canales:
```
Upstream channels 125 kHz
0: 915.2mHz
1: 915.4mHz
2: 915.6mHz
3: 915.8mHz
4: 916.0mHz
5: 916.2mHz
6: 916.4mHz
7: 916.6mHz
Upstream channels 500 kHz
64: 915.9mHz
Downstream channels 500 kHz
0: 923.3mHz
1: 923.9mHz
2: 924.5mHz
3: 925.1mHz
4: 925.7mHz
5: 926.3mHz
6: 926.9mHz
7: 927.5mHz
```

Para configurar esto en ttn-gateway se utilizó la siguiente configuración en `/opt/ttn-gateway/bin/global_conf.json` (basada en el ejemplo para Australia de TTN, pero modificada para estar en la sub-banda 0 en lugar de la 1):
```
{
	"SX1301_conf": {
		"lorawan_public": true,
		"clksrc": 1,
		"clksrc_desc": "radio_1 provides clock to concentrator",
		"antenna_gain": 0,
		"antenna_gain_desc": "antenna gain, in dBi",
		"radio_0": {
			"enable": true,
			"type": "SX1257",
			"freq": 915500000,
			"rssi_offset": -166.0,
			"tx_enable": true,
			"tx_freq_min": 915000000,
			"tx_freq_max": 928000000
		},
		"radio_1": {
			"enable": true,
			"type": "SX1257",
			"freq": 916300000,
			"rssi_offset": -166.0,
			"tx_enable": false
		},
		"chan_multiSF_0": {
			"desc": "Lora MAC, 125kHz, all SF, 915.2 MHz",
			"enable": true,
			"radio": 0,
			"if": -300000
		},
		"chan_multiSF_1": {
			"desc": "Lora MAC, 125kHz, all SF, 915.4 MHz",
			"enable": true,
			"radio": 0,
			"if": -100000
		},
		"chan_multiSF_2": {
			"desc": "Lora MAC, 125kHz, all SF, 915.6 MHz",
			"enable": true,
			"radio": 0,
			"if": 100000
		},
		"chan_multiSF_3": {
			"desc": "Lora MAC, 125kHz, all SF, 915.8 MHz",
			"enable": true,
			"radio": 0,
			"if": 300000
		},
		"chan_multiSF_4": {
			"desc": "Lora MAC, 125kHz, all SF, 916.0 MHz",
			"enable": true,
			"radio": 1,
			"if": -300000
		},
		"chan_multiSF_5": {
			"desc": "Lora MAC, 125kHz, all SF, 916.2 MHz",
			"enable": true,
			"radio": 1,
			"if": -100000
		},
		"chan_multiSF_6": {
			"desc": "Lora MAC, 125kHz, all SF, 916.4 MHz",
			"enable": true,
			"radio": 1,
			"if": 100000
		},
		"chan_multiSF_7": {
			"desc": "Lora MAC, 125kHz, all SF, 916.6 MHz",
			"enable": true,
			"radio": 1,
			"if": 300000
		},
		"chan_Lora_std": {
			"desc": "Lora MAC, 500kHz, SF8, 915.9 MHz",
			"enable": true,
			"radio": 0,
			"if": 400000,
			"bandwidth": 500000,
			"spread_factor": 8
		},
		"chan_FSK": {
			"desc": "FSK disabled",
			"enable": false
		},
		"tx_lut_0": {
			"desc": "TX gain table, index 0",
			"pa_gain": 0,
			"mix_gain": 8,
			"rf_power": -6,
			"dig_gain": 0
		},
		"tx_lut_1": {
			"desc": "TX gain table, index 1",
			"pa_gain": 0,
			"mix_gain": 10,
			"rf_power": -3,
			"dig_gain": 0
		},
		"tx_lut_2": {
			"desc": "TX gain table, index 2",
			"pa_gain": 0,
			"mix_gain": 12,
			"rf_power": 0,
			"dig_gain": 0
		},
		"tx_lut_3": {
			"desc": "TX gain table, index 3",
			"pa_gain": 1,
			"mix_gain": 8,
			"rf_power": 3,
			"dig_gain": 0
		},
		"tx_lut_4": {
			"desc": "TX gain table, index 4",
			"pa_gain": 1,
			"mix_gain": 10,
			"rf_power": 6,
			"dig_gain": 0
		},
		"tx_lut_5": {
			"desc": "TX gain table, index 5",
			"pa_gain": 1,
			"mix_gain": 12,
			"rf_power": 10,
			"dig_gain": 0
		},
		"tx_lut_6": {
			"desc": "TX gain table, index 6",
			"pa_gain": 1,
			"mix_gain": 13,
			"rf_power": 11,
			"dig_gain": 0
		},
		"tx_lut_7": {
			"desc": "TX gain table, index 7",
			"pa_gain": 2,
			"mix_gain": 9,
			"rf_power": 12,
			"dig_gain": 0
		},
		"tx_lut_8": {
			"desc": "TX gain table, index 8",
			"pa_gain": 1,
			"mix_gain": 15,
			"rf_power": 13,
			"dig_gain": 0
		},
		"tx_lut_9": {
			"desc": "TX gain table, index 9",
			"pa_gain": 2,
			"mix_gain": 10,
			"rf_power": 14,
			"dig_gain": 0
		},
		"tx_lut_10": {
			"desc": "TX gain table, index 10",
			"pa_gain": 2,
			"mix_gain": 11,
			"rf_power": 16,
			"dig_gain": 0
		},
		"tx_lut_11": {
			"desc": "TX gain table, index 11",
			"pa_gain": 3,
			"mix_gain": 9,
			"rf_power": 20,
			"dig_gain": 0
		},
		"tx_lut_12": {
			"desc": "TX gain table, index 12",
			"pa_gain": 3,
			"mix_gain": 10,
			"rf_power": 23,
			"dig_gain": 0
		},
		"tx_lut_13": {
			"desc": "TX gain table, index 13",
			"pa_gain": 3,
			"mix_gain": 11,
			"rf_power": 25,
			"dig_gain": 0
		},
		"tx_lut_14": {
			"desc": "TX gain table, index 14",
			"pa_gain": 3,
			"mix_gain": 12,
			"rf_power": 26,
			"dig_gain": 0
		},
		"tx_lut_15": {
			"desc": "TX gain table, index 15",
			"pa_gain": 3,
			"mix_gain": 14,
			"rf_power": 27,
			"dig_gain": 0
		}
	},
	"gateway_conf": {
		"server_address": "router.us.thethings.network",
		"serv_port_up": 1700,
		"serv_port_down": 1700,
		"servers": [ {
			"server_address": "router.us.thethings.network",
			"serv_port_up": 1700,
			"serv_port_down": 1700,
			"serv_enabled": true
		} ]
	}

}
```