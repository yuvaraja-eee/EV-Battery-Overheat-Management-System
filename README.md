[README_EV_Battery_Overheat_Management.md](https://github.com/user-attachments/files/36975545/README_EV_Battery_Overheat_Management.md)
# EV Battery Overheat Prevention and Management System

### Team WATT WHEELS \| KPR Institute of Engineering and Technology

An ESP32-based EV battery monitoring and overheat prevention prototype
designed to monitor battery temperature, voltage and current, provide
real-time information through an OLED display, and activate an auxiliary
cooling fan when the temperature exceeds a predefined threshold.

------------------------------------------------------------------------

## Project Overview

Electric vehicle batteries generate heat during charging and
discharging. Excessive temperature can affect battery performance,
reliability and safety.

This project introduces a smart monitoring prototype that continuously
monitors battery parameters and provides an early warning when the
temperature reaches a critical level.

The system uses an ESP32 microcontroller, temperature sensor, current
sensor, OLED display and relay-controlled cooling fan.

## Objectives

-   Monitor battery temperature in real time.
-   Measure battery voltage and current.
-   Display battery parameters using an OLED display.
-   Detect abnormal temperature conditions.
-   Automatically activate a cooling fan when required.
-   Provide an early warning for potential overheating.

## Hardware Components

  Component                    Purpose
  ---------------------------- --------------------------------
  ESP32 Development Board      Main controller
  DS18B20 Temperature Sensor   Temperature monitoring
  INA219 Sensor                Voltage and current monitoring
  OLED Display (SSD1306)       Real-time data display
  Relay Module                 Cooling fan control
  DC Cooling Fan               Auxiliary cooling
  12V Battery                  Power source
  Connecting Wires             Electrical connections

## Pin Connections

  Component          Pin    ESP32 Connection
  ------------------ ------ -------------------------------
  DS18B20            DATA   GPIO 4
  INA219             SDA    GPIO 21
  INA219             SCL    GPIO 22
  OLED               SDA    GPIO 21
  OLED               SCL    GPIO 22
  Relay              IN     GPIO 26
  Relay              VCC    5V / VIN
  Sensors and OLED   VCC    3.3V (as supported by module)
  All modules        GND    Common GND

**Note:** Verify the actual module voltage ratings and wiring before
powering the circuit. The INA219 must be connected in series with the
monitored load's positive supply path.

## Working Principle

1.  The DS18B20 sensor measures battery temperature.
2.  The INA219 module measures voltage and current.
3.  The ESP32 processes the sensor readings.
4.  The OLED displays the monitored parameters.
5.  When the temperature reaches the configured threshold, the system
    displays a warning and activates the cooling fan through the relay.
6.  When the temperature falls below the recovery threshold, the system
    returns to normal operation.

### Temperature Control Logic

-   **45°C or above:** Overheat warning and cooling fan ON.
-   **40°C or below:** Normal condition and cooling fan OFF.
-   **Between 40°C and 45°C:** Maintains the previous cooling state
    using hysteresis.

## Software Requirements

-   Arduino IDE
-   ESP32 Board Package
-   OneWire Library
-   DallasTemperature Library
-   Adafruit INA219 Library
-   Adafruit SSD1306 Library
-   Adafruit GFX Library

## Project Features

-   Real-time battery parameter monitoring.
-   Automatic temperature-based fan control.
-   OLED-based monitoring interface.
-   ESP32-based embedded control.
-   Early overheating warning.
-   Compact prototype suitable for educational demonstrations.

## Repository Structure

``` text
EV-Battery-Overheat-Management-System/
│
├── README.md
├── EV_Battery_Monitor.ino
├── EV_Battery_Project_Report.pdf
├── EV_Battery_Project_Poster.pdf
│
├── Circuit/
│   └── Circuit_Diagram.png
│
├── Photos/
│   └── Prototype_Photos/
│
└── Videos/
    └── Demonstration_Video_Link.txt
```

## Project Documentation

The repository can include:

-   Complete project report.
-   Electrical connection details.
-   Circuit diagram.
-   Project poster.
-   Arduino source code.
-   Prototype photographs.
-   Working demonstration video or link.

## Team Members

**Team WATT WHEELS**

-   Santhosh Kumar T
-   Yuvaraja A
-   Naveen Ishanth V
-   Nithish N
-   Jerlin Ida J

**Institution:** KPR Institute of Engineering and Technology,
Coimbatore, Tamil Nadu.

## Applications

-   Educational EV battery monitoring prototypes.
-   Battery temperature monitoring demonstrations.
-   Embedded systems and IoT learning.
-   Basic thermal management demonstrations.

## Future Improvements

-   Integration of multiple temperature sensors.
-   Cell-level voltage monitoring.
-   Battery cell balancing.
-   Wireless monitoring through a mobile application.
-   Improved fault detection and protection mechanisms.
-   Integration with a dedicated battery management system.

## Safety Disclaimer

This project is an educational prototype and is not a certified Electric
Vehicle Battery Management System (BMS).

It must not be used as the sole protection system for an actual EV
battery pack. Proper battery protection, fusing, thermal safeguards and
professionally designed battery management hardware are necessary for
real-world applications.

## Acknowledgement

We sincerely thank our institution, faculty members and project team for
their guidance and support in developing this EV Battery Overheat
Prevention and Management System.

------------------------------------------------------------------------

**Developed by Team WATT WHEELS**\
*KPR Institute of Engineering and Technology*\
*Engineering Innovation \| EV Battery Safety \| Embedded Systems*
