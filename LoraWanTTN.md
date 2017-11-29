# Notas sobre los tutoriales

## [Setting up a Private Routing Environment](https://www.thethingsnetwork.org/article/setting-up-a-private-routing-environment)

* usar `chmod 755 [nombre del archivo]` cuando algo no quiera funcionar
* You should also create a `ttn.handler` exchange using the web interface or with `rabbitmqadmin declare exchange name=ttn.handler type=topic auto_delete=false durable=true`.
	- correr `sudo rabbitmq-plugins enable rabbitmq_management`
	- ir a http://localhost:15672/cli/
	- descargar rabbitmqadmin
	- pegarlo en `/usr/local/bin` (o alguna otra carpeta del PATH)
	- hacer `sudo chmod 755 /usr/local/bin/rabbitmqadmin` para poder ejecutarlo
	- correr el comando
* puse ttn y lora-gateway-bridge en `~/ttn`
	- recomiendo sacar `-linux-amd64` al final del nombre de ambos programas para más comodidad
* "Use the appropriate commands to do the same for the Broker and Handler."
	- `./ttn discovery authorize broker mynetwork-broker --config ./discovery/ttn.yml`
	- `./ttn discovery authorize handler mynetwork-handler --config ./discovery/ttn.yml`
* en la notebook (que no tiene teclado, que tiene debian, en la cual no se puede hacer sudo, sino que es todo con su), al hacer login (`./ttnctl user login [token]`) y luego `./ttnctl applications register` desde root, la aplicación se registra bajo el handler ttn-handler-eu, pero si se hace desde lihuen@juan (tras algunos chmods previos desde root), se registra bajo mynetwork-handler, que es lo que se busca. no sé por qué
* configurar el gateway en la raspi para que apunte a la ip de la pc donde se está corriendo todo (en nuestro caso, `/opt/ttn-gateway/bin/local-config.json`)

### Notas post-instalación
* comandos para ejecutar el servidor
	- posicionarse en ~/ttn
	- correr cada comando en una terminal propia:
```
rabbitmq-server
../redis-4.0.2/src/redis-server
./ttn discovery --config discovery/ttn.yml
./ttn router --config router/ttn.yml
./ttn networkserver --config networkserver/ttn.yml
./ttn broker --config broker/ttn.yml
./ttn handler --config handler/ttn.yml
./lora-gateway-bridge --ttn-discovery-server "localhost:1900" --root-ca-file "bridge/ca.cert" --ttn-router "mynetwork-router"
```
* para correr el servidor con un solo comando (usando foreman/forego)
	- crear un Procfile como dice el tutorial
	- correr `nf start -e Procfile`
	- se puede agregar el comando para correr redis-server y rabbitmq-server también
* rabbitmq parece que está ejecutándose de fondo en el sistema, así que no es necesario iniciarlo
	- se puede detener haciendo `sudo rabbitmqctl stop`

## [Deploying a Private Routing Environment With Docker-Compose](https://www.thethingsnetwork.org/article/deploying-a-private-routing-environment-with-docker-compose)

* In the broker/ttn.yml configuration, change the networkserver-address to networkserver.local.thethings.network.
	- no hay ningun campo `networkserver-address` en `broker/ttn.yml`
	- se puede agregar `networkserver-address: networkserver.local.thethings.network` al final
* For MQTT and AMQP, change the mqtt-address and amqp-address to use rabbitmq instead of localhost in the handler/ttn.yml configuration.
	- poner lo siguiente al final de `handler/ttn.yml`
		```
		mqtt-address: rabbitmq:1883
		aqmp-address: rabbitmq:5672
		```
	- esto capaz elimina el warning del handler sobre el AMQP
* guardé docker-compose.yml en ~/ttn
* ejecutar `docker-compose up -d` con sudo
* Before we can proceed, we first have to create the ttn.handler exchange in RabbitMQ. To do so, go to localhost:15672 and on the Exchanges page, create the ttn.handler exchange of type topic.
	- entrar con user: guest y pass: guest
* Now we can add the different ttn services. These should be at the same level as redis and rabbitmq.
	- agregar ese bloque de texto al final del docker-compose.yml creado anteriormente
* Because the bridge does not use configuration files, we will configure its settings with environment variables in our docker-compose.yml:
	- igual que antes

### Cómo ejecutar los containers

* arrancar todos los containers con `docker-compose up -d`
* hacer `sudo docker ps` y copiarse el CONTAINER ID de la imagen a entrar
* abrir un shell en la imagen elegida con `sudo docker exec -it [CONTAINER ID] sh`
	- si se corre `top` se puede ver que la imagen sólo corre el programa `ttn`