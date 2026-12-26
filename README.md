# ESP32 Dracula OLED Lyric Visualizer

Dracula song lyric animation on a tiny 0.96" SSD1306 OLED using ESP32-C3 Mini.

## Components
- ESP32-C3 Mini
- 0.96" SSD1306 OLED display (128x64, I2C)
- Jumper wires

## Wiring
| OLED | ESP32-C3 Mini |
|---|---|
| SDA | GPIO6 |
| SCL | GPIO7 |
| VCC | 3.3V |
| GND | GND |

## Libraries
- Adafruit SSD1306
- Adafruit GFX Library

## Upload
1. Open `dracula_c3_oled_only.ino` in Arduino IDE. Keep `lyrics.h` in the same folder.
2. Board: **ESP32C3 Dev Module**
3. Upload. Animation plays automatically on power ON.
4. Add the Dracula song in your video edit and sync from the first lyric word.

## Features
- Synchronized lyric words
- 9 background animations: blood drip, hypno spiral, star warp, plasma EQ, DNA helix, particles, glitch, Tesla arcs, Mobius rings
- Big effects on BLUE, BIZARRE, ARE, STAR and DRACULA

CoreNCode by Mr. Nawaz
