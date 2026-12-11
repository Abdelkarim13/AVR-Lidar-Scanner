# AVR Ultrasonic Radar / "Lidar" Scanner

[![Build](https://img.shields.io/badge/build-PlatformIO-FF7F00?logo=platformio&logoColor=white)](https://platformio.org/)
[![Framework](https://img.shields.io/badge/framework-Arduino-00979D?logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Platform](https://img.shields.io/badge/platform-AVR%20%7C%20ATmega328P-00979D)](https://www.microchip.com/en-us/product/ATmega328P)
[![Board](https://img.shields.io/badge/board-Arduino%20Uno-00979D?logo=arduino&logoColor=white)](https://docs.arduino.cc/hardware/uno-rev3/)
[![Language](https://img.shields.io/badge/language-C-A8B9CC)](https://en.wikipedia.org/wiki/C_(programming_language))
[![Architecture](https://img.shields.io/badge/architecture-layered%20(MCAL%2FHAL%2FAPP)-blue)](#software-architecture)

[![Last Commit](https://img.shields.io/github/last-commit/Abdelkarim13/AVR-Lidar-Scanner)](https://github.com/Abdelkarim13/AVR-Lidar-Scanner/commits)
[![Repo Size](https://img.shields.io/github/repo-size/Abdelkarim13/AVR-Lidar-Scanner)](https://github.com/Abdelkarim13/AVR-Lidar-Scanner)
[![Open Issues](https://img.shields.io/github/issues/Abdelkarim13/AVR-Lidar-Scanner)](https://github.com/Abdelkarim13/AVR-Lidar-Scanner/issues)

A layered AVR firmware project (PlatformIO + Arduino framework) that sweeps an ultrasonic distance sensor with a servo to scan the surrounding area, with LED and buzzer feedback on obstacle detection.

> **Note on naming:** the sensor driven by this firmware (Trigger/Echo pins) is an **ultrasonic (SONAR) sensor**, the HC‑SR04 — not a true laser LIDAR. The project is referred to as a "Lidar Scanner" for familiarity, but the underlying sensing technology is ultrasonic time-of-flight.

## Overview

The firmware targets an **Arduino Uno (ATmega328P)** and is built with **PlatformIO** using the Arduino framework, while driving every peripheral through custom, low-level register access (direct `TCCRx`, `DDRx`, `PORTx`, `UCSR0x` manipulation) rather than Arduino's high-level APIs (`digitalWrite`, `Servo.h`, `Serial`, etc.).

The project is organized into a classic three-layer embedded architecture:

- **MCAL** (Microcontroller Abstraction Layer) — direct register-level drivers: `GPIO`, `Timer`
- **HAL** (Hardware Abstraction Layer) — peripheral-specific drivers built on MCAL: `Servo`, `Ultrasonic`, `UART`
- **APP** (Application Layer) — top-level scan logic in `main.c` tying every HAL driver together

### How it works

1. The servo continuously sweeps between **30°–150°**, one step (~1°) at a time, driven by a Timer1 tick — `Servo_Update()` never blocks the main loop.
2. At every step, `Gen_Trigger()` fires a 10 µs pulse on the ultrasonic sensor's **Trigger** pin.
3. The **Echo** pin's rising/falling edges are captured on an external interrupt (`INT1`), and Timer2 measures the pulse width.
4. `Ultrasonic_GetDistance()` converts that pulse width into centimeters (the standard HC‑SR04 `duration / 58` formula).
5. If the measured distance falls between **2 cm and 30 cm**, the firmware flags an obstacle: a Timer0-driven interrupt then blinks the **LED** and pulses the **Buzzer** together, roughly twice a second (every ~0.5 s). Outside that range, both outputs are held low.

## Software Architecture

```
┌─────────────────────────────┐
│   APP (main.c)              │  scan loop, detection threshold, orchestration
└───────────────┬─────────────┘
                 │ calls
┌───────────────▼─────────────┐
│   HAL                       │
│   Servo/   Ultrasonic/  UART│  sweep angle math, trigger/echo + distance,
│                              │  serial byte/string/number/float helpers
└───────────────┬─────────────┘
                 │ built on
┌───────────────▼─────────────┐
│   MCAL                      │
│   GPIO/   Timer/            │  raw pin I/O, Timer0/1/2 configuration & ISRs
└───────────────┬─────────────┘
                 │ drives
         ATmega328P registers
   (DDRx, PORTx, PINx, TCCRx, UCSR0x, EICRA...)
```

- **Timer1** generates the standard 50 Hz servo PWM on `OC1A`, while its overflow and `OCR1B` compare-match interrupts share a 10 ms tick that steps the sweep angle — keeping the sweep smooth without any blocking delay in the main loop.
- **Timer2** free-runs as the echo-pulse stopwatch: it starts on the echo rising edge and its overflow count + final `TCNT2` snapshot give the pulse duration.
- **Timer0** overflows roughly every 16 ms and is used purely as the LED/buzzer blink clock when an obstacle is detected.
- **UART** is initialized at 9600 baud with `UART_SendByte/String/Number/Float` helpers ready to use, but `APP/main.c` doesn't call them yet, so no readings are currently streamed to the serial monitor — see [Known Limitations](#known-limitations--next-steps).

## Hardware / Pin Mapping

| Signal          | Port | Pin (AVR) | Arduino Uno | Direction | Purpose                                              |
|-----------------|------|-----------|-------------|-----------|-------------------------------------------------------|
| LED             | D    | PD5       | D5          | Output    | Visual obstacle indicator (blinks ~2 Hz via Timer0)   |
| Buzzer          | D    | PD4       | D4          | Output    | Audible obstacle indicator (blinks with the LED)      |
| Echo            | D    | PD3       | D3          | Input     | Ultrasonic echo pulse, captured on `INT1`              |
| Trigger         | D    | PD7       | D7          | Output    | Ultrasonic 10 µs trigger pulse                         |
| Servo           | B    | PB1       | D9          | Output    | Sweeps the ultrasonic sensor (Timer1 PWM, `OC1A`)      |
| UART TX / RX    | D    | PD1 / PD0 | D1 / D0     | Output/Input | Hardware USART, 9600 baud (shared with USB-serial)  |

> `PB1` on the ATmega328P corresponds to a hardware Timer1 PWM output (`OC1A`), the typical choice for servo control. `INT1` is the external interrupt tied to `PD3`, used instead of polling to catch the echo edges precisely.

## Project Structure

```
.
├── platformio.ini
├── project_schem.jpg        # Fritzing wiring diagram (Uno + HC-SR04 + servo + LED + buzzer)
├── APP/
│   └── main.c                # Application layer — main scan loop: sweep, trigger, measure, detect, alert
├── HAL/
│   ├── Servo/
│   │   ├── servo.h
│   │   └── servo.c           # Angle <-> pulse-width mapping, sweep range & step logic (built on MCAL/Timer1)
│   ├── Ultrasonic/
│   │   ├── Ultrasonic.h
│   │   └── Ultrasonic.c       # Trigger generation, INT1 echo capture, distance calculation
│   └── UART/
│       ├── uart.h
│       └── uart.c             # USART driver: byte/string/number/float transmit helpers (9600 baud)
└── MCAL/
    ├── GPIO/
    │   ├── gpio.h              # Port/pin/state definitions and function prototypes
    │   └── gpio.c              # Low-level digital I/O driver (read/write/toggle/direction)
    └── Timer/
        ├── timer.h
        └── timer.c              # Timer0 (blink clock), Timer1 (servo PWM + step tick), Timer2 (echo timing)
```

## Circuit Diagram

![Wiring schematic: Arduino Uno, HC-SR04, servo, LED and buzzer](project_schem.jpg)

## Requirements

- [PlatformIO](https://platformio.org/) (CLI or IDE extension for VS Code)
- Arduino Uno board (or ATmega328P-based equivalent)
- USB cable for programming and serial monitoring
- HC-SR04 (or compatible) ultrasonic sensor
- Standard hobby servo (e.g., SG90 / DGServo 9g)
- LED + current-limiting resistor, buzzer, 220 Ω resistor (see schematic)

## Building

```bash
pio run
```

## Uploading

```bash
pio run --target upload
```

## Monitoring Serial Output

```bash
pio device monitor
```

This connects at **9600 baud** as configured in `platformio.ini` — see [Known Limitations](#known-limitations--next-steps) regarding current serial output.

## Wiring Summary

- Ultrasonic **Trig** → **D7 (PD7)**, **Echo** → **D3 (PD3)**
- **Servo** signal → **D9 (PB1)**
- **LED** (with current-limiting resistor + diode) → **D5 (PD5)**
- **Buzzer** → **D4 (PD4)**
- Power the servo and ultrasonic sensor per their datasheet requirements — many need a separate 5V supply capable of more current than a single MCU pin can safely source
- Full wiring is shown in [`project_schem.jpg`](project_schem.jpg) above