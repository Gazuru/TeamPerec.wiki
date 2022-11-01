# CAFF Parser

A feladat által specifikált parser C++ nyelven került implementálásra. A parser feladata, hogy a bemenetként kapott .caff kiterjesztésű fájlokat feldolgozza és kimenetként létrehozzon egy .gif kiterjesztésű fájlt. A feldolgozó  komponens két paramétert vár bemenetül, az első a feldolgozandó CAFF fájl neve, a második pedig a kimeneti fájl nevét adja meg.

## Fordítás

A forráskód fordítása fejlesztés közben Visual Studio környezetben történt, ezenfelül a fuzzinghoz az AFL Fuzzer-nek az afl-fuzz parancsát kellett kiadni a megfelelő instrumentált bináris előállításához WSL környezetben. Továbbá a fordításokhoz használtunk CMake makefile-okat is.

## Felhasznált külső könyvtárak

[A felhasznált gif generáló könyvtár](https://github.com/charlietangora/gif-h/blob/master/gif.h)

## Fuzzing

A komponens dinamikus teszteléséhez [AFL Fuzzert](https://github.com/google/AFL) használtunk. A Fuzzert WSL környezetben futtattuk a kiadott minta .caff fájlokkal bemenetként. Több létező hibát is segített felfedezni:
* Változó underflow/overflow
* Iteráció változó overflow/underflow
* A bemeneti fájlban fellelhető inkonzisztens adatok kezelése

![Fuzzer](https://user-images.githubusercontent.com/61122922/199318618-b0c80b6b-3a5a-49f5-b4a9-b47fe5395c0c.png)

## Valgrind

A memóriaszivárgás ellenőrzésére a [Valgrind]() eszközt használtuk. A komponens többszöri futtatása esetén sem talált hibát.

![Valgrind](https://user-images.githubusercontent.com/61122922/199318769-d94ec957-28ea-44c2-b49a-94e0f09ffe3f.png)