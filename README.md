# ESP32 IoT Temperature and Humidity Logger

This is one of my first IoT project that reads temperature and humidity from DHT11 sensor using ESP32.
I also used ThingSpeak where my ESP32 spends data to it using Wi-Fi, where it shows plots of temperature and humidity.

Features
-It reads temperature and humidity in every 20 seconds
-LED on ESP32 lights up when data is being sent

Components and wiring

-ESP32
-DHT11 sensor(3 PIN)
-BreadBoard and male-to-male jumper wires
-USB cable

 -DHT11 pin to ESP32 pin
 -VCC to 3V3
 -GND to GND
 -DATA to GPIO 4

Software
-Arduino IDE
-Libraries: DHT sensor library(AdaFruit)



 

