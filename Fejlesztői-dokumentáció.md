## Feladat
Napjainkban egyre nagyobb és nagyobb mértéket ölt azon emberek száma, akik kénytelenek napról-napra gyógyszerekkel együtt élni valamilyen tartós betegség, rendellenesség miatt. Vannak, akik könnyedén megjegyzik, szinte mindennapos rutinná válik számukra ezen gyógyszerek bevétele.

Sokaknak viszont nehéz a sok fejben tartandó, más, fontos dolog mellett a gyógyszer ugyanakkori bevételét is fejben tartani. Az általam tervezett, illetve összeépített készülék ebben próbál segíteni nemcsak idősebb, hanem fiatalabb honfitársaimnak.

## Tervezési fázis
A gyógyszerjelző készülékhez nagypapám mindennapos szokása nyomán jött meg az első ihlet, ami végül valódi, kézzel fogható projektté teljesedett ki. Alapötletként egy ébresztőórához hasonló, jelző-készülék volt a fejemben, így kanyarodtam el ebbe az irányba.

Először csak magamnak vázoltam fel a projekthez szükséges hardver- és szoftverelemeket, illetve rendeltem meg és telepítettem őket. Ameddig a hardveres komponensek meg nem érkeztek, kihasználtam az időt a fejlesztői környezet, az Arduino IDE megismerésével, C++-os tudásom felelevenítésével. Ezen felül utána olvastam a különféle alkotóelemek helyes Arduinóhoz kötésének, hogy melyik csatlakozó mit is takar valójában.

Amint megérkeztek a kézzel fogható alkatrészeim, munkának is láttam. Igaz, hogy sokszor vért izzadva, többszörös újrakábelezés után, de sikerült minden komponenst hozzákötnöm az Arduinohoz úgy, hogy működőképesek is lettek.

Ezután következett a szoftveres szakasz. Ahogy előbb is említettem, a hardveres alkatrészekre várva már ki is gondoltam az alapötletet: miszerint, hogy egy RTC DS3231 típusú modullal íratom ki az aktuális időt (a modul áramforrás elvesztése alatt is számolja az időt, így azt nem kell újra és újra beállogatni). A kijelző másik felén pedig egy, a felhasználó által, a nyomógombokat használva beállítható időpont helye lenne. Amint ez a kettő megegyzezik, a kis csengő pontosan 1 percen át jelez éles hangon, felkeltve ezzel a figyelmet magára.

Eme projektet fejlesztettem tovább egy plusz funkcióval, amely, tekintve, hogy gyógyszert szedő honfitársainknak készült, nem utolsó funkció. A felhasználó ujját az alábbiakban megadott módon ráhelyezi a kis szívecske-mintás felületre, majd nyomva tartja az alábbiakban feltűntetett gombot. Amint a műszer érzékeli a pulzust, kijelzi azt – fontos megjegyezni, hogy az első egypár mért érték fals értéket mutathat (vagy túl magas, vagy túl alacsony). Ez a bekalibrálással magyarázható, így végezzünk el egypár mérést a helyes eredmény érdekében.

![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1902.PNG)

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

### LCD I2C - Arduino

* GND - GND (Vin melletti)
* VCC - 5V
* SDA - A4
* SCL - A5

### RTC DS3231 - Arduino

* SCL - A5
* SDA - A4
* VCC - 5V
* GND - GND (Vin melletti)

### Pulzus-szenzor - Arduino

* GND - GND 
* VCC - 5V 
* Signal - A0

### Csengő - Arduino

* Egyik - digitális 3
* Másik - GND (5V melletti)

### Gombok - Arduino
* Digitális pin 5 - 1. gomb
* Digitális pin 6 - 2. gomb
* Digitális pin 7 - 3. gomb
* Digitális pin 9 - 4. gomb
* Digitális pin 10 - 5. gomb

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

### Változók deklarálása, pulzusmérő-objektum létrehozása
const int PulseWire = 0;<br>
int Threshold = 550;<br>
int ahours = 0;<br>
int amins = 0;<br>

PulseSensorPlayground pulseSensor;

### setup() függvény: 
* soros port és LCD kijelző indítása, beállítása
* nyomógombok és csengő csatlakozási helyének deklarálása

void setup(){<br>
  Serial.begin(9600);<br>
  lcd.init();<br>
  lcd.backlight();<br>
  lcd.clear();<br>
  lcd.print("00:00");<br>
  lcd.setCursor(10, 0);<br>
  lcd.print("00:00");<br>
  lcd.setCursor(0, 1);<br>
  lcd.print("Ido");<br>
  lcd.setCursor(10, 1);<br>
  lcd.print("Jelzes");<br>

  pinMode(5, INPUT);<br>
  pinMode(7, INPUT);<br>
  pinMode(6, INPUT);<br>
  pinMode(3, OUTPUT);<br>
  pinMode(10, INPUT);<br>

  digitalWrite(5, HIGH);<br>
  digitalWrite(7, HIGH);<br>
  digitalWrite(6, HIGH);<br>
  digitalWrite(3, LOW);<br>
  digitalWrite(10, HIGH);<br>

  pulseSensor.analogInput(PulseWire);<br>
  pulseSensor.setThreshold(Threshold);<br>

  if (pulseSensor.begin()){<br>
    Serial.println("PulseSensor objektum létrehozva!");<br>
  }<br>

  pinMode(9, INPUT);<br>
  digitalWrite(9, HIGH);<br>
}<br>

### loop() függvény
* pulzus-szenzor működése
* jelzés beállítása, ha egyezik az aktuális idővel, jelzés a csengőn keresztül

void loop(){<br>
  //RTC, pulzus<br>
  DateTime now = rtc.now();<br>
  int myBPM = pulseSensor.getBeatsPerMinute();<br>
  //Pulzus-szenzor<br>
  while(digitalRead(9) == LOW){<br>
    if (pulseSensor.sawStartOfBeat()){<br>
      lcd.clear();<br>
      lcd.setCursor(0,0);<br>
      lcd.print("Pulzus: ");<br>
      lcd.print(myBPM);<br>
    }<br>
    delay(20);<br>
  }<br>
  //Képernyő-tisztítás<br>
  if(digitalRead(10) == LOW){<br>
    lcd.clear();<br>
  }<br>
  //Jelzést beállító kód<br>
  while (digitalRead(5) == LOW){<br>
    lcd.setCursor(10, 1);<br>
    lcd.print("Jelzes");<br>
    lcd.setCursor(10, 0);<br>
    if (digitalRead(6) == LOW){<br>
      ahours++;<br>
    }else if (digitalRead(7) == LOW){<br>
      amins++;<br>
    }<br>
    lcd.setCursor(10, 0);<br>
    //Kódrész, mely a 00:00-s időformátumot beállítja<br>
    if (ahours < 10){<br>
      lcd.print("0");<br>
      lcd.print(ahours);<br>
    }else{<br>
      lcd.print(ahours);<br>
    }<br>
    lcd.print(":");<br>
    if (amins < 10){<br>
      lcd.print("0");<br>
      lcd.print(amins);<br>
    }else{<br>
      lcd.print(amins);<br>
    }<br>
    //24 órás időformátum variálása<br>
    if (amins > 59){<br>
      ahours++;<br>
      amins = 0;<br>
    }<br>
    if (ahours > 23){<br>
      ahours = 0;<br>
    }<br>
  delay(500);<br>
  }<br>
  //Aktuális idő beállítása<br>
  lcd.setCursor(0, 1);<br>
  lcd.print("Ido");<br>
  lcd.setCursor(0, 0);<br>
  if (now.hour() < 10){<br>
    lcd.print('0');<br>
    lcd.print(now.hour(), DEC);<br>
  }else{<br>
    lcd.print(now.hour(), DEC);<br>
  }<br>
  lcd.print(':');<br>
  if (now.minute() < 10){
    lcd.print('0');<br>
    lcd.print(now.minute(), DEC);<br>
  }else{<br>
    lcd.print(now.minute(), DEC);<br>
  }<br>
  //Ha aktuális idő és jelzés ideje egyezik<br>
  if (ahours == now.hour() && amins == now.minute() && amins != 0){<br>
    for (int i = 0; i < 1; i++){<br>
      tone(3, 500);<br>
      delay(500);<br>
      noTone(3);<br>
      delay(200);<br>
    }<br>
  }<br>
}<br>

## Tesztelés
A tesztelés a következő lépésekben lett elvégezve (ezeket szemléltetik az egyre részletesebb kódok a .ino commitokban):
1. LCD kijelzőre való kiíratás.
2. RTC DS3231 modul kipróbálása: soros portra való kiíratás.
3. RTC DS3231 idő-kiírása I2C LCD kijelzőre.
4. RTC DS3231 óramodul és szöveg egyidejű kiíratása I2C LCD kijelzőre.
5. RTC DS3231 óramodul és szöveg egyidejű kiíratása I2C LCD kijelzőre 2.
6. Nyomógomb tesztelése.
7. Két nyomógomb tesztelése.
8. Óra és perc tesztváltozók növelése gombnyomásra.
9. Pulzus kiíratása soros portra.
10. Pulzus kiíratása LCD kijelzőre.
11. Alap gyógyszerjelző program - még a pulzusjelző opció nélkül.
12. Teljes gyógyszerjelző program - immáron a pulzusjelző opcióval együtt.

## Képek a kész projektről
* A teljes projekt áramtalan állapotban:  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1891.png)  

* A teljes projekt áramforrásra kapcsolva:  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1897.png)  

* A két fajta áramforrás:  
1. 9V-os elem  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1890.png)  

2. Hálózati adapter  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1904.png)  

* Pulzus a kijelzőn:  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1900(1).PNG)  

* Megfelelő szög a pulzusméréshez:  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1902.PNG)  

* Aktuális idő és jelzés a kijelzőn:  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1898.png)  

* Kábelezésről 1-2 kép:  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1892.png)  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1893.png)  
![](https://github.com/vboroka/pill_reminder/blob/main/IMG_1896.png)  