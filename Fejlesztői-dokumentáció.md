## Feladat
Napjainkban egyre nagyobb és nagyobb mértéket ölt azon emberek száma, akik kénytelenek napról-napra gyógyszerekkel együtt élni valamilyen tartós betegség, rendellenesség miatt. Vannak, akik könnyedén megjegyzik, szinte mindennapos rutinná válik számukra ezen gyógyszerek bevétele.

Sokaknak viszont nehéz a sok fejben tartandó, más, fontos dolog mellett a gyógyszer ugyanakkori bevételét is fejben tartani. Az általam tervezett, illetve összeépített készülék ebben próbál segíteni nemcsak idősebb, hanem fiatalabb honfitársaimnak.

## Tervezési fázis
## Felhasznált elemek
### Hardver specifikációk
* 1 db Arduino Uno Rev3 mikrokontroller
* 1 db KC-1602-GB típusú, karakteres LCD kijelző (16x2, ZÖLD-SÁRGA, háttérvilágítással)
* 1 db LCD-I2C-IF I2C/IIC interfész adapter modul LCD kijelzőhöz - PCF8574
* 1 db DS3231 óramodul
* 1 db dugaszolható próbapanel, Tru Components 0165-40-4-27020
* 1 db dugaszolható próbapanel (8,5 x 5,5 cm; 400 lyuk)
* 5 db nyomógomb (5 x 0.7mm)
* 14 db férfi-férfi csatlakozós jumper kábel Arduino-hoz
* 13 db női-férfi csatlakozós jumper kábel Arduino-hoz
* 1 db passzív csengő
* 1 db PulseSensor pulzusszenzor
* áramellátáshoz: vagy 1 db 9V-os elem a mellékelt csatlakozóra csatlakoztatva, vagy hálózati adapter konnektorhoz csatlakoztatva (javasolt bemeneti feszültség: 220-240V AC; 50/60 Hz, kimeneti feszültség: 9V DC)

### Szoftver specifikáció
* Arduino IDE 1.8.16 (https://www.arduino.cc/en/software)

## Áramköri rajzok
### Klasszikus áramköri rajz
### Wiring diagram
![Wiring diagram](https://github.com/vboroka/pill_reminder/blob/main/wiring%20diagram.jpeg)

## C++ kód elemzése
### Könyvtárak tartalmazása:
* LCD kijelző az I2C modullal: LiquidCrystal_I2C.h
* RTC DS3231 modul: RTClib.h
* PulseSensor pulzusszenzor: PulseSensorPlayground.h

#include <Wire.h><br>
#include <LiquidCrystal_I2C.h><br>
#include "RTClib.h"<br>
#include <stdio.h><br>
#include <ctype.h><br>
#define USE_ARDUINO_INTERRUPTS true<br>
#include <PulseSensorPlayground.h>

### I2C modul elérséi címének beállítása (objektum létrehozásával), ill. RTC DS3231 objektum létrehozása
LiquidCrystal_I2C lcd(0x27, 20, 4);<br>
RTC_DS3231 rtc;

## Tesztelés
## Képek a kész projektről