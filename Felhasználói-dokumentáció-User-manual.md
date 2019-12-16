# Használati utasítás

## Az eszköz használata kész állapotban
Az általunk készített doboz jelen állapotában plug and play módon működik. Csak áramforrásra van szüksége és 1 perccel az áramforrás csatlakoztatása után már használható is. **Kérjük olvassa végig az utasításokat és végezze el a dőlt betűvel szedett előzetes műveleteket, mielőtt megkezdené a nyitási folyamatot!** A működés lépései a következők:
1. Csatlakoztassa az áramforrást a dobozhoz a jobb oldalon kivágott csatlakozási nyíláson keresztül
  - *A 2 faktoros azonosítás és az emailes értesítés megfelelő működéséhez internet kapcsolatra is szükség van*
2. Várjon 1-2 percet az eszköz elindulására. A program indulását a doboz elején található LED jelzi, mely 1 másodpercig piros 1 másodpercig zöld színben ég
3. Érintse a megfelelő kártyát a doboz RFID logóval ellátott részéhez
4. Amennyiben olyan kártyát érintett a dobozhoz, ami igényli a 2 faktoros azonosítást, szükség van a Google Authenticator alkalmazásra melyet a Google Play(Android) vagy App Store(iOS) segítségével telepíthet
5. *A Google Authenticator alkalmazásban hozzá kell adnia egy új eszközt, manuális bemenettel.*
  - *Itt a Fiók mezőbe az `adauthentication@gmail.com` címet kell megadni*
  - *A Kulcs mezőbe pedig a `UAFXHLEV3PJH3BUG` kulcsot kell megadni(ez egyedi projekt esetén a pyotp_getkey.py programban legenerált kódot kell használni, mely látható az authenticate.py programkódban is)*
6. Az sikeres 2 faktoros azonosításhoz szükség van arra, hogy a kártya dobozhoz való érintése után a Google Authenticator alkalmazásban látható kódot elküldjük az `adauthentication@gmail.com` címre, úgy, hogy a kód az email **tárgy** mezőjében legyen
7. Amennyiben ez a kód lejárása előtt sikerül, a doboz kinyílik
8. A bezáráshoz érintse ismét a kártyát a doboz RFID logóval ellátott részéhez

## Az eszköz beállítása saját megalkotás esetén
Amennyiben a felhasználó maga szeretné elkészíteni a projektet a Fejlesztői dokumentációban található leírás és kapcsolási rajz alapján megteheti a hardveres elemek összekapcsolását. Az ehhez szükséges hardveres elemek:
- Raspberry Pi 3 vagy újabb
- Makerfactory 5V relémodul
- Solenoid
- Vezetékek
- 1N4001 Flyback dióda
- Szigetelő szalag
- Fa lapok a doboz megépítéséhez
- Elemtartó modul és elemek
- 100 ohm-os ellenállás
- Bicolor LED izzó
- RFID-RC522 modul
A szoftveres beállításhoz szükséges a Git repository letöltése, mely a `https://github.com/haliscsharp/Pi-e-Box` oldalon böngészőből is letölthető, vagy használhatja a `git clone https://github.com/haliscsharp/Pi-e-Box` parancsot a saját Terminal alkalmazásában.
1. A pyotp_getkey.py fájl lefuttatásával legenerálhat egy kulcsot, melyet később használhat
2. Az 1. pontban legenerált kulcsot helyezze a pyotp_create.py fájl megfelelő helyére az első zárójelpárban lévő kód helyére
3. Az authenticate.py fájlban:
  - A `USER` változó értékét változtassa a saját azonosítást végezni kívánó email címére
  - A `PASSWORD` változó értékét változtassa meg a korábban megadott email cím jelszavára
  - Az `nfcId` változó vizsgálatainál változtassa meg az értéket azoknak az eszközöknek az azonosítóira melyet használni szeretne
  - Az `authPassword` változó értékének beállításánál használja a korábban már a pyotp_create.py programban használt kulcsot a következő formában: `authPassword=pyotp.TOTP("UAFXHLEV3PJH3BUG").now()`
  - Az smtpserver.sendmail opciónál helyezze be megfelelő helyre a saját email címét amire szeretne értesítést kapni a doboz kinyitásáról
4. További lehetőségként a createDatabase.py fájl lehetővé teszi adatbázis készítését, melybe az authenticate.py fájlban lévő kód sorai között lévő utasítások írni fognak. a readDatabase.py fájl segítségével Terminal alkalmazásában megjelenítheti pontosan mikor, melyik azonosítójú eszközzel és mennyi időre volt kinyitva a doboz

A doboz használatához vagy elkészítéséhez sok sikert és jó szórakozást kívánunk!
