# Általános leírás
A félév során egy open source alkalmazást kell elkészíteni csapatokban. A projekt célja a tanult módszerek alkalmazása a gyakorlatban, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet böngészni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.
# Követelmények
## Funkcionális
* felhasználó tud regisztrálni és belépni
* felhasználó tud CAFF fájlt feltölteni, letölteni, keresni
* felhasználó tud CAFF fájlhoz megjegyzést hozzáfűzni
* admin felhasználó tud adatokat módosítani, törölni

![Screenshot from 2022-09-29 15-14-26](https://user-images.githubusercontent.com/26874226/193041145-dd992086-a076-4a5b-9782-bc8e68fe813e.png)
## Szerver oldali
* CAFF formátumot képes feldolgozni
* CAFF feldolgozást végző komponenst teljesítménymegfontolásokból C/C++ nyelven implementálva
* CAFF fájlból előnézet generálása a webshopban megjelenítéshez
* nem CAFF-al kapcsolatos részek Java/SpringBoot technológiával implementálva
## Kliens oldali
* webes felületen használható az alkalmazás
* Angular/Typescript technológiával implementálva

# Biztonsági követelmények és célok
A webáruház felhasználók, illetve adminisztrátorok általi használatnak lesz kitéve. Ezen tevékenységeket nincs lehetőségünk befolyásolni, ez pedig így biztonsági kérdést jelent. Ez az alábbi ábrán piros nyíllal van feltüntetve.
***
![Biztonsági kockázatok ábra](https://user-images.githubusercontent.com/48316403/193464151-db98f610-7c36-4a97-95d0-d722452a41f8.png)

***
A webáruház biztonsági követelményei CIA, illetve AAA kategóriákra bontva az alább következőek:
## Bizalmasság - Confidentiality
- A felhasználók adatait, letöltéseit/vásárlásait kizárólag saját maguk, illetve az adminisztrátorok láthatják.
- A felhasználók a feltöltött képeket kizárólag előnézet módban tekinthetik meg a vásárlás pillanatáig, amikor viszont letölthetik azt.
- Az adminisztrátorok minden feltöltött képet, és minden naplófájlt megtekinthetnek.

## Integritás - Integrity
- A felhasználók csak a saját személyes adataikat tudják módosítani.
- Az adminisztrátorok törölhetnek, vagy módosíthatnak minden felhasználó által feltöltött képet.
- Az adminisztrátorok módosíthatják bármely felhasználó személyes adatait.

## Elérhetőség - Availability
Alapvetően a rendszer összes funkciója elérhető a jogosult felhasználóknak. Eszerint:
- A felhasználók bármikor regisztrálhatnak, tölthetnek fel-, illetve le képeket, és fűzhetnek hozzászólást egy-egy képhez.
- Az adminisztrátorok bármikor módosíthatják a felhasználók személyes adatait, vagy az általuk feltöltött képeket.
- Az adminisztrátorok bármikor törölhetik a felhasználók által feltöltött képeket.

## Autentikáció - Authentication
- A felhasználóknak regisztrálniuk, majd bejelentkezniük szükséges a webshop funkcióinak eléréséhez.
- Az adminisztrátorok szintén bejelentkezés után érhetik el a jogosultságaiknak megfelelő funkciókat.

## Auditálás - Auditing
- A felhasználók, adminisztrátorok által végzett tevékenységeket naplózni kell.

# Threat assessment

A threat assessment két nagyobb elemből áll össze: assetek azonosítása és az assetekre leselkedő veszélyek (threat) azonosítása. Az assetek azonosításához elemeznünk kell a rendszer use case-eket, figyelembe véve a biztonsági követelményeket.

## Assetek megállapítása
A Threat, Risk, Vulnerability Analysis során háromfajta assetet különítünk el:
* fizikai assetek: A hardver, ahol az adatokat tároljuk és ahol a webszerver fut
* emberi assetek: a felhasználók és az admin felhasználók
* logikai assetek: a felhasználók adatai és a CAFF fájlok

![Adatfolyam ábra](https://user-images.githubusercontent.com/61514815/193246404-d38703ed-bb42-4668-932a-44730083af12.png)

*A rendszer adatfolyam ábrája*


## Támadó modell kidolgozása
A támadó modell kidolgozásához számba kell vennünk az egyes assetek potenciális gyengeségeit és az azokra leselkedő veszélyeket. A veszélyforrások rendszerezéséhez segítséget nyújt a STRIDE keretrendszer, melynek elemei a következők:
* Megszemélyesítés (spoofing)
* Hamisítás (tampering)
* Tevékenységek letagadása (repudiation)
* Információ szivárgás (information disclosure)
* Szolgáltatás-megtagadás (denial of service)
* Jogosultsági szint emelése (elevation of privilege)

Megszemélyesítéssel kapcsolatos veszélyek forrása lehet bármelyik külső szereplő, akivel
interakcióba lépünk: elképzelhető, hogy a támadók adminnak adják ki magát és az ő nevükben próbálnak meg kéréseket intézni a rendszerhez.

Néhány lehetséges támadás:
* Felhasználók megpróbálnak CAFF fájlokat módosítani, törölni.
* Felhasználók megpróbálnak hozzáférni más felhasználók személyes adataihoz.
* Rosszindulatú fájl feltöltése

## Szükséges biztonsági funkcionalitások
A biztonsági követelmények kielégítéséhez többféle biztonsági funkcionalitást kell megterveznünk, implementálnunk és tesztelnünk. A szükséges biztonsági funkcionalitások listáját a biztonsági követelmények és abuse case-ek elemzésével kaphatjuk meg.

Először is, a rendszer használatához authentikációt kell megvalósítanunk. Mivel a tervezett rendszerrel böngészőn keresztül léphetnek interakcióba a felhasználók, érdemes jelszó alapú authentikációt választani.
Az egyes tevekénységek csak bizonyos szerepkörbe tartozó felhasználók számára
elérhetőek, ezért a tevekénységek elvégzése előtt ellenőriznünk kell, hogy az adott felhasználó jogosult-e. Ehhez szerep alapú autorizációs mechanizmust kell implementálnunk.

A felhasználók személyes adatait és az autentikációhoz szükséges jelszót védenünk kell
szivárgás és illetéktelen hozzáférés ellen. Ezért a személyes adatokat titkosítanunk kell tárolás és átvitel során, a jelszavakat pedig biztonságosan kell tárolnunk. A
felhasználói fiókok biztonságához jelszó policy-t dolgozhatunk ki.

# Architektúra
A feladat megoldásához külön szerveroldali és kliensoldali fejlesztés is fog zajlani. Alapvetően kliens-szerver architektúrát fogunk alkalmazni.

A backend Spring Boot technológiát használ, amivel egy Angular kliens fog kommunikálni REST API-n keresztül.

Az endpointok közötti kommunikáció titkosított csatornán keresztül fog folyni, HTTPS-t alkalmazva lesz megvalósítva, ezáltal megakadályozva azt, hogy az átfolyó adatforgalom támadók által lehallgatható legyen.

Az adatok egy MySQL adatbázisban lesznek tárolva. A CAFF fájlokat egy natív C++ komponens fogja feldolgozni performancia okokból kifolyólag.

Az architektúra az alábbi komponens diagrammal jól ábrázolható:

![image](https://user-images.githubusercontent.com/61599614/193464129-fc78aad7-2d08-4fb8-8732-806a50db30b6.png)

Összesen 12 interfész érhető el:

- Regisztráció
    - Ezen keresztül történik a felhasználók regisztrálása.
- Bejelentkezés
    - Ezen keresztül történik a felhasználók bejelentkezése.
- Kijelentkezés
    - Ezen keresztül történik a felhasználók kijelentkezése.
- CAFF feltöltés
    - Ezen keresztül tölthetünk fel saját CAFF file-okat.
- CAFF letöltés
    - Ezen keresztül tölthetünk le CAFF file-okat a szerverről.
- CAFF böngészés
    - Ezen keresztül böngészhetjük a szerveren elérhető CAFF fájlokat animációkként.
- CAFF megjegyzés írás
    - Ezen keresztül írhatunk megjegyzéseket a szerveren látott CAFF fájlokhoz.
- Felhasználói adatok lekérdezése
    - Ezen keresztül kérdezhetjük le a felhasználókat. Csak admin által meghívható.
- Felhasználói adatok módosítása
    - Ezen keresztül módosíthatjuk a felhasználók adatait. Csak admin által meghívható.
- CAFF törlése
    - Ezen keresztül törölhetünk CAFF fájlokat a szerverről. Csak admin által meghívható.
- CAFF megjegyzés törlése
    - Ezen keresztül törölhetünk CAFF fájlokhoz fűzött megjegyzéseket a szerverről. Csak admin által meghívható.
- Felhasználó törlése
    - Ezen keresztül törölhetünk regisztrált felhasználókat a szerverről. Csak admin által meghívható.



# A rendszer viselkedése

## Regisztráció
![regisztráció_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/193462346-e6375fbe-6cd2-4bd8-aeb5-c40f72b9718c.png)

## Bejelentkezés
![bejelentkezés_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/193462421-fec3db38-87e9-4b06-bea8-3ba56da5890b.png)

## Adatmódosítás
![adatmódosítás_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/193462529-ed1a0fe4-c55f-4ecf-978a-c1e619c434cf.png)

## Adattörlés
![adattörlés_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/193462612-1feee438-0ae6-49d2-a1d9-0350a981319d.png)

## Képek böngészése
![képek_böngészése_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/193464075-cb1448f4-36fe-4291-ae8e-d2daf12ab3ea.png)

## Kép feltöltése
![kép_feltöltése_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/193462750-228927af-3d87-4a43-b257-c735f58bde7e.png)

## Kép letöltése
![kép_letöltése_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/193462787-a9134cf2-cada-45b4-8380-eb04d0ca1c6b.png)

# Tesztelési terv
A Java backendet Unit tesztek segítségével fogjuk a fejlesztéssel párhuzamosan ellenőrizni. A frontendet manuális teszteléssel és statikus kódanalízissel fogjuk vizsgálni. A natív komponenst pedig fuzzolással fogjuk tesztelni.A kódot IntelliJ IDEA környezetben fogjuk írni, így rendelkezésünkre áll annak eszköztára is.

* Java/SpringBoot backend: JUnit - unit testing
* C/C++ natív komponens: afl & Valgrind - fuzzing
* Angular/Typescript frontend: manuális tesztelés & statikus kódanalízis