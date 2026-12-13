# ESPHome-Froeling-Lambdatronic_3200

![Dashboard - AllInOne](docs/ha_dashboard_aio.png)
![Dashboard - Kessel](docs/ha_dashboard_kessel.png)
![Dashboard - Heizkörper](docs/ha_dashboard_heizkoerper.png)
![Dashboard - Boiler 01](docs/ha_dashboard_boiler01.png)
![Dashboard - Puffer 01](docs/ha_dashboard_puffer01.png)
![Dashboard - Austragung](docs/ha_dashboard_austragung.png)
![Dashboard - Zirkulationspumpe](docs/ha_dashboard_zirk-pumpe.png)

## ESHome RS232 to TTL - ESP32 - Read data from Froeling / Lambdatronic 3200

The repository includes separate ESPHome entry points for the original S4T-B05.08 register profile and the V50.04 B05.19 Modbus-2014 profile. The included ModBus manual documents V50.04 B05.19. Feedback for other Lambdatronic 3200 models is appreciated.

### Parts
  
Wemos D1 Mini ESP32:
<https://www.amazon.de/dp/product/B08BTRQNB3>

MAX3232 DB9 RS232 TTL converter:
<https://www.amazon.de/gp/product/B0BNQ41QKQ>

![wiring diagram](docs/wemos-rs3232-ttl.png)
  
|  Wemos | GPIO17  | GPIO16  | GND  | 3V3 (3,3V)  |
|---|---|---|---|---|
| MAX3232  | TX  |  RX |  GND | VCC  |

Connect an RS232 (DB9) cable between the "MAX3232 DB9 RS232 TTL converter" and your boiler's mainboard (COM2).

### Boiler Settings

- Click on the user icon
- Enter code "-7"
- Settings > General Settings > MODBUS Settings > Modbus Protokoll RTU (1)
- Settings > General Settings > MODBUS Settings > Use COM2 as MODBUS Interface -> yes

### Firmware profiles and write permissions

Select one configuration file for the installed firmware:

- `froeling.yaml` keeps the branch's original B05.08 register map.
- `froeling_b0519.yaml` uses the B05.19 register map from the included manual. It requires firmware that supports Modbus protocol 2014 (B05.10 or later) and `use Modbus Protokoll 2014 -> yes`.

Do not combine the two profile packages: the B05.19 manual uses regrouped register addresses, so the same offsets can represent different values between profiles. The B05.19 profile adds current boiler readings, outdoor/heating-circuit/boiler/buffer readings, digital inputs, and the 20 current error slots. The Modbus error slots report active messages only, not the complete historical error log.

Each writable number has a corresponding `Schreibfreigabe` switch. All permission switches start OFF and return to OFF after a restart. Enable only the specific parameter before writing it. The original B05.08 optional packages `austragung.yaml`, `solarthermie.yaml`, and `zirkulationspumpe.yaml` are not included in either profile because their addresses have not been verified for these firmware profiles.

Both entry points currently use COM2/Modbus. COM1 is a separate Fröling service protocol; selecting COM1 requires a dedicated protocol driver and cannot be done by changing the UART pins alone. Dynamic COM1 menu discovery, time-range operations, time synchronization, and historical error events are not part of this COM2 profile.

### Home Assistant Dashboard

- required: <https://experiencelovelace.github.io/ha-floorplan/>
- copy all files from /ha_dashboard/ *to your Home Assistant instance /config/www/froeling/*
- create a new Dashboard and add the content of "ha_dashboard.yaml"
- The SVG files contain image and text objects (IDs) which have to match the entity name. Therefore I recommend not changing the device name of your ESP32.
- As the setup of the heating unit can vary a lot for everyone just remove the panels that won't fit your needs.

### ESPHome

The shared device settings are in `froeling_common.yaml`; the two entry points select firmware-specific register packages. From a checkout of this repository, flash `froeling.yaml` for the original B05.08 map or `froeling_b0519.yaml` for B05.19/Modbus 2014. Keep the referenced YAML files beside the selected entry point. Edit API, OTA and WiFi secrets according to your device/environment.

### 3D Printed case

I've designed a housing for a Wemos ESP32 & RS232 Adapter. The front section is a bit fragile - But other than that. It works quite well. At the bottom, you'll find round inlays where you could fit in some 3x10mm magnets to attach the case easily to the housing of your heating unit.

![3D_Print_Case_mounted.jpg](docs/3D_Print_Case_mounted.jpg)
(Picture without lid to give you a better idea)

![3D_Print_Case.gif animation](docs/3D_Print_Case.gif)
![3D_Print_Case.png](docs/3D_Print_Case.png)
![3D_Print_Case_slicer.png](docs/3D_Print_Case_slicer.png)

### Contribution
  
Wrong/Missing data? Feel free to create an issue or fork this repository and create a pull request with your fix.
