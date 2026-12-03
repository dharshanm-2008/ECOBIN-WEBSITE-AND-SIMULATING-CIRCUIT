# 🌱 EcoBin – Smart Waste Management System



---

## 🌍 1. Project Overview

EcoBin is an innovative smart waste management system designed to improve waste monitoring and collection efficiency through technology. It uses an ESP32 microcontroller and an ultrasonic sensor to measure the waste level inside a dustbin.

The system automatically calculates the bin's filling percentage, displays its status on an LCD screen, and provides visual indications through three LEDs. When the bin reaches 85% capacity, an alert is generated to indicate that waste collection is required.

EcoBin aims to prevent overflowing dustbins, improve waste management practices, and contribute to a cleaner and more sustainable environment.

## 🎯 2. Project Objectives

- Develop an intelligent waste monitoring system.
- Monitor dustbin capacity using ultrasonic sensors.
- Identify normal, filling, and full-bin conditions.
- Display real-time waste-level information.
- Generate alerts when the dustbin reaches its capacity threshold.
- Promote efficient and sustainable waste management.

## 🖥️ 3. Technologies Used

| Technology            | Application          |
| --------------------- | -------------------- |
| Arduino IDE           | Embedded programming |
| ESP32                 | Main microcontroller |
| Wokwi                 | Circuit simulation   |
| C++                   | Programming language |
| HTML, CSS, JavaScript | Website development  |

## 🔧 4. Hardware Components

| Component                 |    Quantity | Purpose                               |
| ------------------------- | ----------: | ------------------------------------- |
| ESP32 DevKit V4           |           1 | Main controller                       |
| HC-SR04 Ultrasonic Sensor |           1 | Measures waste level                  |
| 16×2 I2C LCD              |           1 | Displays bin status                   |
| Green LED                 |           1 | Normal status                         |
| Yellow LED                |           1 | Filling status                        |
| Red LED                   |           1 | Full status                           |
| Resistors                 |           5 | Current limiting and voltage division |
| Connecting wires          | As required | Circuit connections                   |

## ⚙️ 5. Working Principle

1. The ultrasonic sensor measures the distance between the sensor and the waste surface.
2. The ESP32 receives and processes the distance readings.
3. The system calculates the waste filling percentage based on the bin height.
4. The LCD displays the current filling percentage and bin status.
5. LEDs indicate the condition of the dustbin.
6. When the bin reaches 85% capacity, an alert is generated through the Serial Monitor.
7. After cleaning, the alert automatically resets when the filling level drops below 30%.

## 🚦 6. Waste Level Indicators

| Waste Level | LED Indicator | Status  |
| ----------- | ------------- | ------- |
| Below 50%   | 🟢 Green      | NORMAL  |
| 50%–84%     | 🟡 Yellow     | FILLING |
| 85%–100%    | 🔴 Red        | FULL    |

## 🧮 7. Waste Capacity Calculation

The waste filling percentage is calculated using the following formula:

```cpp
Fill Percentage =
((BIN_HEIGHT - Distance) / BIN_HEIGHT) * 100
```

**Parameters:**

- BIN_HEIGHT = 100 cm
- Distance = Distance measured by the ultrasonic sensor.
- Fill Percentage = Calculated waste level.

The calculated value is restricted between 0% and 100%.

## 💻 8. ESP32 Arduino Source Code

The following program controls the ultrasonic sensor, LCD display, LED indicators, and full-bin alert system.

**File:** `sketch.ino`

```cpp
#include <LiquidCrystal_I2C.h>
LiquidCrystal_I2C lcd(0x27, 16, 2);

#define TRIG 5
#define ECHO 18
#define GREEN 25
#define YELLOW 26
#define RED 27

const int BIN_HEIGHT = 100;   // cm
bool alertSent = false;

float readDistance() {
  digitalWrite(TRIG, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG, LOW);
  long d = pulseIn(ECHO, HIGH, 30000);
  return d * 0.034 / 2;
}

void setup() {
  Serial.begin(115200);
  pinMode(TRIG, OUTPUT); pinMode(ECHO, INPUT);
  pinMode(GREEN, OUTPUT); pinMode(YELLOW, OUTPUT); pinMode(RED, OUTPUT);
  lcd.init(); lcd.backlight();
}

void loop() {
  float sum = 0;
  for (int i = 0; i < 5; i++) {
    sum += readDistance();
    delay(50);
  }

  float dist = sum / 5;

  int fill = constrain(
    (BIN_HEIGHT - dist) * 100 / BIN_HEIGHT,
    0, 100
  );

  digitalWrite(GREEN, fill < 50);
  digitalWrite(YELLOW, fill >= 50 && fill < 85);
  digitalWrite(RED, fill >= 85);

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Dustbin: ");
  lcd.print(fill);
  lcd.print("%");

  lcd.setCursor(0, 1);
  lcd.print(
    fill >= 85 ? "Status: FULL" :
    fill >= 50 ? "Status: FILLING" :
                 "Status: NORMAL"
  );

  if (fill >= 85 && !alertSent) {
    Serial.println(
      "ALERT: Dustbin full (" + String(fill) +
      "%). Municipality notified, cleaner assigned."
    );
    alertSent = true;
  }

  if (fill < 30) alertSent = false;

  delay(500);
}
```

## 🔌 9. Circuit Diagram Configuration

The circuit is designed using the ESP32 DevKit V4 and simulated using the Wokwi platform.

**File:** `diagram.json`

```json
{
  "version": 1,
  "author": "ECO SWAP",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {} },
    { "type": "wokwi-hc-sr04", "id": "sr", "top": -120, "left": -190, "attrs": { "distance": "60" } },
    { "type": "wokwi-lcd1602", "id": "lcd", "top": -150, "left": 170, "attrs": { "pins": "i2c" } },
    { "type": "wokwi-led", "id": "ledg", "top": 60, "left": 320, "attrs": { "color": "green" } },
    { "type": "wokwi-led", "id": "ledy", "top": 60, "left": 380, "attrs": { "color": "yellow" } },
    { "type": "wokwi-led", "id": "ledr", "top": 60, "left": 440, "attrs": { "color": "red" } },
    { "type": "wokwi-resistor", "id": "rg", "top": 130, "left": 310, "rotate": 90, "attrs": { "value": "220" } },
    { "type": "wokwi-resistor", "id": "ry", "top": 130, "left": 370, "rotate": 90, "attrs": { "value": "220" } },
    { "type": "wokwi-resistor", "id": "rr", "top": 130, "left": 430, "rotate": 90, "attrs": { "value": "220" } },
    { "type": "wokwi-resistor", "id": "r1k", "top": -20, "left": -90, "rotate": 90, "attrs": { "value": "1000" } },
    { "type": "wokwi-resistor", "id": "r2k", "top": 60, "left": -90, "rotate": 90, "attrs": { "value": "2000" } }
  ],
  "connections": [
    ["sr:VCC", "esp:VIN", "red", []],
    ["sr:GND", "esp:GND.1", "black", []],
    ["sr:TRIG", "esp:5", "yellow", []],
    ["sr:ECHO", "r1k:1", "green", []],
    ["r1k:2", "esp:18", "green", []],
    ["r1k:2", "r2k:1", "green", []],
    ["r2k:2", "esp:GND.1", "black", []],

    ["lcd:VCC", "esp:VIN", "red", []],
    ["lcd:GND", "esp:GND.2", "black", []],
    ["lcd:SDA", "esp:21", "blue", []],
    ["lcd:SCL", "esp:22", "blue", []],

    ["esp:25", "rg:1", "green", []],
    ["rg:2", "ledg:A", "green", []],
    ["ledg:C", "esp:GND.2", "black", []],

    ["esp:26", "ry:1", "yellow", []],
    ["ry:2", "ledy:A", "yellow", []],
    ["ledy:C", "esp:GND.2", "black", []],

    ["esp:27", "rr:1", "red", []],
    ["rr:2", "ledr:A", "red", []],
    ["ledr:C", "esp:GND.2", "black", []]
  ],
  "dependencies": {}
}
```

## 📍 10. ESP32 Pin Configuration

| ESP32 Pin | Connected Component |
| --------- | ------------------- |
| GPIO 5    | Ultrasonic TRIG     |
| GPIO 18   | Ultrasonic ECHO     |
| GPIO 21   | LCD SDA             |
| GPIO 22   | LCD SCL             |
| GPIO 25   | Green LED           |
| GPIO 26   | Yellow LED          |
| GPIO 27   | Red LED             |
| VIN       | Sensor and LCD VCC  |
| GND       | Common Ground       |

**Note:** The two resistors in the ultrasonic ECHO voltage divider reduce the 5V signal to approximately 3.3V, suitable for the ESP32 input.

## 🧪 11. Simulation and Testing

The project can be simulated using Wokwi.

**Simulation procedure:**

1. Open the Wokwi ESP32 simulator.
2. Add the ESP32 DevKit V4 and required components.
3. Configure the connections using `diagram.json`.
4. Paste the Arduino program into `sketch.ino`.
5. Start the simulation.
6. Change the ultrasonic sensor's simulated distance to observe different waste levels.
7. Verify the LCD readings, LED indicators, and Serial Monitor alerts.

## 🌟 12. Key Features

- Real-time waste-level monitoring.
- Automatic waste capacity calculation.
- Three-level LED indication.
- LCD-based status display.
- Full-bin alert generation.
- Automatic alert reset after cleaning.
- ESP32-based smart monitoring.

## 🚀 13. Future Enhancements

- IoT-based real-time monitoring.
- Website integration for live bin-status updates.
- GPS-based smart dustbin location tracking.
- Automated notifications to waste collection authorities.
- Centralized monitoring of multiple dustbins.
- Data analytics for optimized waste collection.

## 🌳 14. Expected Impact

EcoBin aims to improve waste collection efficiency, prevent overflowing dustbins, reduce environmental pollution, and encourage responsible waste disposal.

By combining embedded systems, sensor technology, and digital platforms, EcoBin provides a foundation for smarter and more sustainable waste management.

## 🏁 15. Conclusion

EcoBin demonstrates the potential of smart technology in solving real-world waste management challenges. Through sensor-based monitoring, automated status indication, and alert generation, the project supports efficient waste management and contributes to building cleaner and smarter communities.

---

\<p align="center">   \<b>🌱 ECOBIN – SMALL TECHNOLOGY, BIG ENVIRONMENTAL IMPACT 🌱\</b> \</p>

\<p align="center">   \<i>Building a smarter and greener tomorrow.\</i> \</p>
EcoBin/
│
├── README.md
│
├── simulation/
│   ├── sketch.ino
│   └── diagram.json
│
├── website/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
└── assets/
    ├── ecobin-banner.png
    ├── circuit-diagram.png
    └── project-images/
