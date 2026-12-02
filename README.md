# AI-Based Multi-Sensor Early Warning and Automatic Charging Cut-Off System for EV Battery Thermal Runaway

## Project Overview

This project is an embedded-system prototype designed to improve
electric vehicle (EV) battery safety by monitoring conditions that may
indicate overheating or a potential thermal runaway event.

The system uses an **ESP32 microcontroller** and multiple sensors to
monitor battery temperature, smoke/gas, voltage, and current. When
sensor readings cross configured safety thresholds, it provides an alert
through a buzzer and LED indicators, displays system status on an OLED,
and can activate a relay to disconnect the charging supply.

The ESP32's Wi-Fi and Bluetooth capabilities can also support future
remote monitoring or IoT dashboard integration.

> **Safety note:** This is an academic prototype, not a certified
> Battery Management System (BMS). Do not connect it to a real EV
> battery or high-voltage charging circuit without proper engineering
> design, isolation, protection, and supervision. Demonstrate using a
> low-voltage test setup.

## Objectives

-   Monitor important battery parameters in real time.
-   Detect abnormal temperature and smoke/gas conditions.
-   Provide early warning using audible and visual alerts.
-   Demonstrate automatic charging cut-off through a relay.
-   Explore multi-sensor monitoring for EV battery protection using
    ESP32.

## Key Features

-   ESP32-based monitoring and control
-   Temperature monitoring
-   Smoke/gas detection
-   Voltage and current monitoring
-   Sensor-based hazard indication
-   Buzzer and LED warning
-   OLED display for readings and system status
-   Relay-based charging cut-off demonstration
-   Potential Wi-Fi/Bluetooth connectivity for future IoT monitoring

## Hardware Components

Update this list to match the exact components used in your
implementation.

-   ESP32 development board
-   Temperature sensor (for example, DHT11)
-   Smoke/gas or fire detection sensor
-   Voltage sensor module
-   Current sensor module
-   Relay module
-   OLED display
-   Buzzer
-   LED indicators
-   Connecting wires and prototype board
-   Low-voltage demonstration power supply

## Software and Tools

-   Arduino IDE or another ESP32-compatible development environment
-   Embedded C / C++
-   ESP32 board support package
-   Sensor libraries as required by the selected hardware

## How It Works

1.  The ESP32 reads the sensor values.
2.  The readings are compared with configured safety limits.
3.  If an abnormal condition is detected, the system indicates a
    warning.
4.  The buzzer and LED provide an alert, and the OLED displays the
    readings or warning state.
5.  If the charging cut-off condition is met, the relay is activated to
    demonstrate disconnecting the charging path.

## System Flow

``` text
Sensors
  ├── Temperature
  ├── Smoke / Gas
  ├── Voltage
  └── Current
       |
       v
      ESP32
       |
       v
Safety Threshold / Risk Assessment
       |
       ├── Normal → Display readings
       |
       └── Abnormal → Alert + Display warning
                         |
                         v
                 Relay Cut-Off Demo
```

## Repository Structure

``` text
EV-Battery-Thermal-Safety/
├── README.md
├── code/
│   └── ev_battery_monitor.ino
├── circuit/
│   └── circuit_diagram.png
├── images/
│   └── project_prototype.jpg
└── docs/
    └── project_report.pdf
```

Create these folders and add your actual ESP32 source code, circuit
diagram, project photographs, and report. Remove any placeholder files
or folder names that do not apply.

## Results

Add your actual measured sensor readings, threshold values, testing
observations, and photographs here after testing the prototype.

## Future Improvements

-   Add a calibrated battery risk score.
-   Use a more accurate temperature sensor suitable for battery
    monitoring.
-   Use ESP32 Wi-Fi to send alerts to an IoT dashboard or mobile
    application.
-   Add remote monitoring of battery parameters.
-   Improve sensor fault detection and system diagnostics.
-   Integrate with a properly designed and certified BMS architecture.

## Author

**T. Chandra**\
B.Tech -- Electronics and Communication Engineering

## Disclaimer

This project is intended for educational and demonstration purposes. It
does not replace a commercial or certified EV Battery Management System.
Battery packs and charging circuits can be hazardous; use a safe
low-voltage prototype and follow appropriate electrical safety
practices.
