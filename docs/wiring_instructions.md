# TEMPLATE

# Wiring Instructions

Target hardware: Seeed Studio XIAO ESP32-S3 (`esp-idf`, 8 MB Flash/PSRAM) and MAX98357A I2S amplifier.
* *Note: This ESP32-S3 chip has PSRAM which is critical to streaming. I tried some other ESP32-S3 boards in early prototyping without PSRAM and the stream would cut in and out frequently based on volume change, physical contact, other wifi use nearby, farting, etc...*
*Confirmed XIAO ESP32-S3 (which has onboard PSRAM) solved the choppy streaming problem*

## Pin Mapping
1. MAX98357A (Amplifier) to ESP32-S3 (Brain)
- `LRC` → `GPIO1`   =Blue wire
- `BCLK` → `GPIO2`  =White wire
- `DIN` → `GPIO4`   =Yello wire
- `VIN` → `5V`      =Red wire
- `GND` → `GND`     =Black wire
2. Nest speaker to Amplifier output
- `red wire` → `+`
- `black wire` → `-`

**NEED TO TAKE PICTURES DURING A BUILD AND UPLOAD HERE

## Reference Diagrams

- ![Wiring diagram](assets/wiring-diagram.png)