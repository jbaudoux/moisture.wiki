The micro controller makes measures at given interval and send them to a remote MQTT broker. 

## Design
The circuit is battery powered. The battery is charged with a small 5V solar panel using a battery charger module.
The battery voltage is increased with an adjustable DC-DC step-up to reach esp8266 required voltage of the power regulator.

The sensors are connected to the ADC for reading and powered with the pull-up (2 wire sensors).
A reading is performed at regular interval (1min).

## Parts
* Terminal blocks: https://www.aliexpress.com/item/32942955260.html
* Pull-up 10k resistor array: https://www.aliexpress.com/item/32840103807.html
* Step-up DC-DC power: https://www.aliexpress.com/item/32757486733.html
* ADC: https://www.aliexpress.com/item/32763312715.html
* Battery Charger 1A 5V 18650: https://www.aliexpress.com/item/32786777105.html
* Moisture sensors: https://www.aliexpress.com/item/4000074415443.html
* 5V 1.25W Solar Panel: https://www.aliexpress.com/item/32848710253.html
* 3.7V lithium battery: https://www.aliexpress.com/item/32826145917.html
* PCB 5x7cm
* Spacing & screw black for PCB: https://www.aliexpress.com/item/32834701711.html
* Female headers: https://www.aliexpress.com/item/32867179300.html
* NodeMcu v3 ESP8266

## Circuit Pictures
https://photos.app.goo.gl/PhamH9Pp7gdzRnTn7
