# ESP32 I²C Scanner using PlatformIO

This project demonstrates how to **scan and detect I²C devices connected to an ESP32** using the Arduino framework in PlatformIO.

The program checks all possible I²C addresses and prints the addresses of detected devices to the **Serial Monitor**.

---

# Table of Contents

- [Overview](#overview)
- [Hardware Requirements](#hardware-requirements)
- [Wiring](#wiring)
- [Code](#code)
- [Code Explanation](#code-explanation)
- [Running the Program](#running-the-program)
- [Example Output](#example-output)
- [Why I²C Scanning is Useful](#why-i²c-scanning-is-useful)

---

# Overview

I²C (Inter-Integrated Circuit) is a communication protocol that allows multiple devices to communicate using only **two wires**:

- **SDA** – Serial Data  
- **SCL** – Serial Clock  

Each device connected to the bus has a **unique address**.

This program scans the bus and detects which addresses respond.

---

# Hardware Requirements

- ESP32 development board
- I²C device (for example: LCD with PCF8574 module)
- Jumper wires

---

# Wiring

Example connection for an **I²C LCD module**:

| LCD Pin | ESP32 Pin |
|-------|-------|
| VCC | 5V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

These pins are the **default I²C pins for ESP32**.

---

# Code

```cpp
#include <Arduino.h>
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin(21,22);

  Serial.println("Scanning I2C...");

  for(int i=1;i<127;i++){
    Wire.beginTransmission(i);
    if(Wire.endTransmission()==0){
      Serial.print("Device found at: 0x");
      Serial.println(i,HEX);
    }
  }
}

void loop(){}
```

---

# Code Explanation

## Include Arduino Library

```cpp
#include <Arduino.h>
```

Provides core Arduino functionality such as:

- `setup()`
- `loop()`
- `Serial` communication functions

---

## Include I²C Library

```cpp
#include <Wire.h>
```

The **Wire library** enables I²C communication between the ESP32 and other devices.

---

## Setup Function

```cpp
void setup() {
```

The `setup()` function runs **once when the ESP32 boots**.

---

## Start Serial Communication

```cpp
Serial.begin(115200);
```

Initializes serial communication at **115200 baud rate** so messages can be printed to the Serial Monitor.

---

## Initialize I²C Bus

```cpp
Wire.begin(21,22);
```

Starts the I²C bus using:

- **GPIO21 → SDA**
- **GPIO22 → SCL**

---

## Print Start Message

```cpp
Serial.println("Scanning I2C...");
```

Displays a message indicating the scanning process has started.

---

## Scan All Possible I²C Addresses

```cpp
for(int i=1;i<127;i++){
```

I²C addresses range from **1 to 127**, so the loop checks every possible address.

---

## Start Transmission to Address

```cpp
Wire.beginTransmission(i);
```

Attempts to start communication with the device at address `i`.

---

## Check if Device Responds

```cpp
if(Wire.endTransmission()==0){
```

`Wire.endTransmission()` returns:

| Value | Meaning |
|------|------|
| 0 | Device responded |
| non-zero | No device found |

---

## Print Device Address

```cpp
Serial.print("Device found at: 0x");
Serial.println(i,HEX);
```

If a device responds, its address is printed in **hexadecimal format**.

Example:

```
Device found at: 0x27
```

---

## Loop Function

```cpp
void loop(){}
```

The `loop()` function is empty because the scan only needs to run **once during startup**.

---

# Running the Program

### Upload the Code Using PlatformIO

```bash
pio run --target upload
```

### Open the Serial Monitor

```bash
pio device monitor
```

---

# Example Output

```
Scanning I2C...
Device found at: 0x27
```

This indicates that a device (such as an **I²C LCD module**) was detected at address **0x27**.

---

# Why I²C Scanning is Useful

Many I²C devices allow configurable addresses.  
Running a scanner helps identify the **correct address before writing the main program**.

Common I²C addresses:

| Device | Address |
|------|------|
| LCD (PCF8574) | 0x27 or 0x3F |
| BME280 sensor | 0x76 |
| RTC DS3231 | 0x68 |

---

# License

This project is **open source** and can be freely used for learning and development.