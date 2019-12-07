# Pi(e) Box

## Az ötlet
A feladat kihírdetésekor egyből megkezdtük az ötletelést, hogy mit is kellene csinálni. Végül egy olyan doboz elkészítésére
esett a választás, amit kicsit különlegesebb módszerrel lehet kinyitni. Nem akartunk előre elkészített dobozt venni, inkább
egyedileg akartuk összerakni, hogy mindennek meglegyen a helye és a kinézete se legyen teljesen "gyári".

## A tervezés folyamata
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
A projekt központi eleme a dobozon kívül természetesen a Raspberry Pi volt, melynek változatai közül a 3B modellt sikerült beszereznünk. Az ezen futó rendszer és szoftverek tárolásáról egy 16GB-os SD kártya gondoskodik. A megfelelő hűtés és védelem miatt a Pi egy házba lett helyezve, valamint hűtőbordákkal lett felszerelve.
A zárási mechanizmus legjelentősebb részét egy 6V-os solenoid végzi, melynek ellátásáról 4db sorbakötött 1.5V-os AA elem gondoskodik. A pozitív kimenet a solenoid egyik vezetékén van, a negatív kimenet egy Makerfactory 5V-os relémodulra van kötve. Amikor a relémodul jelet kap a Raspberrytől(21-es GPIO portról), akkor kinyit, és zárja a kört úgy, hogy összeköti az elemek negatív felét a solenoid másik vezetékével. Kikapcsoláskor a relémodul megszakítja az áramkört, a solenoid a doboz szempontjából zárt helyzetbe áll vissza. Miután a solenoidtól megvonjuk az áramot, a tekercsében felgyülemlett feszültséget egy flyback diode oszlatja el, hogy ne tegyen kárt a Raspberryben vagy a relémodulban.
A nyitás/zárás folyamat állapotát egy LED jelzi. A 2 színű(bicolor) LED anód lába a Rapberry GND(földelés) pinjéhez van kötve, egy 100 Ohm-os ellenállással, a másik 2 lába(katód) pedig a GPIO 14(GREEN), valamint GPIO 18(RED) pinjeire van kötve, melyek ki-be kapcsolásával szabályozható a LED színe.
Az azonosítás hardveres részét egy RC522-es NFC modul végzi, ami képes többféle RFID eszköz leolvasására is köztük különböző kártyák, kulcstartók, illetve okostelefonok.
