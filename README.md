# Hussam Ali

**Embedded Hardware & Firmware Engineer** · Baghdad, Iraq · [LinkedIn](https://www.linkedin.com/in/hussam-ali-a12286451)

I design embedded control computers: the schematic, the PCB, and the firmware that runs on them.

---

## What I do

| Area | Details |
|---|---|
| **Hardware design** | Schematic, PCB layout and fabrication files in Altium Designer |
| **Board bring-up** | First power-up, bootloader, clocks, storage, USB, Ethernet, SPI and I²C devices |
| **Firmware** | Bare-metal drivers in C written from the reference manual, and RTOS-based firmware on STM32 |
| **Debugging** | Tracing a fault to its source: firmware, bus, wiring or the chip itself |

---

## Professional work

I design and bring up custom control computers based on the **STM32H7** (Cortex-M7), from the first schematic to testing in the field.

This work belongs to my employer, so it is not published here. The projects below are my own and are open to read.

---

## Selected projects

### [STM32F7 bare-metal drivers](https://github.com/hussamalbahadli/STM32F7-MCU-Evaluation-Board-DES)
`C` `Cortex-M7` `Keil` · 2026, in progress

Drivers for the STM32F746ZG written from the reference manual, without HAL or CubeMX. RCC, GPIO, SysTick, NVIC and EXTI so far, with a hand-written startup file and one example per driver.

### [AVR evaluation board](https://github.com/hussamalbahadli/AVR-MCU-Evaluation-Board-PCB)
`Altium Designer` `ATmega32` · 2024

A 230 × 200 mm training board with an on-board USB programmer, displays, RS232, RS485, sensors and motor drivers. It has its own [driver library](https://github.com/hussamalbahadli/AVR-MCU-Evaluation-Board-DES) with examples and Proteus simulations.

<img src="https://raw.githubusercontent.com/hussamalbahadli/AVR-MCU-Evaluation-Board-PCB/main/Doc/Image/AVR%20MCU%20Evaluation%20Board%20Above.png" alt="3D view of the AVR evaluation board" width="480">

### [Automatic fan controller](https://github.com/hussamalbahadli/AFC-Automatic-Fan-Controller)
`PIC16F887` `ATmega328P` `Altium Designer` · 2022 to 2024

A temperature-controlled fan driver with thermistor sensing, PWM control and a fail-safe alarm. The second version is a full redesign on a 40 × 55 mm board, built and used in the field.

### PTZ camera controller
`STM32F103` `RS485` `Pelco-D` · 2026, private repository

A replacement control board for pan/tilt cameras, driving the motors from a joystick, recorder or PC. Three units built and working. A custom PCB is in design.

---

## Teaching

I have taught embedded C, embedded systems and PCB design to engineering students.

---

## Tools

**Languages:** C, Embedded C  
**Microcontrollers:** STM32 (F1, F7, H7), AVR, PIC  
**Hardware:** Altium Designer, Proteus  
**Software:** Keil uVision, Microchip Studio, Git
