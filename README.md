# Modifying-the-built-in-Wi-Fi-module-for-Home-Assistant
Modifying the built-in Wi-Fi module to enable integration with Home Assistant for Anenji, Easun, and other inverters that use the same built-in Wi-Fi module.
The specific model I have is ANJ-11KW-48V-WIFI-P, and the files are intended for it; however, by modifying the Modbus registers, they can also be made to work with another inverter.
<img width="3060" height="4080" alt="20261203_125151" src="https://github.com/user-attachments/assets/f171c377-eeed-4c77-ac8c-42eb7b1733ad" />
<img width="3060" height="4080" alt="20261203_125206" src="https://github.com/user-attachments/assets/c6bf04b8-2a53-43c6-b3d6-957a562cf43a" />
<img width="3060" height="4080" alt="20261203_125217" src="https://github.com/user-attachments/assets/26292f78-e658-4728-9ec9-d5c25a3b12ab" />
You can swap the blue and green cables to match the Xiao-ESP32-S3 specifications exactly, but you will also need to modify the configuration file. I have also included a Bluetooth proxy to enable battery monitoring via a BLE Battery Management System (BMS), as my battery is an Anenji 15 kWh unit equipped with an SH-BMS----00020.
