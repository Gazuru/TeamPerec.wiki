# Általános leírás
A félév során egy open source alkalmazást kell elkészíteni csapatokban. A projekt célja a tanult módszerek alkalmazása a gyakorlatban, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet böngészni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.
# Követelmények
## Funkcionális
* felhasználó tud regisztrálni és belépni
* felhasználó tud CAFF fájlt feltölteni, letölteni, keresni
* felhasználó tud CAFF fájlhoz megjegyzést hozzáfűzni
* admin felhasználó tud adatokat módosítani, törölni
<p align = "center">
<img src="https://user-images.githubusercontent.com/26874226/196366646-62513fc5-5ca6-4fde-a646-608c348d7fac.png">
</p>
<p align = "center">
<i>1. ábra - A rendszer use-case diagramja </i>
</p>

## Szerver oldali
* CAFF formátumot képes feldolgozni
* CAFF feldolgozást végző komponenst teljesítménymegfontolásokból C/C++ nyelven implementálva
* CAFF fájlból előnézet generálása a webshopban megjelenítéshez
* nem CAFF-al kapcsolatos részek Java/SpringBoot technológiával implementálva
## Kliens oldali
* webes felületen használható az alkalmazás
* Angular/Typescript technológiával implementálva

# Biztonsági követelmények és célok
A webáruház felhasználók, illetve adminisztrátorok általi használatnak lesz kitéve. Ezen tevékenységeket nincs lehetőségünk befolyásolni, ez pedig így biztonsági kérdést jelent. Ez az alábbi ábrán piros szaggatott vonallal van feltüntetve.

<p align = "center">
<img src="https://user-images.githubusercontent.com/48316403/195985363-f5d1e43a-07f7-4b42-ab6c-7863a52220bc.png">
</p>

<p align = "center">
<i>2. ábra - A rendszer tevékenységei leegyszerűsítve </i>
</p>

A webáruház biztonsági követelményei CIA, illetve AAA kategóriákra bontva az alább következőek:
## Bizalmasság - Confidentiality
- A felhasználók adatait, letöltéseit kizárólag saját maguk, illetve az adminisztrátorok láthatják.
- A felhasználók a feltöltött képeket kizárólag előnézet módban tekinthetik meg a letöltés pillanatáig.
- Az adminisztrátorok minden naplófájlt megtekinthetnek.

## Integritás - Integrity
- Az adminisztrátorok törölhetnek minden felhasználót.
- Az adminisztrátorok módosíthatnak minden felhasználói adatot.
- Az adminisztrátorok törölhetnek minden felhasználó által képhez fűzött kommentet.

## Elérhetőség - Availability
Alapvetően a rendszer összes funkciója elérhető a jogosult felhasználóknak. Eszerint:
- A felhasználók bármikor regisztrálhatnak, tölthetnek fel-, illetve le képeket, és fűzhetnek hozzászólást egy-egy képhez.
- Az adminisztrátorok bármikor módosíthatják a felhasználók adatait.
- Az adminisztrátorok bármikor törölhetnek felhasználót.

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

<p align = "center">
<img src="https://user-images.githubusercontent.com/61514815/193246404-d38703ed-bb42-4668-932a-44730083af12.png">
</p>

<p align = "center">
<i>3. ábra - A rendszer adatfolyam ábrája </i>
</p>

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
szivárgás és illetéktelen hozzáférés ellen. Ezért a jelszavakat pedig biztonságosan kell tárolnunk. A
felhasználói fiókok biztonságához jelszó policy-t dolgozhatunk ki.

A jelszó policy:
* Legyen benne legalább egy darab nagybetű
* Legyen benne legalább egy darab speciális karakter
* Legalább 8 karakter hosszúnak kell lennie

# Architektúra
A feladat megoldásához külön szerveroldali és kliensoldali fejlesztés is fog zajlani. Alapvetően kliens-szerver architektúrát fogunk alkalmazni.

A backend Spring Boot technológiát használ, amivel egy Angular kliens fog kommunikálni REST API-n keresztül.

Az endpointok közötti kommunikáció titkosított csatornán keresztül fog folyni, HTTPS-t alkalmazva lesz megvalósítva, ezáltal megakadályozva azt, hogy az átfolyó adatforgalom támadók által lehallgatható legyen.

Az adatok egy MySQL adatbázisban lesznek tárolva. A CAFF fájlokat egy natív C++ komponens fogja feldolgozni performancia okokból kifolyólag.

Az architektúra az alábbi komponens diagrammal jól ábrázolható:

<p align = "center">
<img src="https://user-images.githubusercontent.com/61599614/196409911-85a59d24-f22e-46ab-bd83-b9167809f201.png">
</p>

<p align = "center">
<i>4. ábra - Komponens diagram és UMLsec </i>
</p>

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
- CAFF keresés
    - Ezen keresztül kereshetjük a szerveren elérhető CAFF fájlokat.
- CAFF megjegyzés írás
    - Ezen keresztül írhatunk megjegyzéseket a szerveren látott CAFF fájlokhoz.
- Felhasználó törlése
    - Ezen keresztül törölhetjük a felhasználókat. Csak admin által meghívható.
- Felhasználó módosítása
    - Ezen keresztül módosíthatjuk a felhasználókat. Csak admin által meghívható.


# A rendszer viselkedése

![regisztráció_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/196510350-a67362fe-07d6-481a-8b45-7a27c20b2a7e.png)
<p align = "center">
<i>5. ábra - Regisztráció szekvenciadiagram </i>
</p>
 
![bejelentkezés_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/196510559-c559805c-020c-4f26-9ee0-35f9167c090b.png)
<p align = "center">
<i>6. ábra - Bejelentkezés szekvenciadiagram </i>
</p>

![adatmódosítás_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/196510697-5c78f5a4-c3e7-44b9-858c-955f1025d90b.png)
<p align = "center">
<i>7. ábra - Adatmódosítás szekvenciadiagram </i>
</p>

![adattörlés_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/196511102-07616219-15a1-4298-983a-228b075ef762.png)
<p align = "center">
<i>8. ábra - Adattörlés szekvenciadiagram </i>
</p>
 
![képek_böngészése_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/196511564-44d36d8b-5764-43cb-a66b-74b2f4dc6d88.png)
<p align = "center">
<i>9. ábra - Képek böngészése szekvenciadiagram </i>
</p>

![kép_feltöltése_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/196512609-fa49de29-e5c2-465c-9391-9b441c1dcb72.png)
<p align = "center">
<i>10. ábra - Kép feltöltése szekvenciadiagram </i>
</p>
 
![kép_letöltése_viselkedési_ábra](https://user-images.githubusercontent.com/61122922/196513947-067f3fe0-44a2-48ad-aec4-a960071316c4.png)
<p align = "center">
<i>11. ábra - Kép letöltése szekvenciadiagram </i>
</p>

# Tesztelési terv
A Java backendet Unit tesztek segítségével fogjuk a fejlesztéssel párhuzamosan ellenőrizni. A frontendet manuális teszteléssel fogjuk vizsgálni. A natív komponenst pedig fuzzolással fogjuk tesztelni. Tesztelés során mindig olyan ember teszteli az adott függvényt, modult, komponenst, aki annak fejlesztésben nem vett részt. A kódot IntelliJ IDEA környezetben fogjuk írni, így rendelkezésünkre áll annak eszköztára is. Törekedünk az adott programnyelv kódolási standardjeinek, best-practice-einek betartására. SonarLint-et fogunk használni a Typescript, C++ és a Java kód minőségének javításához, statikus analíziséhez. Továbbá segítségünkre lesz még a Postman alkalmazás is, mind a frontend mind a backend oldalon.

* Java/SpringBoot backend: JUnit - unit testing
* C/C++ natív komponens: afl & Valgrind - fuzzing
* Angular/Typescript frontend: manuális tesztelés