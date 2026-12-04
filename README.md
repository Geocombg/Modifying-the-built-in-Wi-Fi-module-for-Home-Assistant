# Modifying-the-built-in-Wi-Fi-module-for-Home-Assistant
Modifying the built-in Wi-Fi module to enable integration with Home Assistant for Anenji, Easun, and other inverters that use the same built-in Wi-Fi module.

The specific model I have is ANJ-11KW-48V-WIFI-P, and the files are intended for it; however, by modifying the Modbus registers, they can also be made to work with another inverter.It works perfectly for me. This is my second integration; previously, I had connected an ESP32 directly to the 5-pin connector, but there was some radio interference—and although it happened rarely, it resulted in false data.

<img width="3060" height="4080" alt="20261203_125151" src="https://github.com/user-attachments/assets/f171c377-eeed-4c77-ac8c-42eb7b1733ad" />
<img width="3060" height="4080" alt="20261203_125206" src="https://github.com/user-attachments/assets/c6bf04b8-2a53-43c6-b3d6-957a562cf43a" />
<img width="3060" height="4080" alt="20261203_125217" src="https://github.com/user-attachments/assets/26292f78-e658-4728-9ec9-d5c25a3b12ab" />

You can swap the blue and green cables to match the Xiao-ESP32-S3 specifications exactly, but you will also need to modify the configuration file. I have also included a Bluetooth proxy to enable battery monitoring via a BLE Battery Management System (BMS), as my battery is an Anenji 15 kWh unit equipped with an SH-BMS----00020.
Below, I’ve included a photo of the removed Wi-Fi module—it’s best to use hot air, as I ended up lifting a trace for the 3.3V power supply.

<img width="3060" height="4080" alt="20261204_095851" src="https://github.com/user-attachments/assets/1099d54c-fa68-4d84-b79f-0991b08fca3f" />
<img width="3060" height="4080" alt="20261204_095829" src="https://github.com/user-attachments/assets/3f1398a8-78a9-43e5-8790-25df55ee551b" />

I have also attached the file with the Modbus registers, just as I received it from support.

I’ll be glad if I’ve been helpful to someone.
