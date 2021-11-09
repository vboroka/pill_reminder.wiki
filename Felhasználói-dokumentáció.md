## Feladat
Napjainkban egyre nagyobb és nagyobb mértéket ölt azon emberek száma, akik kénytelenek napról-napra gyógyszerekkel együtt élni valamilyen tartós betegség, rendellenesség miatt. Vannak, akik könnyedén megjegyzik, szinte mindennapos rutinná válik számukra ezen gyógyszerek bevétele.

Sokaknak viszont nehéz a sok fejben tartandó, más, fontos dolog mellett a gyógyszer ugyanakkori bevételét is fejben tartani. Az általam tervezett, illetve összeépített készülék ebben próbál segíteni nemcsak idősebb, hanem fiatalabb honfitársaimnak.

## Használat
### Gyógyszerjelző beállítása
1. Csatlakoztassa az áramforrást az Arduino-n található egyenáramú csatlakozóhoz. Áramforrás lehet:
* 1 db 9V elem, a mellékelt csatlakozóra kötve
* hálózati adapter konnektorhoz csatlakoztatva (javasolt bemeneti feszültség: 220-240V AC; 50/60 Hz, kimeneti feszültség: 9V DC)

2. Helyes áramellátás esetén a kijelző világítása aktiválódik, illetve megjelenik bal oldalt az aktuális, jobb oldalt a jelzés ideje (alapértelmezetten 00:00, ezt kell majd beállítani).

3. Jelzés idejének beállítása: tartsuk lenyomva az 1. gombot (magyarázati ábra alább látható):
* jelzés órájának beállításához addig nyomja a 2. gombot (nyomva tartva is el lehet juttatni a számlálót a kívánt óráig).
* jelzés percének beállításához addig nyomja a 3. gombot (nyomva tartva is el lehet juttatni a számlálót a kívánt percig).

4. A jelzést így be is állította. Mikor az aktuális idő eléri a jelzés idejét, a csengő 1 percig fog csörögni, jelezve, hogy eljött az idő bevenni a gyógyszereket.

### Pulzusmérés
1. Pulzusmérésre a 4. gomb szolgál. Helyezze ujját a következő szögben (lásd a gombok ismertetésére szánt ábra alatt) a pulzusmérő szívecske-mintás felére az alábbiakban látható szögben. Vagy tartsa nyomva a 4. gombot, míg a pulzusmérő elvégzi a mérést, vagy nyomkodja, amíg ez meg nem történik. A mért érték meg fog jelenni a képernyőn "Pulzus: [mért érték]" formátumban. (Megjegyzés: a mérés elején kaphatóak irreális értékek, amelyek a pulzusmérő beállítódása miatt keletkezhetnek. Valós értékhez végezzen el több mérést egymás után.)

2. Mihelyst végeztünk a pulzusméréssel, az 5. gomb, majd az 1. gomb egyszeri megnyomásával térhetünk vissza a jelzőórához.

![gombok](https://github.com/vboroka/pill_reminder/blob/main/22B2CA87-356D-4AF3-8E63-FE55D4464A9A.png)
![pulzusmeresi szog](https://github.com/vboroka/pill_reminder/blob/main/IMG_1902.PNG)