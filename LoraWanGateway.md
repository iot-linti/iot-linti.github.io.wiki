Seguimos esta guía: [Getting started with the RAK 831 Lora Gateway and RPi3](https://www.hackster.io/naresh-krish/getting-started-with-the-rak-831-lora-gateway-and-rpi3-e3351d)
* No configuramos la conexión a wifi porque usamos la Raspberry con cable ethernet 
* No usamos la opción de configuración remota, es decir, no nos involucramos con [el repo Github de TTN](https://github.com/ttn-zh/gateway-remote-config)

Para conectarse con la Raspberry Pi: `ssh pi@linti-gateway.local` (contraseña: `raspberry`)

Archivos de configuración (se pueden editar con `sudo nano`):
```
/opt/ttn-gateway/bin/global_conf.json
/opt/ttn-gateway/bin/local_conf.json
/opt/ttn-gateway/gateway-remote-config/B827EBFFFEF0585D.json
```

Comandos útiles:
* Ver mensajes del gateway (cuando está online): `sudo tail -f /var/log/syslog`
* Reiniciar, parar o iniciar el servicio del gateway: `sudo service ttn-gateway [restart|stop|start]`