# CyberBADGEs

> Electronic conference badges. First board in the collection — **Led-martix-BADGE**: a wearable badge with a **778-LED addressable RGB matrix**, dual MCU (**RP2040 + ESP32**) and an 18650 battery.

<p align="center">
  <img src="img/top.png" alt="Led-martix-BADGE — top side" width="46%" />
  <img src="img/bottom.png" alt="Led-martix-BADGE — bottom side" width="46%" />
</p>
<p align="center"><i>Board preview (top / bottom) generated from the KiCad board file</i></p>

---

## Led-martix-BADGE

The whole middle band of the board is a dense **14 × 55 matrix** of 1 × 1 mm addressable RGB LEDs, split into **14 data lines** (one per row), plus 8 separate indicator LEDs. An **RP2040** drives the matrix and the peripherals, an **ESP32-WROOM-32** adds Wi-Fi / Bluetooth; the two are linked by UART. The badge runs from a single **18650** cell with on-board charging and protection.

### What's on the board

| Block | Part | Purpose |
|:--|:--|:--|
| LED matrix | 778× **XL-1010RGBC-WS2812B** (1010) | 14 × 55 matrix on 14 data lines (`WS2812_1…14`) + 8 indicator LEDs on a separate line |
| Main MCU | **RP2040** + **W25Q128** flash | Matrix driver, sensors, buzzer, fan output |
| Wireless MCU | **ESP32-WROOM-32** | Wi-Fi / Bluetooth, UART link to the RP2040 |
| Battery | 18650 holder (Keystone 1042) | Main power source |
| Charger | **TP4057** | Li-ion charging from USB-C |
| Protection | **DW01A** + **FS8205A** | Over-charge / over-discharge / over-current protection |
| Boost converter | **TPS61022** | Battery → 5 V rail for the LEDs |
| 3.3 V | **AP1117-33** | Logic supply |
| Current monitoring | **LM358** | `CURRENT_5V` / `CURRENT_3V3` analog signals to the RP2040 ADC |
| Temperature | **STS40** | I²C temperature sensor |
| Sound | Piezo buzzer | Driven from the RP2040 |
| Controls | 4× tactile buttons (B3U-1000P) | User input |
| USB | USB-C (USB 2.0) | Charging and firmware upload |

### Specifications

| Parameter | Value |
|:--|:--|
| Board outline | 102.1 × 110.2 mm |
| Layers | 2 |
| Thickness | 1.6 mm |
| Components | 1657 (LEDs and electronics on top, LED decoupling capacitors and battery holder on the bottom) |
| Revision | rev0 |

---

## Repository structure

```
Led-martix-BADGE/   — KiCad project, 3D models of the LED and the buzzer
img/                — board previews
```

---

## Development environment

- **Schematic & PCB:** KiCad 9
- **Firmware:** not included in this repository

---

*by [@madjogger](https://t.me/madjogger)*
