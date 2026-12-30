# Wiring Instructions
## Hardware BOM:
1.  XAIO ESP32-S3 (including 2.4GHz wifi antenna)
    * *Note: This ESP32-S3 chip has PSRAM which is critical to streaming. I tried some other ESP32-S3 boards in early prototyping without PSRAM and the stream would cut in and out frequently based on volume change, physical contact, other wifi use nearby, farting, etc...*
*Confirmed XIAO ESP32-S3 (which has onboard PSRAM) solved the choppy streaming problem*
2.  MAX98357A amplifier (including screw terminal output)
3.  24AWG stranded wire - 5 colors (red, black, 3 others)
4.  Nest speaker and top hat assembly prepared as shown in /docs/disassembly_instructions.mdf
5.  Molex 87438-0243 header (for speaker extension pigtail)

## Tools BOM:
1.  Soldering iron & solder
2.  Wire cutter / stripper



## Pin Mapping
1. MAX98357A (Amplifier) to ESP32-S3 (Brain)
- `LRC` → `GPIO1` `(D0)`  =Blue wire
- `BCLK` → `GPIO2` `(D1)`  =White wire
- `DIN` → `GPIO4` `(D3)`   =Yellow wire
- `VIN` → `5V`      =Red wire
- `GND` → `GND`     =Black wire
2. Nest speaker to Amplifier output
- `red wire` → `+`
- `black wire` → `-`

## Reference Diagrams
- ![Wiring diagram](assets/wiring-diagram.png)

## Steps
1.  Cut the 5 wires you'll be using to connect the ESP32 to the amplifier to approximately 5.5-6cm long.
    * *Note: I used red and black for power and 3 other colors I had available; blue, white, and yellow. Color is not important as long as you are sure of correct connections.*
    - ![Cut 5 wires](assets/wiring_cut_5_wires.png)
2.  Strip 5-7mm of insulatio from both ends of these wires.
    - ![Strip 5 wires](assets/wiring_strip_5_wires.png)
3.  Solder all wires into the ESP32 from the top, with leads sticking out of the bottom as shown.
    - ![ESP32-S3 wire connections](assets/wiring_esp32-1.png)
    - ![ESP32-S3 wire connections](assets/wiring_esp32-2.png)
    - ![ESP32-S3 wire connections](assets/wiring_esp32-3.png)
4.  Solder all wires into the amplifier board from the top, with leads sticking out of bottom as shown.
    - ![MAX98357A wire connections](assets/wiring_MAX98357A-1.png)
    - ![MAX98357A wire connections](assets/wiring_MAX98357A-2.png)
    - ![MAX98357A wire connections](assets/wiring_MAX98357A-3.png)
5.  Solder screw terminal block on amplifier board with terminals facing the length of the board as shown in picture. If your board already had this installed skip this step.
    - ![MAX98357A screw terminal](assets/screw_terminal_MAX98357A.png)
6.  Cut another length of red and black wire to 10cm long and strip each end to 5-7mm.
    - ![Cut speaker wires](assets/wiring_cut_speaker_wires.png)
7.  Aligning molex header with speaker wire plug on Nest speaker assembly solder red and black wires on appropriate pins of header.
    - ![Install Molex](assets/wiring_install_molex.png)

## Finished with wiring
You're now finished with the wiring process and ready to take this to the next step with /docs/assembly_instructions.md