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
# Gábor
# Levi
# Robi
# Máté
# Tesztelési terv
A Java backendet Unit tesztek segítségével fogjuk a fejlesztéssel párhuzamosan ellenőrizni. A frontendet manuális teszteléssel és statikus kódanalízissel fogjuk vizsgálni. A natív komponenst pedig fuzzolással fogjuk tesztelni.A kódot IntelliJ IDEA környezetben fogjuk írni, így rendelkezésünkre áll annak eszköztára is.

* Java/SpringBoot backend: JUnit - unit testing
* C/C++ natív komponens: afl & Valgrind - fuzzing
* Angular/Typescript frontend: manuális tesztelés & statikus kódanalízis