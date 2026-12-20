# Smart Greenhouse Monitoring

An AI-based wireless monitoring system for a smart greenhouse. It was built as a graduation project in Communications Engineering.

The system is designed for small farmers: it uses low-cost Arduino boards and long-range wireless modules, and it works without an internet connection.

## How it works

The system has two units:

- **RTU (Remote Terminal Unit)** is installed inside the greenhouse. It reads the sensors, controls the fans and other outputs, and sends the readings over the wireless link.
- **MTU (Master Terminal Unit)** is at the farmer's location. It receives the readings, shows them on an LCD, and sends them to the farmer by SMS through a GSM module.

```
 Greenhouse                                   Farmer
┌──────────────┐    HC-12 wireless link    ┌──────────────┐
│ RTU          │ ────────────────────────► │ MTU          │
│ Arduino Nano │                           │ Arduino Nano │──► LCD
│ + sensors    │                           │ + GSM module │──► SMS
└──────────────┘                           └──────────────┘
```

## Features

- Temperature and humidity monitoring (DHT11)
- Light intensity (LDR), water TDS, water pH, and water level monitoring
- **Fuzzy Logic** controller for the temperature and humidity fans (`Fuzzy` library)
- Set-points for temperature and humidity chosen by the user with UP / DOWN / OK buttons
- 20x4 I2C LCD display on both units
- Periodic data report from the RTU to the MTU every 5 seconds
- SMS alerts to the farmer through the GSM module

## Hardware

- 2 x Arduino Nano (RTU and MTU)
- HC-12 wireless modules
- GSM module
- DHT11 temperature and humidity sensor
- TDS, pH, water level, and LDR sensors
- 20x4 I2C LCD (address `0x27`)
- Fans and push buttons (UP, DOWN, OK)

## Repository structure

```
.
├── RTU/
│   └── RTU.ino      # Greenhouse unit: sensors, fuzzy control, outputs, data report
├── MTU/
│   └── MTU.ino      # Farmer unit: receives data, shows it on the LCD, sends SMS
└── README.md
```

## Data format

The RTU sends one comma-separated line over the serial/wireless link:

```
humidity,temperature,light,tds,ph,level
```

## Libraries

Install these from the Arduino Library Manager:

- `Fuzzy` (eFLL)
- `LiquidCrystal_I2C`
- `DHT sensor library`
- `Wire` and `SoftwareSerial` (included with the Arduino IDE)

## Getting started

1. Open `RTU/RTU.ino` and upload it to the RTU board.
2. Open `MTU/MTU.ino`, replace `+20` in `sendSMS()` with the farmer's phone number (with country code), and upload it to the MTU board.
3. Power both units. On the RTU, set the target temperature and humidity with the UP / DOWN / OK buttons.

## Simulation

The circuits were simulated in Proteus (RTU and MTU as two Arduino Nanos), with a virtual serial connection between them through COMPIM and VSPE.

## Status

This is an early-stage student project. It is documented in a five-chapter graduation thesis, and the code and circuits are shared here so that other students and small farmers can reuse and improve them. Contributions and suggestions are welcome.

## Author

Razan Gamal, Communications Engineering
