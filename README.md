# TremorShield

Adaptive anti-tremor and tremor-quantification glove (educational prototype)

> **Disclaimer:** This is an educational engineering prototype. It is not a
> medical device and has not been clinically validated. It does not diagnose,
> treat or reduce tremors, and must not be used for medical decisions.

## Overview
TremorShield explores how low-cost electronics can help measure hand tremor
in conditions such as Parkinson's disease and essential tremor. A glove
carries a motion sensor and two flex sensors. An Arduino turns their
readings into an experimental 0-4 movement score, shows it on an OLED,
plays rhythmic buzzer cues, and logs data over serial for analysis.

## Features
- Hand motion sensing with an MPU-9250-family accelerometer (I2C, 0x68)
- Finger bending sensing with two flex sensors (voltage dividers on A0, A1)
- Live OLED display: RMS strength, frequency, level and finger readings
- Rhythmic buzzer cues that speed up with the level
- CSV data logging through the Arduino Serial Monitor

## Project status
| Part | Status |
|---|---|
| OLED display | Working |
| Buzzer cues | Working |
| Flex sensors (A0, A1) | Working |
| Motion sensor | In progress (header pins being soldered) |
| Tremor scoring | Code written, testing pending |
| Experiments and data | Pending |

## Hardware
| Part | Notes |
|---|---|
| Arduino UNO R3 (Elegoo) | Main controller |
| MPU-9250/6500/9255 breakout | Accelerometer, I2C address 0x68 |
| 0.96" SSD1306 OLED, I2C | Address 0x3C |
| 2 x flex sensors | Each with a 10 kOhm resistor to GND |
| Active buzzer | Driven from D8 |
| Breadboard, jumper wires, fabric glove | |

## Wiring
| Part | Pin | Arduino |
|---|---|---|
| OLED | VCC / GND | 5V rail / GND rail |
| OLED | SDA / SCL | A4 / A5 |
| Motion sensor | VCC / GND | 5V rail / GND rail |
| Motion sensor | SDA / SCL | A4 / A5 (shared with the OLED) |
| Flex sensor 1 | one lead to 5V, other lead to A0 and through 10 kOhm to GND | A0 |
| Flex sensor 2 | same circuit | A1 |
| Buzzer | + to D8, - to GND | D8 |

Photos of the build are in `photos/`.

## How it works
1. The motion sensor is sampled at 50 Hz in windows of 64 samples (about 1.3 s).
2. The acceleration magnitude is high-pass filtered to remove gravity.
3. RMS strength (milli-g) is computed, and frequency is estimated from
   zero crossings.
4. If the frequency is in the 3-12 Hz tremor band, RMS is mapped to level
   0-4. Other movement is shown as "Motion" with level 0.
5. The buzzer period is 800, 500, 300 or 150 ms for levels 1-4.
6. Flex readings are shown beside the score and logged for comparison.

Thresholds (20 / 50 / 120 / 250 mg) are provisional and were set from the
rest and shake data in `data/`.

## Repository structure
```
code/       Arduino sketches (one folder per sketch)
data/       Recorded CSV files
photos/     Build and test photos
docs/       Technical report
```

## Getting started
1. Install the Arduino IDE.
2. Install the libraries **Adafruit SSD1306** and **Adafruit GFX**.
3. Wire the parts as in the table above.
4. Run `i2c_scanner` first. Expect 0x3C and 0x68.
5. Upload `tremorshield_final` and open the Serial Monitor at 9600 baud.

CSV columns: `ms,rms_mg,freq_hz,level,band,f1,f2`

## Experiments
Three 20-second trials per condition, recorded from the Serial Monitor:
rest, voluntary shaking at about 5 Hz, and normal movement.
See `data/` for the files and `docs/` for analysis.

## Results
| Condition | Mean RMS (mg) | Mean frequency (Hz) | Typical level |
|---|---|---|---|
| Rest | TBD | TBD | TBD |
| Shaking at about 5 Hz | TBD | TBD | TBD |
| Normal movement | TBD | TBD | TBD |

## Limitations
- Educational prototype, not clinically validated
- Tested on one user only; voluntary shaking is not a real tremor
- A 1.3 s window gives coarse frequency resolution
- Breadboard and socket connections can loosen during movement
- Thresholds are provisional and not calibrated against clinical scales

## Future work
Soldered PCB, battery power, wireless logging, a larger calibrated study.

## License
MIT
