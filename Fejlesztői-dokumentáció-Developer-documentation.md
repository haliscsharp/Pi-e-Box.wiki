# Pi(e) Box

## Az ötlet
A feladat kihírdetésekor egyből megkezdtük az ötletelést, hogy mit is kellene csinálni. Végül egy olyan doboz elkészítésére
esett a választás, amit kicsit különlegesebb módszerrel lehet kinyitni. Nem akartunk előre elkészített dobozt venni, inkább
egyedileg akartuk összerakni, hogy mindennek meglegyen a helye és a kinézete se legyen teljesen "gyári".

## A tervezés folyamata és a tervek megvalósítása
Első lépésként el kellett döntenünk, hogy milyen formátumban szeretnénk megvalósítani a projektet, illetve, hogy milyen
eszközök segítségével.
### Hardveres elemek
Mindenképpen Raspberry Pi segítségével akartuk megvalósítani a komponensek kezelését, mivel nagyon jó tanulási lehetőséget
biztosított. Több új terminalos parancsot is sikerült megtanulnunk a folyamat során, valamint nagyon kényelmes és hasznos volt,
hogy közveztlenül a Raspberryn lehetett a python nyelven megírt kódot szerkeszteni, futtatni, feltölteni.
A doboz tervezése az Autodesk cég által forgalmazott AutoCAD nevű szoftverben történt, ahol sikerült megbecsülni előre, hogy mekkora dobozra lesz
szükség, minden komponenes megfelelő beillesztéséhez.
![Box schematics](Box_cad.png)
A doboz fából készült. Méreteit tekintve szélessége 25cm, hosszúsága 20cm és mélysége szintén 25cm. A nyitást és zárást végző eszközök és hozzá tartozó mechanizmusok a tároló területtől egy szintén fából készült lappal vannak elválasztva, ami tartóelemekkel van annyira megemelve, hogy a bent lévő eszközöket semmilyen szempontból ne zavarja.
![Box simple](Simple_Box_01.jpg)
A projekt központi eleme a dobozon kívül természetesen a Raspberry Pi volt, melynek változatai közül a 3B modellt sikerült beszereznünk. Az ezen futó rendszer és szoftverek tárolásáról egy 16GB-os SD kártya gondoskodik. A megfelelő hűtés és védelem miatt a Pi egy házba lett helyezve, valamint hűtőbordákkal lett felszerelve.
A zárási mechanizmus legjelentősebb részét egy 6V-os solenoid végzi, melynek ellátásáról 4db sorbakötött 1.5V-os AA elem gondoskodik. A pozitív kimenet a solenoid egyik vezetékén van, a negatív kimenet egy Makerfactory 5V-os relémodulra van kötve. Amikor a relémodul jelet kap a Raspberrytől(21-es GPIO portról), akkor kinyit, és zárja a kört úgy, hogy összeköti az elemek negatív felét a solenoid másik vezetékével. Kikapcsoláskor a relémodul megszakítja az áramkört, a solenoid a doboz szempontjából zárt helyzetbe áll vissza. Miután a solenoidtól megvonjuk az áramot, a tekercsében felgyülemlett feszültséget egy flyback diode oszlatja el, hogy ne tegyen kárt a Raspberryben vagy a relémodulban.
A nyitás/zárás folyamat állapotát egy LED jelzi. A 2 színű(bicolor) LED anód lába a Rapberry GND(földelés) pinjéhez van kötve, egy 100 Ohm-os ellenállással, a másik 2 lába(katód) pedig a GPIO 14(GREEN), valamint GPIO 18(RED) pinjeire van kötve, melyek ki-be kapcsolásával szabályozható a LED színe.
![Box inside](Box_Inside_02.jpg)
Az azonosítás hardveres részét egy RC522-es NFC modul végzi, ami képes többféle RFID eszköz leolvasására is köztük különböző kártyák, kulcstartók, illetve okostelefonok. Annak érdekében, hogy a felhasználó pontosan tudja hova kell érinteni az azonosító eszközét a dobzoz elejébe bele lett égetve egy RFID logó.
![Box rfid](Opened_Box_01_01.jpg)
Az eszközök és a közöttük lévő pontosan meghatározott összeköttetések az alábbi ábrán láthatók:
![Box circuit](Schematics.png)
### Szoftveres elemek
A teljes projekt szoftveres központjában a Raspberryre telepített Raspbian operációs rendszer áll, ami lehetővé tette, hogy csak a Raspberryt használva el tudjunk látni minden szoftveres feladatot.
Programozási nyelv terén választásunk a Python nyelvre esett, mivel nagyon jól olvasható, érthető szintaktikájú nyelvről van szó, illetve az általunk használt eszközök ezen nyelv segítségével használhatók legkönnyebben.
A problémákat megpróbáltuk kisebb részekre felosztani és ezeket egyesével megoldani, majd az eredményeket egyesíteni.
A teljesértékű működéshez arra volt szükség, hogy a megfelelő eszköz dobozhoz való érintése, valamint a 2 faktoros azonosítás együtt működjön. Ehhez több kisebb kódrészletre is szükség volt, hogy megteremtsék ez előfeltételeket.
Az RFID_read.py nevű fájlban olvasható rövid kód lehetővé teszi az általunk használni kívánt azonosító eszközök ID-jének leolvasását, ami egy másik programban kap majd fontosabb szerepet.
