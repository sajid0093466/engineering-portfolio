# Hydroponic controller

Controls two hydroponic tanks. It measures pH, EC, temperature, level and flow, and drives eight dosing pumps on a 24 V supply.

![Hydroponic controller, 3D picture](overview.jpg)

![Hydroponic controller, top side](top.jpg)

## Key specs

- ESP32-S3 with Wi-Fi and Bluetooth, SIM7672G 4G modem
- Four insulated 16 bit inputs for pH and EC probes
- 16 outputs at 24 V, with a hardware watchdog
- 180 x 120 mm, 4 layers, 516 parts

## My role

Schematic, PCB layout, production files and firmware.

## Tools

KiCad, ESP-IDF

## Result

Passes all KiCad design checks. Firmware compiles and passes its tests with simulated tanks. No board has been built yet.

## Design files

The PCB files and firmware are not published. They are available with my permission. Please ask at sajidmohammad68@gmail.com.
