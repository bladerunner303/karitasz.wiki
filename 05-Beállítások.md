A rendszer beállításait egy xml alapú fájl szerkesztésével lehet módosítani. A módosítás azonnal érvényre lép, nem szükséges a szerver újraindítása. 


A beállító állomány helye: _**Config\web.xml**_

## Adatbázis kapcsolat
Beállítása _**configuration/database**_ útvonalon a következő szerint

Mező | Leírása
------------ | ------------  
type |Adatbázis típusa. Jelenleg csak MYSQL érték támogatott. 
serverAddress|Az adatbázis szerver ip címe (esetleg „localhost” string, ha az Apache szerveren fut az adatbázis is) 
port|Az adatbázis szerveren nyitott port (MySQL default 3306)
user|Adatbázis felhasználó névr
password|Adatbázis felhasználóhoz tartozó jelszó
schema|Adatbázis scéma megnevezés

## Logger beállítása
Logger esetében jelenleg csak a log fájl útvonalát lehetséges beállítani. A beállítás a következő útvonalon lehetséges: _**configuration/logger/logFileName**_

## Egyedi paraméterek

Configuration/contextParam útvonalon több paramétert be lehet állítani. Minden esetben paramName és paramValue értéket kell megadni. Előbbiben a paraméter neve, utóbbiban az értéke szerepel. Jelenleg a következő paraméterek beállítása szükséges: 

* PASSWORD_SALT 

A só, amellyel a rendszer „megsózza” a jelszavakat eltároláshoz. Minél hosszabb az itt található érték annál nehezebb visszafejteni a jelszavakat. Különösen ajánlott a rendszer indulásakor az itt található értéket megváltoztatni. 

Figyelem! 
Ha a só értékét itt megváltoztatják akkor a felhasználók jelszavaik használhatatlanná válnak. Azokat újra kell létrehozni.  

* MIN_PASSWORD_LENGTH

Jelszó változtatásnál a minimális jelszó hossz. 0-20 közötti egész számot kezel a rendszer. 

* THE_NUMBER_OF_ENTRY_ATTEMPTS

Egy óra alatti sikertelen belépési próbálkozások száma. 
0 esetén bármennyi próbálkozás engedélyezett, de ez nem javasolt, mert a rendszer un. Brute force módszerrel történő töréséhez vezethet. 
0 vagy értelmezhetetlen értéke esetén a rendszer minden bejelentkezés esetén logolja a figyelmeztetést a log fájlba.

* VALID_PHONE_NUMBER_REGEXP

Telefonszámot PHP oldalon ellenőrző regexp kifejezés

* VALID_PHONE_NUMBER_REGEXP_JS

Telefonszámot javascript oldalon ellenőrző regexp kifejezés

* DEFAULT_RESULT_SIZE

A találati listákra, mennyi találatott adjon vissza a szerver. (Ez a felületen később felülírható) Pozítiv egész számokat fogad. 

* OPERATON_MAX_REPEAT_MONTH

Hány havonta lehet kérvényt beadni ismételten. (A felhasználó által felül írható) Pozítiv egész számokat fogad. 

