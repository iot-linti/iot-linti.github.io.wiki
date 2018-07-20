* https://gridlocate.com/blog/lora-geolocation/
* https://www.thethingsnetwork.org/forum/t/location-by-triangulation/435/68
* https://www.scoop.it/t/the-french-wireless-connection/p/4053105090/2015/10/08/location-enabled-lora-iot-network-geo-lora-ting-your-assets
    * Location-Enabled LoRa IoT Network: “Geo-LoRa-ting” your assets (Sagemcom)
        * Diapositiva 22: explicación de triangulación con algoritmo TDOA
        * Diapositiva 18: tabla que explica las diferencias entre las clases
* https://www.hindawi.com/journals/wcmc/2018/1864209/
    * TDoA-Based Outdoor Positioning with Tracking Algorithm in a Public LoRa Network (Published 23 May 2018)
* https://github.com/brocaar/loraserver/issues/93
    * Geolocation solution adds GPS-free tracking capability to LoRaWAN™ networks.
* http://orbit.dtu.dk/files/130478296/paper_final_2.pdf
    * GPS-free Geolocation using LoRa in Low-Power WANs
        * "The two designed algorithms demonstrated that it can be feasible to locate a device in a static spot with an accuracy of around 100 meters. However, for a real-time tracking application it can only be seen as a first approach, and not as a usable one."
        * "[...] Sagemcom obtained good accuracy results (up to 4 meters). However, 42 gateways were used in a hexagonal layout to improve the results and the signal from the end-node was received by at least 10 gateways, when the data rate was at the highest." (hace referencia a presentación linkeada anteriormente de Sagemcom)
* https://www.link-labs.com/blog/lora-localization
    * Artículo del 30/06/2016
    * "accurate localization using LoRa (or any low power, narrowband, RF technology- Sigfox, etc.) is extremely difficult or impossible to successfully develop into a usable approach."
    * A standard LoRa signal has 125 kHz of bandwidth. `c / 125 kHz = 2398 m`. So….If a LoRa base station receives a signal, which has a direct path component and several multipath signals, it will be IMPOSSIBLE to determine the difference unless those paths are greater than 2.4km in difference."


GPS timing
----------

* http://www.trimble.com/gps_tutorial/howgps-timing.aspx