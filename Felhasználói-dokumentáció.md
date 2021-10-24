## Feladat
Napjainkban egyre nagyobb és nagyobb mértéket ölt azon emberek száma, akik kénytelenek napról-napra gyógyszerekkel együtt élni valamilyen tartós betegség, rendellenesség miatt. Vannak, akik könnyedén megjegyzik, szinte mindennapos rutinná válik számukra ezen gyógyszerek bevétele.

Sokaknak viszont nehéz a sok fejben tartandó, más, fontos dolog mellett a gyógyszer ugyanakkori bevételét is fejben tartani. Az általam tervezett, illetve összeépített készülék ebben próbál segíteni nemcsak idősebb, hanem fiatalabb honfitársaimnak.

## Környezet
Arduino Uno Rev3 típusú mikrokontroller (C++ nyelv használatával), mely ATmega328P mikrokontrollerre alapszik:
* eredetileg rendelkezésre álló RAM: 2048 bájt, ebből a program lefoglal XY bájtot
* eredeti program méret: 31.5 kilobájt
* működéshez szükséges, minimum Volt: 7V
* működéshez szükséges, maximum Volt: 12V
* működéshez szükséges, maximum áram: 40mA
* méret: 2.95″ × 2.1″
* tömeg: 28g
* 14 db digitális bemeneti / kimeneti tű (amelyből 6 db használható PWM kimenetként)
* 6 analóg bemenet
* 1 db, 16 MHz-es kerámia rezonátor (CSTCE16M0V53-R0)
* 1 db USB-B típusú csatlakozó
* 1 db egyenáramú csatlakozó
* 1 db ICSP header
* 1 db 'Reset' gomb (gyári alapbeállítás visszaállításához)


## Használat
1. Csatlakoztassa az áramforrást az Arduino-n található egyenáramú csatlakozóhoz. Áramforrás lehet:
* 1 db 9V elem, a mellékelt csatlakozóra kötve
* hálózati adapter konnektorhoz csatlakoztatva (javasolt bemeneti feszültség: 220-240V AC; 50/60 Hz, kimeneti feszültség: 9V DC)

2. Helyes áramellátás esetén a kijelző világítása aktiválódik, illetve megjelenik bal oldalt az aktuális, jobb oldalt a jelzés ideje (alapértelmezetten 00:00, ezt kell majd beállítani).

3. Jelzés idejének beállítása: tartsuk lenyomva az 1. gombot (magyarázati ábra alább látható):
* jelzés órájának beállításához addig nyomja a 2. gombot (nyomva tartva is el lehet juttatni a számlálót a kívánt óráig).
* jelzés percének beállításához addig nyomja a 3. gombot (nyomva tartva is el lehet juttatni a számlálót a kívánt percig).