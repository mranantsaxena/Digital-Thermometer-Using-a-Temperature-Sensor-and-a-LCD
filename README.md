# Digital Thermometer 🌡️

A digital thermometer project built using Arduino UNO, TMP36 temperature sensor, and a 16x2 LCD display. The circuit is simulated in Tinkercad.

Simulation Link : https://www.tinkercad.com/things/efVL3y2DsyR-digital-thermometer-?sharecode=0cw_wQQ4O_i64OOF-dDQJTTLOY62-o73skaNmDiiBbM

## Components Used
- Arduino UNO
- TMP36 Temperature Sensor
- 16x2 LCD Display
- Potentiometer (250 ohm)
- Resistor (250 ohm)
- Breadboard
- Jumper Wires

## Circuit Connections

### TMP36 Sensor
| TMP36 Pin | Connect To |
|-----------|-----------|
| Left pin | 5V |
| Middle pin | Arduino A0 |
| Right pin | GND |

### LCD Display
| LCD Pin | Connect To |
|---------|-----------|
| VSS (pin 1) | GND |
| VDD (pin 2) | 5V |
| V0 (pin 3) | Potentiometer middle pin |
| RS (pin 4) | Arduino pin 12 |
| RW (pin 5) | GND |
| EN (pin 6) | Arduino pin 11 |
| D4 (pin 11) | Arduino pin 5 |
| D5 (pin 12) | Arduino pin 4 |
| D6 (pin 13) | Arduino pin 3 |
| D7 (pin 14) | Arduino pin 2 |
| A (pin 15) | 5V via 250 ohm resistor |
| K (pin 16) | GND |

### Potentiometer
| Pot Pin | Connect To |
|---------|-----------|
| Left pin | GND |
| Middle pin | LCD V0 |
| Right pin | 5V |

## How It Works
The TMP36 sensor reads the analog temperature and sends it to Arduino pin A0. The Arduino converts the raw analog value to Celsius using the TMP36 formula and displays the result in real time on the 16x2 LCD. The potentiometer controls the contrast of the LCD display.

## Code

```cpp
#include <LiquidCrystal.h>

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);
int degree;
double realdegree;

void setup() {
  lcd.begin(16, 2);
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Digital Thermo:");
}

void loop() {
  degree = analogRead(0);
  realdegree = (double)degree / 1024;
  realdegree *= 5;
  realdegree -= 0.5;
  realdegree *= 100;

  lcd.setCursor(0, 1);
  String output = String(realdegree) + String((char)223) + "C";
  lcd.print(output);
}
```

## How The Code Works
- `analogRead(0)` reads the raw value from TMP36 on pin A0
- The raw value is converted to voltage by dividing by 1024 and multiplying by 5
- 0.5 is subtracted to offset the TMP36 baseline voltage
- Multiplying by 100 converts voltage to Celsius
- The result is displayed on the LCD with the degree symbol

## Simulation
This project is simulated using Tinkercad Circuits. You can view and test the circuit without any physical hardware.
