# Soldering the Electrical Scheme

* Following the electrical diagram provided with your components, solder the ESP32-S3 N16R8 controller, DC 3.3V converter, and the Servo42C driver together. 
* Ensure each connection is solid and insulated to prevent short circuits.
* Keep your wires on maximum distance from ESP32 antenna to avoid poor Wi-Fi connection


### Note that:
* ESP32 **Tx** should be connected to **Rx** pin of Servo42C driver
* ESP32 **Rx** should be connected to **Tx** pin of Servo42C driver
* Optimal power supply is 12V, but 24V can be used, but ensure that DC 3.3V converter support 24V

![Wiring scheme](https://github.com/telenkov88/ReefRhythm-Wiki/assets/26632086/b0f0273e-2549-4dda-b4f2-fa7b85d0c949)


