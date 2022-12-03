# Feladat
A harmadik fázis a végleges projektleadás. Ekkorra a rendszer egészének működőképesnek kell lennie (gitben), és az ehhez tartozó dokumentumoknak is el kell készülniük (wikiben). A projektet a félév végén be kell mutatni működés közben. A leadás előtt várunk egy felosztást (százalékban), hogy melyik csapattag mennyit dolgozott a projekten, ami alapján a végső pontszámból részesülni fog. Beadandó: a csapatnevetek, egy link a véglegesnek beadásnak szánt commitra, valamint hogy arányaiban ki mennyit dolgozott a teljes félév során a projekttel. Minden értékelendő kód a master branchen legyen!

# Implementáció
Ennek a fázisnak a fő célja, a backend és frontend implementációja volt, majd a natív részek ebbe történő integrációja.
## Backend
### Setup
A backend futtatásához először szükség van egy MySQL adatbázis szerverre, melyben tároljuk a rendszer entitásait. Ehhez segítséget [itt](https://dev.mysql.com/doc/mysql-getting-started/en/) találunk.
- user: root
- password: 123456

Ezt követően GUI vagy CLI segítségével csatlakozni kell a szerverre és létre kell hoznunk egy adatbázist az alábbi adatokkal.
- host: localhost
- port: 3306
- database: testdb

`mysql -u root -p`

`123456`

`CREATE DATABASE "testdb";`

Admin jogosultság a backend futtatása után adható, a user_roles táblázatban a megfelelő user_id-hoz tartozó role_id, a roles táblázatban található ROLE_ADMIN id-jával ekvivalenssé tételével.

A backend futtatásához a következő függőségekre van szükség, ehhez a linkekre kattintva érhető el dokumentáció.
- [Java JDK 18](https://jdk.java.net/19/)
- [Maven](https://maven.apache.org/download.cgi)

Ezek megléte után futtatható a backend a /backend mappát, bármilyen Java fejlesztésre alkalmas IDE-ben megnyitva, preferáltan IntelliJ IDEA.

### Megvalósítás
A backend [SpringBoot](https://spring.io/projects/spring-boot) használatával történt. Többrétegű architektúrát valósítottunk meg, az ipari konvenciókkal összhangban. A főbb rétegek: controller, service, repository, data. A frontenddel való effektív kommunikáció érdekében DTO-k használatát is bevezettük. A kontrollerek a következő képen látható útvonalakat publikálják.

<p align = "center">
<img src="https://user-images.githubusercontent.com/26874226/205449295-e67b40f7-3298-42ec-9c3d-bc09603a7694.png" width="500">
</p>

Az authentikációt JWT segítségével valósítottuk meg, mely remekül együtt tud működni a Spring Security-val. Biztonsági szempontból fontos megemlíteni, hogy a JPA eleve kivédi az SQL injection általi támadásokat. A kontrollerek által publikált útvonalak, a login és register kivételével, authentikációhoz vannak kötve, valamint a releváns útvonalak felhasználói role védelemmel is el vannak látva. Az authentikációt a HTTP request headerben található bearer tokenben található JWT token segítségével valósítjuk meg. Továbbá, https útvonalakat használunk, kliens-szerver kommunikáció során.

A natív komponenst, környezettől(linux vagy windows) függően a caff_parser vagy caff_parser.exe, a make-elt executable futtatásával érjük el.

Az adatstruktúra megvalósításához JPA-t használtunk, mely a modelekben elhelyezett megfelelő annotációk segítségével mapeli az objektumokat sql struktúrákba. Érdemes megemlíteni, hogy a CAFF entitás esetén, maga a caff file és a hozzá tartozó gif preview is base64 encode-olva van tárolva. A user entitásnál, a biztonsági szempontból érzékeny password hashelve van tárolva. Az alkalmazás adatstruktúrája a következő képen látható.
<p align = "center">
<img src="https://user-images.githubusercontent.com/26874226/205448363-cba75247-aa56-4f9a-bb13-05777a51283d.png" width="500">
</p>

### Jelszó brute-force védelem
A jelszófeltörés veszélyének csökkenétésre van egy brute-force elleni mechanizmusunk is, ami adott számú sikertelen próbálkozás után felfüggeszti az adott ip-ről való további bejelentkezési kísérleteket egy bizonyos időre.

## Frontend
### Setup
A frontend futtatásához a következő függőségekre van szükségünk, ehhez a linkekre kattintva érhető el dokumentáció.
- [Node.js + npm](https://nodejs.org/en/docs/)
- [Angular CLI](https://angular.io/guide/setup-local)

Ezek megléte esetén futtatható a frontend az alábbi parancsok kiadásával a /frontend mappában.
- `npm install`
- `ng serve`

### Megvalósítás
A frontend Angular 14-es verziójával készült el. Fejlesztés során szemelőtt tartottuk az Angular konvenciókat és paradigmákat. Ezen kívül a logikus és magától értetődő felület megvalósítása is célunk volt. Component alapú megközelítést használtunk. A megjelenítésért és az alapvető megjelenítési logikáért a componentek felelősek. A nagyobb logikáért és a szerverrel való kommunikációért a service-ek. A model-ek valósítják meg a szerverhez küldött és szervertől kapott adatokat. Ezen kívül, használtunk guardokat és interceptorokat, biztonsági követelmények kielégítése végett.

Az security szempontból egyik jelentős lépés, a JWT alapú authentikáció implementálása volt. Ennek érdekében a bejelentkezés szervertől kapott válaszában lévő jwt tokent eltároljuk local storage-ben, néhány más, egyéb adattal együtt mint például userId vagy role. Ennek segítségével, tudunk role-tól függő feltételes megjelenítést megvalósítani, valamint szintén role függvényében guardokkal levédeni bizonyos route-okat. Az interceptorunk minden egyes szerver felé küldött kérést elkap, és a headerjébe bearer tokenként belerakja a jwt tokenünk. 

A CAFF file-ok feltöltése során, a szerverhez küldés előtt base64 encode-oljuk a file-t. Letöltéshez base64 encode-olva kapjuk meg a szervertől és kliens oldalon alakítjuk át a kívánt bináris fájllá. Az előnézethez a szervertől egy base64 encode-olt gif-et kapunk, melyet kliens oldalon gif-fé alakítunk és megjelenítünk.

Megemlíthető még a frontend validáció, mely biztosítja, hogy a felhasználó direkt visszajelzést kapjon a megadott inputok helyességéről.

Az elkészült nézetek közül néhány az alábbi screenshotokon látható.



|   <img src="https://user-images.githubusercontent.com/26874226/205446067-6bd7ad69-6b51-4fc0-8e83-0b2c2a9a5ef5.png" width="500">   | <img src="https://user-images.githubusercontent.com/26874226/205446039-b3e5db50-a7d4-49f3-bd4f-e7f639a71c21.png" width="500"> |
| ---      | ---       |
| <img src="https://user-images.githubusercontent.com/26874226/205445691-584ef397-e34a-4412-be91-d0dd6c376873.png" width="500"> | <img src="https://user-images.githubusercontent.com/26874226/205445765-e5f140f0-b8c9-4b6e-8fb8-556001bec99e.png" width="500">         |



# Tesztelés
## Statikus toolok
[SonarLinttel](https://docs.sonarcloud.io/improving/sonarlint/) történt a kód statikus tesztelése, ez minden egyes commit esetén futtatásra került, így a jelzett eredmények függvényében javításra került a kód folyamatosan. 
## Manuális tesztelés
Frontend releváns részei (inputok megfelelő validációja, megfelelő működés, file le- és feltöltés) manuális tesztelésen estek át. Ez az implementáció során folyamatosan, valamint a teljes frontend elkészülésekor történt.
## [Dinamikus toolok](https://github.com/Gazuru/TeamPerec/wiki/Nat%C3%ADv-CAFF-parser-dokument%C3%A1ci%C3%B3)
A linken található bővebb leírása a dimanikus toolok használatának.
## Integrációs tesztek
A Spring szerveroldalon készültek integrációs tesztek, melyekkel a rendszer alapvető funkcionalitásainak működését validáljuk. Az egyes tesztesetek kiválasztásához az szoftver által teljesítendő legszükségesebb funkciókat vizsgáltuk meg. Ezek a következők:
* Egy felhasználó által kiválasztott CAFF file feltöltése a szerverre
* A szerveren tárolt CAFF fájlok lekérdezése
* Keresés a megvalósított szűrök segítéségvel
* Adott id alapján történő CAFF lekérdezés
* Adott felhasználó összes CAFF fájlának lekérdezése
* CAFF fájlok letöltése
* CAFF entitás törlése a szerverről
* CAFF-hoz komment létrehozás
* Kommentek törlése
* Felhasználók listázása
* Egy adott felhasználó lekérdezése

A tesztek megvalósításához a RESTAssured könyvtárat használjuk, amely hasznos segédfüggvényeket biztosít integrációs tesztek írásához Java környezetben. Az tesztek nem a MySQL adatbázist használják, hanem egy in-memory H2 adatbázist. Az egyes tesztek előtt egy inticializációs lépés fut le, ahol a bejelentkezési folyamat zajlik le.