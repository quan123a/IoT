# IoT Home — ESP8266

Firmware is in `IoT.txt`. Copy it into an Arduino sketch named `IoT.ino` before
uploading, or rename the file to `.ino`. It creates the Wi-Fi access point:

| Setting | Value |
| --- | --- |
| SSID | `IoT home` |
| Password | `12345678` |
| Web address | `http://192.168.4.1/` |

## Required Arduino libraries

Install these through Arduino Library Manager before compiling:

- **ESP8266 board package** (which provides `ESP8266WiFi` and
  `ESP8266WebServer`)
- **DHT sensor library** by Adafruit (and its dependency, **Adafruit Unified
  Sensor**)
- **Servo** (included with the ESP8266 board package)

## Wiring

| Module | ESP8266 pin | Notes |
| --- | --- | --- |
| Relay controlling the fan | D1 | Firmware assumes an active-HIGH relay. Invert `setFan` if yours is active-LOW. |
| LED | D2 | Use a current-limiting resistor. |
| DHT11 data | D4 | Use the module's pull-up resistor, or add one as required by the bare DHT11. |
| Rain sensor digital output | D5 | Active-LOW is assumed. |
| Servo signal | D6 | Power the servo from a suitable external 5 V supply and connect grounds together. |
| IR sensor digital output | D7 | Active-LOW is assumed. |
| Buzzer | D0 | Use a transistor driver if the buzzer exceeds the GPIO current rating. |
| MQ135 analog output | A0 | **Never exceed the ESP8266 A0 input limit** (commonly 1 V on bare ESP8266; check your board's divider). |

The dashboard refreshes every two seconds. The IR sensor toggles the LED once per
falling edge, while the web buttons explicitly set it on or off. Rain closes the
drying cover and dry weather opens it; every cover movement starts a three-second
rain-input lockout. MQ135 readings at or above 550 enable the buzzer and display a
warning, while readings at or above 750 show a flashing critical alert. Adjust
these raw thresholds in the firmware after calibrating the sensor in its installed
location.
