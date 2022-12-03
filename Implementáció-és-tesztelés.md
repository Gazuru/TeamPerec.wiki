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



### Megvalósítás


## Frontend
### Setup
A frontend futtatásához a következő függőségekre van szükségünk.
- [Node.js + npm](https://nodejs.org/en/docs/)
- [Angular CLI](https://angular.io/guide/setup-local)

### Megvalósítás


# Tesztelés
## Statikus toolok
## Dinamikus toolok

# Összegzés