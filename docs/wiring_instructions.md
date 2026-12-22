# TEMPLATE

# Wiring Instructions

Target hardware: Seeed Studio XIAO ESP32-S3 (`esp-idf`, 8 MB Flash/PSRAM) and MAX98357A I2S amplifier.
* *Note: This ESP32-S3 chip has PSRAM which is critical to streaming. I tried some other ESP32-S3 boards in early prototyping without PSRAM and the stream would cut in and out frequently based on volume change, physical contact, other wifi use nearby, farting, etc...*

## Pin Mapping
1. MAX98357A (Amplifier) to ESP32-S3 (Brain)
- `LRC` → `GPIO1`
- `BCLK` → `GPIO2`
- `DIN` → `GPIO4`
- `VIN` → `5V`
- `GND` → `GND`
2. Nest speaker to Amplifier output
- `red wire` → `+`
- `black wire` → `-`


## Reference Diagrams

- ![Wiring diagram](assets/wiring-diagram.png)