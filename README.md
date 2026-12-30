# nest-esp32-speaker
Local-first ESPHome media players built from gutted Google Nest Mini's, a Seeed Studio XIAO ESP32-S3, and a MAX98357A I2S amplifier. I started this project to keep good speaker enclosures out of landfills and run them offline with Home Assistant and Music Assistant without internet / service requirements.

## Scope
This project will make use of the speaker only, and currently does not have any way to keep use of the microphone / voice assistant features.  That's something that may be added later with the use of Seeed Studio XIAO reSpeaker found [here](https://www.seeedstudio.com/reSpeaker-XMOS-XVF3800-4-Mics-Array-44mm-With-Case-XIAO-ESP32S3-Plus-p-7089.html)

## Latest update
1.  2026-12-29
    *   New 3D models worked well in PLA. PETG coming for improved longevity.
    *   Some choppiness in playback, but resolved by securing antenna inside of nest_base, shortening leads on speaker, and twisting speaker leads during reinstallation. Considering 16V 220uf cap as well. Need to test at high volume to see if there is any chopping from power instability.
2.  2026-12-23: 
    *   Removed test ESP32-S3 (not XIAO) and installed preferred XIAO ESP32-S3, had to install wifi antenna, connected to HA/MA and worked as expected.
    *   Slight problems with 3D models, sort of works, but need to refine. Redesigned and uploaded, but not tested, printing now.


## What's in This Repo

- `docs/` Here I will place wiring diagrams, installation procedures, pictures of disassembly / reassembly, etc...
- `esphome/` — Here I will place YAML files for the devices (sanitized of keys / secrets).
- `hardware/` — Here I will place the 3D-models for parts that I need to design and print in pursuit of this project.


## Hardware & Architecture

- **MCU:** Seeed Studio XIAO ESP32-S3 (8 MB Flash/PSRAM, `esp-idf` framework) - I purchase these directly from Seeed Studio https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html be sure to purchase a simple wifi antenna at the same time https://www.seeedstudio.com/2-4GHz-FPC-Antenna-1-16dBi-for-XIAO-ESP32S3-p-6440.html 
- **Amp:** MAX98357A I2S amplifier (`LRC=GPIO1`, `BCLK=GPIO2`, `DIN=GPIO4`) - I find these from AliExpress for cheap because I figure wherever else I would buy them they would also be coming from the same source.
- **Audio & grouping:** `i2s_audio`, `mixer`, and `media_player` in ESPHome; stereo pairing and left/right routing live in Music Assistant rather than extra firmware switches.

## Security & Per-Unit Keys

When flashing these ESP32-S3's on initial setup I have to create a unique 32-byte base64 `api.encryption.key` generated locally by typing this in command line `openssl rand -base64 32`. 

## Quick Start
1. Print the **Nest_Base** and **board_retainer_plate** found in [hardware/](hardware/) in your preferred color/material/settings.
     * *Note:   For the base consider print quality based on if it will be visible or hidden.*
2. Start disassembly of the existing Google Nest Mini Speaker (rev 2) following the disassembly instructions found at [docs/disassembly_instructions.md](docs/disassembly_instructions.md)
    * *Note:    Take care to save all of the screws until reassembly is completed, we will reuse some of them.*
3. Wire the XIAO ESP32S3 and MAX98357A following the [docs/wiring_instructions.md](docs/wiring_instructions.md)
4. Collect all subassemblies from above steps 1 - 3:
    * Nest_Base & board_retainer_plate - 3D printed
    * Speaker body and cap from Google Nest Mini disassembly
    * Wired board assembly
5. Install all of the subcomponents together as stated in [docs/assembly_instructions.md](docs/assembly_instructions.md).
6. Flash ESP32-S3 with ESPHome follow instructions in [docs/flash_instructions.md](docs/flash_instructions.md)
7. Setup and import into Home Assistant & Music Assistant follow instructions in [docs/setup_instructions.md](docs/setup_instructions.md)
8.  See [troubleshooting.md](docs/troubleshooting.md) if you encounter problems after initial setup in HA.

## Status & Licensing

Work in progress — bench testing in progress.

| Component                 | Path                  | License |
| ---                       | ---                   | --- |
| Firmware & YAML           | `esphome/`            | [MIT](LICENSE) |
| 3D Models & Hardware      | `hardware/`           | [CERN-OHL-P v2](hardware/LICENSE) |
| Documentation & Photos    | `docs/`, `README.md`  | [CC BY 4.0](docs/LICENSE) |

## AI note
I used Gemini to help me identify hardware and advise on yaml creation. Everything that was suggested was vetted and tested in our real samples in our house and all content, pictures, 3D models, and updates were done by me.